# Request Lifecycle

Request: Clerk creates a stock hold
1. `src/app/api/reservations/route.ts` — `POST()` receives the request, wraps it in `withAuth()`, and parses the hold body with `createHoldSchema`.
2. `src/lib/middleware/withAuth.ts` — verifies the mock session headers and rejects missing or forbidden roles before the handler runs.
3. `src/lib/validation/reservationSchemas.ts` — `createHoldSchema.parse()` enforces a UUID item id, a positive quantity, and a reason string.
4. `src/services/reservationService.ts` — `createHold()` checks available stock, bumps the reserved quantity, creates the reservation record, and syncs alerts.
5. `src/repositories/inMemoryInventoryRepository.ts` — `updateItem()` and `createReservation()` persist the new state in memory.
6. Returns `201` with `{ reservation, item, alert }`.

Request: Manager adjusts stock on an item
1. `src/app/api/items/[itemId]/adjust-stock/route.ts` — `POST()` wraps the request in `withAuth()` and validates the adjustment payload.
2. `src/lib/middleware/withAuth.ts` — allows only owners and managers through the role gate.
3. `src/lib/validation/itemSchemas.ts` — `adjustStockSchema.parse()` rejects zero-delta or malformed stock changes.
4. `src/services/inventoryService.ts` — `adjustStock()` prevents negative stock and stock levels below current reservations, then syncs alerts.
5. `src/repositories/inMemoryInventoryRepository.ts` — `updateItem()` commits the new on-hand quantity.
6. Returns `200` with `{ item, alert }`.

Request: Viewer tries to create a new item
1. `src/app/api/items/route.ts` — `POST()` enters the route wrapper for item creation.
2. `src/lib/middleware/withAuth.ts` — rejects the request with `403` because `viewer` is not in `['owner', 'manager']`.
3. Returns `403` with `{ error: { code: 'FORBIDDEN', ... } }` before `src/lib/validation/itemSchemas.ts` or `src/services/inventoryService.ts` run.

Request: Clerk releases the same hold twice
1. `src/app/api/reservations/[reservationId]/release/route.ts` — `POST()` parses the release body and calls the service.
2. `src/lib/middleware/withAuth.ts` — confirms the session and role.
3. `src/lib/validation/reservationSchemas.ts` — `releaseReservationSchema.parse()` validates the request body.
4. `src/services/reservationService.ts` — `releaseHold()` sees the reservation status is already `released` on the second call and throws a conflict error.
5. Returns `409` with `{ error: { code: 'CONFLICT', ... } }`.

**Correction on scope:** This trace holds only when the second request arrives after the first has finished. When the two requests overlap, both pass the status check and both return 200. That was run; see "Concurrent requests" below. The order of steps 1 to 3 is also slightly off. `withAuth()` runs before the route body, so the session and role check (step 2) happens before the schema parse (step 3), and step 1's "parses the release body" happens inside the wrapper.

---

## Line-anchored traces

### Clerk creates a stock hold
| # | Location | What happens |
|---|---|---|
| 1 | `src/app/api/reservations/route.ts:20-30` | `POST()` calls `withAuth(request, { roles: ['owner','manager','clerk'] }, handler)` |
| 2 | `src/lib/middleware/withAuth.ts:24-28` | no or invalid headers → 401 |
| 3 | `withAuth.ts:31-33` → `withRole.ts:12-16` | role not in list → 403 "You must be one of ..." |
| 4 | `route.ts:25` | `createHoldSchema.parse(await request.json())`: UUID `itemId`, integer `quantity > 0` (coerced from strings), `reason` of at least 3 characters after trim, `.strict()` so unknown keys are rejected |
| 5 | `reservationService.ts:47-49` | `canCreateHoldAction(role)`; a viewer would be 403 here too |
| 6 | `:51-54` | `getItemById()` → 404 if missing (`await`, a yield point) |
| 7 | `:56-62` | `quantity > available` → 409 with `{ availableQuantity, requestedQuantity }` |
| 8 | `:64-70` | `updateItem(item.id, { reservedQuantity: item.reservedQuantity + quantity })`, an absolute write from the step-6 snapshot (`await`, a yield point) |
| 9 | `:73-82` | `createReservation()` with `status: 'active'` and creator fields (`await`) |
| 10 | `:84` | `syncLowStockAlertForItem(updatedItem)` (two more `await`s inside) |
| 11 | `route.ts:27` | `jsonOk(result, 201)` → `{ reservation, item, alert }` |

### Manager adjusts stock
| # | Location | What happens |
|---|---|---|
| 1 | `src/app/api/items/[itemId]/adjust-stock/route.ts:17-25` | `withAuth` with `['owner','manager']` |
| 2 | `:21` | `adjustStockSchema`: non-zero integer `delta`, `reason` of at least 3 characters, strict |
| 3 | `:22` | reads `params.itemId` directly (see the note below on `params`) |
| 4 | `inventoryService.ts:90` | `assertInventoryManager()` |
| 5 | `:92-95` | load the item or 404 |
| 6 | `:97-111` | `nextOnHand < 0` → 409; `nextOnHand < reservedQuantity` → 409 |
| 7 | `:113-115` | `updateItem(id, { onHand: nextOnHand })`; **`reason` is dropped here** |
| 8 | `:122` | alert sync |
| 9 | `route.ts:23` | `jsonOk(result)` → 200 |

### Release a hold
| # | Location | What happens |
|---|---|---|
| 1 | `src/app/api/reservations/[reservationId]/release/route.ts:17-25` | `withAuth` with `['owner','manager','clerk']`, then `releaseReservationSchema` (`releaseReason` optional, at least 3 characters if present) |
| 2 | `reservationService.ts:89-92` | load the reservation or 404 |
| 3 | `:94-96` | `status !== 'active'` → 409 |
| 4 | `:98-100` | not visible, or a clerk who is not the owner → 403 |
| 5 | `:102-105` | load the item or 404 |
| 6 | `:107-112` | `reservedQuantity < quantity` → 409 |
| 7 | `:114-116` | absolute write: `reservedQuantity: item.reservedQuantity - reservation.quantity` |
| 8 | `:122-127` | status `released`, `releasedAt`, `releasedByUserId`, `releaseReason` (defaults to `'Released manually'`) |
| 9 | `:133` | alert sync |

## Status codes this API can return

| Status | Source |
|---|---|
| 200 / 201 | `jsonOk()` in `src/lib/http/api.ts:12-14` |
| 400 | `ZodError` → `VALIDATION_ERROR` with `issues` (`api.ts:34-38`). Note: 400, not 422 |
| 401 | missing or invalid session headers (`withAuth.ts:26-28`) |
| 403 | role gate or service permission check |
| 404 | item or reservation not found |
| 409 | stock or status conflict |
| 500 | anything else, including a body that is not valid JSON (`request.json()` throws `SyntaxError`) |

## Concurrent requests (run against the real services)

Node runs this server's JavaScript on one thread, but every repository method is `async`, and each `await` lets another in-flight request run. The services read, decide, and write across several `await`s with no lock. The harness started two calls with `Promise.all` and recorded these outcomes:

| Scenario | Outcome |
|---|---|
| two concurrent `createHold(20)` on `MILK-1L` (24 on hand) | both 201-equivalent; 40 held against 24 on hand; `reservedQuantity` = 20 (one increment lost) |
| two concurrent `releaseHold()` of one hold | both succeeded; no 409 |
| concurrent `releaseHold()` of a 5-hold and a 3-hold on one item | both released; `reservedQuantity` = 5 (should be 0) |
| two concurrent `createHold(1)` on `BREAD-SD` (low, no alert) | two open alerts |
| the same holds run one after another | the second over-limit hold gets 409, as designed |

The senior notes at `reservationService.ts:72` and `inventoryService.ts:121` say a real database version should use a transaction. That is the correct direction, but the in-memory version is already racy. It does not need a database to go wrong.

## A note on `params`

The dynamic routes read `params.itemId` and `params.reservationId` synchronously, typing `params` as `{ itemId: string }` (for example, `src/app/api/items/[itemId]/route.ts:16`). In Next.js 15, `params` passed to route handlers is a Promise, and the sibling Prisma implementation awaits it. Whether synchronous access works here depends on Next's compatibility shim for the installed version. That was **not verified**, because no build was run. If `params.itemId` comes back `undefined`, this is the first place to look.
