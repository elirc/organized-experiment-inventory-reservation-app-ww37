# Load-Bearing Files

## `src/lib/middleware/withAuth.ts`
- What it does: Verifies the mock session headers, applies optional role gates, and turns thrown errors into JSON responses.
- What calls it: Every protected API route in `src/app/api/items/*`, `src/app/api/reservations/*`, and `src/app/api/alerts/*`.
- What it calls: `src/lib/auth/session.ts`, `src/lib/middleware/withRole.ts`, and `src/lib/http/api.ts`.
- What would break or become insecure if it were wrong: The entire auth boundary would weaken; a missing or malformed session could reach business logic.
- What a junior engineer would likely miswrite here: Returning 403 for missing auth, or forgetting to catch and normalize errors.

## `src/services/reservationService.ts`
- What it does: Owns hold creation, hold release, reservation scoping, and audit metadata.
- What calls it: `src/app/api/reservations/route.ts` and `src/app/api/reservations/[reservationId]/release/route.ts`.
- What it calls: `src/repositories/inMemoryInventoryRepository.ts`, `src/services/alertService.ts`, and `src/lib/middleware/withRole.ts`.
- What would break or become insecure if it were wrong: Clerks could see or release other users' holds, or reserved stock could drift from item counts.
- What a junior engineer would likely miswrite here: Doing the permission check only in the route and not inside the service.

## `src/services/inventoryService.ts`
- What it does: Owns item creation, metadata updates, and stock adjustments.
- What calls it: `src/app/api/items/route.ts`, `src/app/api/items/[itemId]/route.ts`, and `src/app/api/items/[itemId]/adjust-stock/route.ts`.
- What it calls: `src/repositories/inMemoryInventoryRepository.ts`, `src/services/alertService.ts`, and `src/lib/middleware/withRole.ts`.
- What would break or become insecure if it were wrong: Stock could go negative, low-stock alerts could lie, or unauthorized users could write inventory.
- What a junior engineer would likely miswrite here: Trusting the UI to keep stock counts valid.

## `src/services/alertService.ts`
- What it does: Opens, updates, or clears low-stock alerts based on item state.
- What calls it: `src/services/inventoryService.ts` and `src/services/reservationService.ts`.
- What it calls: `src/repositories/inMemoryInventoryRepository.ts`.
- What would break or become insecure if it were wrong: Operators would see duplicate alerts or stale alerts that never clear.
- What a junior engineer would likely miswrite here: Creating new alert rows on every stock change.

## `src/repositories/inMemoryInventoryRepository.ts`
- What it does: Stores and retrieves items, reservations, and alerts from seeded Maps.
- What calls it: The service singletons in `src/services/*.ts`.
- What it calls: `src/data/seed.ts` and `crypto.randomUUID`.
- What would break or become insecure if it were wrong: Every service would read or write inconsistent state; tests would become flaky.
- What a junior engineer would likely miswrite here: Returning live references instead of clones.

## `src/lib/validation/reservationSchemas.ts`
- What it does: Validates hold creation and release payloads before any service logic runs.
- What calls it: `src/app/api/reservations/route.ts` and `src/app/api/reservations/[reservationId]/release/route.ts`.
- What it calls: `zod`.
- What would break or become insecure if it were wrong: Invalid request shapes could reach inventory math, causing bad reservations or release errors.
- What a junior engineer would likely miswrite here: Letting quantity zero or an invalid item id through.

## `src/lib/validation/itemSchemas.ts`
- What it does: Validates item creation, metadata updates, and stock deltas.
- What calls it: `src/app/api/items/route.ts`, `src/app/api/items/[itemId]/route.ts`, and `src/app/api/items/[itemId]/adjust-stock/route.ts`.
- What it calls: `zod`.
- What would break or become insecure if it were wrong: A malformed write payload could make stock math or reorder thresholds unreliable.
- What a junior engineer would likely miswrite here: Accepting a zero stock adjustment or an empty update object.

## `src/components/dashboard/inventory-workbench.tsx`
- What it does: Lets a user exercise the actual API routes from a browser session with editable mock headers.
- What calls it: `src/app/page.tsx`.
- What it calls: The API routes under `src/app/api/*`.
- What would break or become insecure if it were wrong: The app would look functional while bypassing the code paths the backend is supposed to enforce.
- What a junior engineer would likely miswrite here: Hardcoding demo data instead of hitting the API.

## `src/app/api/reservations/[reservationId]/release/route.ts`
- What it does: Receives the release request and hands it to the reservation service after validation and auth.
- What calls it: The dashboard release form and any API client.
- What it calls: `src/lib/middleware/withAuth.ts`, `src/lib/validation/reservationSchemas.ts`, and `src/services/reservationService.ts`.
- What would break or become insecure if it were wrong: Double releases, missing audit trails, or unauthorized reservation edits.
- What a junior engineer would likely miswrite here: Treating a state transition like a simple update.
- Note: The route reads `params.reservationId` synchronously (`:22`). See the `params` note in `docs/architecture/request-lifecycle.md`.

---

## Line anchors and verified behavior for the files above

| File | Key lines | Verified behavior |
|---|---|---|
| `src/lib/middleware/withAuth.ts` | 401 `:26-28`; role gate `:31-33`; catch `:36-38` | 401 happens before the `try`; role failures and handler errors share `toErrorResponse()` |
| `src/services/reservationService.ts` | `createHold` `:46-86`; `releaseHold` `:88-135` | *(run)* concurrent holds oversell; concurrent releases both succeed or lose a decrement; status checked before ownership |
| `src/services/inventoryService.ts` | `adjustStock` `:89-124`; `updateItem` `:66-87` | *(run)* `updateItem` erases fields the caller did not send; `adjustStock` drops `reason`; duplicate SKUs accepted |
| `src/services/alertService.ts` | sync `:23-65` | *(run)* concurrent syncs create duplicate open alerts; the cleared message still says "below" |
| `src/repositories/inMemoryInventoryRepository.ts` | clones `:22-32`; `updateItem` spread `:90-94`; singleton `:217` | the spread copies `undefined` values over stored ones; state is per process |
| `src/lib/validation/reservationSchemas.ts` | `createHoldSchema` `:10-16`; `releaseReservationSchema` `:18-22` | strict; quantity coerced, integer, positive |
| `src/lib/validation/itemSchemas.ts` | `:10-39` | strict; `adjustStockSchema.reason` required (`:37`) but unused downstream |
| `src/components/dashboard/inventory-workbench.tsx` | headers `:39-46`; `loadData` `:100-123` | a viewer's dashboard is emptied by the alerts 403 |

## `src/lib/auth/session.ts`
- What it does: turns `x-user-id`, `x-user-name`, and `x-user-role` into a `Session`, or returns `null` (`:16-30`).
- What calls it: `src/lib/middleware/withAuth.ts:24`.
- What it calls: `isUserRole()` from `src/lib/auth/roles.ts`.
- What would break or become insecure if it were wrong: it is already insecure by design. Any caller can claim any role *(run)*. It is load-bearing because it is the single place a real session adapter would plug in.
- What a junior engineer would likely miswrite here: accepting a role header case-insensitively, or defaulting a missing role to `viewer` rather than rejecting the request.

## `src/domain/inventory.ts`
- What it does: entity types plus `getAvailableQuantity()` and `isItemLowStock()` (`:54-60`).
- What calls it: all three services, the repository, the seed, and the workbench (types).
- What it calls: nothing.
- What would break if it were wrong: every stock decision. Changing `<=` to `<` at `:59` would silently change which items alert, including `BREAD-SD` in the seed, which sits exactly at its reorder point.
- What a junior engineer would likely miswrite here: storing `availableQuantity` on the item. The alert entity does store a snapshot copy (`:46`).

## `src/data/seed.ts`
- What it does: builds 3 items, 1 active reservation, and 1 open alert with fresh UUIDs on every call (`:22-96`).
- What calls it: the `InMemoryInventoryRepository` constructor default (`inMemoryInventoryRepository.ts:41`) and the tests.
- What would break if it were wrong: the initial dashboard state, and any test that looks items up by SKU. Today it is inconsistent: `BREAD-SD` is low but has no alert *(run)*.
- What a junior engineer would likely miswrite here: exactly the mistake its header warns about at `:5`.

## `src/lib/http/api.ts`
- What it does: `jsonOk()`, `jsonError()`, and `toErrorResponse()` (`:12-41`).
- What calls it: every route (`jsonOk`) and `withAuth.ts` (`jsonError`, `toErrorResponse`).
- What would break if it were wrong: every error contract the client relies on. `fetchJson()` reads `error.message` (`inventory-workbench.tsx:60`).
- Verified behavior: `ZodError` → 400 (not 422); unknown errors, including `SyntaxError` from bad JSON → 500.
