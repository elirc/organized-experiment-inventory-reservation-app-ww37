# Flow Traces

## Flow: Manager creates an item
1. `src/components/dashboard/inventory-workbench.tsx` - the Create item form `onSubmit` handler calls `submitJson('/api/items', ...)`.
2. `src/app/api/items/route.ts` - `POST()` wraps the request in `withAuth()` and parses the body with `createItemSchema`.
3. `src/lib/middleware/withAuth.ts` - `withAuth()` checks the mock session headers and applies the owner/manager role gate.
4. `src/lib/validation/itemSchemas.ts` - `createItemSchema.parse()` rejects malformed fields before the service runs.
5. `src/services/inventoryService.ts` - `createItem()` writes the new item and asks the alert service to sync state.
6. `src/repositories/inMemoryInventoryRepository.ts` - `createItem()` inserts the item into the in-memory store.
7. `src/services/alertService.ts` - `syncLowStockAlertForItem()` opens or clears the alert based on derived availability.
8. Returns `201` with `{ item, alert }`.

## Flow: Clerk creates a stock hold
1. `src/components/dashboard/inventory-workbench.tsx` - the Create hold form `onSubmit` handler calls `submitJson('/api/reservations', ...)`.
2. `src/app/api/reservations/route.ts` - `POST()` runs through `withAuth()` and validates the hold body.
3. `src/lib/middleware/withAuth.ts` - `withAuth()` confirms the clerk session is present and that the role is allowed to create holds.
4. `src/lib/validation/reservationSchemas.ts` - `createHoldSchema.parse()` enforces a UUID item id, positive quantity, and a reason.
5. `src/services/reservationService.ts` - `createHold()` checks availability, bumps the reserved quantity, creates the reservation, and syncs alerts.
6. `src/repositories/inMemoryInventoryRepository.ts` - `updateItem()` and `createReservation()` persist the new state.
7. Returns `201` with `{ reservation, item, alert }`.

## Flow: Manager adjusts stock and clears a low-stock alert
1. `src/components/dashboard/inventory-workbench.tsx` - the Adjust stock form `onSubmit` handler calls `submitJson('/api/items/:itemId/adjust-stock', ...)`.
2. `src/app/api/items/[itemId]/adjust-stock/route.ts` - `POST()` wraps the request in `withAuth()` and parses the stock delta.
3. `src/lib/middleware/withAuth.ts` - `withAuth()` allows only owners and managers through.
4. `src/lib/validation/itemSchemas.ts` - `adjustStockSchema.parse()` rejects zero-delta and malformed requests.
5. `src/services/inventoryService.ts` - `adjustStock()` prevents negative on-hand stock and stock below reserved quantity.
6. `src/repositories/inMemoryInventoryRepository.ts` - `updateItem()` stores the new on-hand value.
7. `src/services/alertService.ts` - `syncLowStockAlertForItem()` clears the alert when the item is no longer low stock.
8. Returns `200` with `{ item, alert }`.

## Flow: Clerk tries to create an item and is rejected
1. `src/components/dashboard/inventory-workbench.tsx` - the Create item form submits to `/api/items` with the clerk session headers.
2. `src/app/api/items/route.ts` - `POST()` enters the auth wrapper for item creation.
3. `src/lib/middleware/withAuth.ts` - `withAuth()` rejects the request before validation because `clerk` is not in `['owner', 'manager']`.
4. Returns `403` with `{ error: { code: 'FORBIDDEN', ... } }`.

## Flow: Clerk lists reservations and only sees their own holds
1. `src/components/dashboard/inventory-workbench.tsx` - `loadData()` calls `fetchJson('/api/reservations', ...)` with the clerk session headers.
2. `src/app/api/reservations/route.ts` - `GET()` wraps the request in `withAuth()` and delegates to the reservation service.
3. `src/lib/middleware/withAuth.ts` - `withAuth()` accepts the authenticated clerk session.
4. `src/services/reservationService.ts` - `listReservations()` scopes the repository query to `createdByUserId` for non-managers.
5. `src/repositories/inMemoryInventoryRepository.ts` - `listReservations()` filters and returns only the clerk-owned rows.
6. Returns `200` with `{ reservations }`.

## Flow: Clerk releases the same hold twice
1. `src/components/dashboard/inventory-workbench.tsx` - the Release hold form `onSubmit` handler calls `submitJson('/api/reservations/:reservationId/release', ...)`.
2. `src/app/api/reservations/[reservationId]/release/route.ts` - `POST()` wraps the request in `withAuth()` and validates the body.
3. `src/lib/middleware/withAuth.ts` - `withAuth()` accepts the authenticated clerk session.
4. `src/lib/validation/reservationSchemas.ts` - `releaseReservationSchema.parse()` validates the release reason.
5. `src/services/reservationService.ts` - `releaseHold()` checks the reservation status and throws a conflict on the second call because the hold is already released.
6. Returns `409` with `{ error: { code: 'CONFLICT', ... } }`.

This holds only when the second click is processed after the first has finished. See "Two releases overlap" below.

---

## Flow: Two clerks hold the same stock at the same moment (run)
1. Two `POST /api/reservations` requests for 20 units of `MILK-1L` arrive together. The item has 24 on hand and 0 reserved.
2. Both requests pass `withAuth()` (`src/lib/middleware/withAuth.ts:24-35`) and `createHoldSchema.parse()` (`src/app/api/reservations/route.ts:25`).
3. Request A: `await repository.getItemById()` (`src/services/reservationService.ts:51`) yields to the event loop. Request B reaches the same line and also yields.
4. Both resume holding a snapshot with `reservedQuantity: 0`. Both compute `available = 24` (`:56`) and pass the check at `:57`.
5. A writes `reservedQuantity: 0 + 20` (`:64-66`). B writes `reservedQuantity: 0 + 20`, overwriting A's write with the same number.
6. Both create an `active` reservation (`:73-82`).
7. **Result (observed):** two active holds totalling 40 against 24 on hand, with `reservedQuantity = 20`. When either hold is released, `reservedQuantity` drops to 0 while the other hold is still active. The release guard at `:107-112` then fails for the second hold with a 409, "The item record no longer matches the reservation quantity", which leaves that hold permanently active.

## Flow: Two releases overlap (run)
1. A clerk double-clicks Release, or two tabs submit the form. Both requests reach `releaseHold()`.
2. Both `await repository.getReservationById()` (`:89`) and see `status: 'active'` (`:94`).
3. Both pass the ownership check (`:98`), load the item (`:102`), and pass the drift check (`:107`).
4. Both write `reservedQuantity: snapshot - quantity` (`:114-116`). Both snapshots are the same, so the result is correct here by coincidence.
5. Both write `status: 'released'`. The second write's `releaseReason` and `releasedAt` win (`:122-127`).
6. **Result (observed):** both requests return 200. The counter is correct, but only because both writes are absolute values computed from the same snapshot.

## Flow: Two different holds on one item are released together (run)
1. Holds of 5 and 3 units exist on `MILK-1L`, so `reservedQuantity` is 8.
2. Both releases read the item with `reservedQuantity: 8` (`:102`).
3. One writes `8 - 5 = 3`. The other writes `8 - 3 = 5`. The last write wins.
4. **Result (observed):** both holds are `released`, but `reservedQuantity` is 5. Five units remain unavailable with no hold behind them. No code path recomputes the counter from the active reservations.

## Flow: A viewer opens the dashboard
1. The user picks `viewer` in the role select (`src/components/dashboard/inventory-workbench.tsx:181-187`). The session state changes, and the effect at `:125-129` calls `loadData()`.
2. `Promise.all` fires `GET /api/items`, `GET /api/reservations`, and `GET /api/alerts` (`:105-109`).
3. Items: `withAuth` with no `roles` option, so 200. Reservations: 200, with an empty list because a viewer has no holds. Alerts: `roles: ['owner','manager','clerk']` (`src/app/api/alerts/route.ts:14`), so **403**.
4. `fetchJson()` throws on the 403 (`inventory-workbench.tsx:59-61`). `Promise.all` rejects, and the `catch` sets `data` to `emptyData` (`:117-119`).
5. **Result (by reading):** the viewer sees an error banner and no items, even though the items request succeeded.

## Flow: Manager edits item metadata (API only, no UI)
1. `PATCH /api/items/{id}` with, for example, `{ "reorderPoint": 30 }`. Gated to `['owner','manager']` (`src/app/api/items/[itemId]/route.ts:34`).
2. `updateItemSchema`: optional `sku`, `name`, `unit`, `reorderPoint`; strict; at least one key (`src/lib/validation/itemSchemas.ts:20-30`).
3. `inventoryService.updateItem()` (`src/services/inventoryService.ts:66-87`) passes all four fields to `repository.updateItem()`, including the ones that are `undefined`.
4. `updateItem()` spreads the patch over the current item (`inMemoryInventoryRepository.ts:90-94`). A key that is present with the value `undefined` *overwrites* the stored value with `undefined`. So `{ "reorderPoint": 30 }` produces a patch of `{ sku: undefined, name: undefined, unit: undefined, reorderPoint: 30 }`, and the item loses its `sku`, `name`, and `unit`.
5. Alert sync then runs on that item (`inventoryService.ts:85`) and copies `itemSku: undefined` and `itemName: undefined` into the alert.

**Check (run):** `inventoryService.updateItem(soapId, { reorderPoint: 30 }, manager)` was called on a fresh seeded repository. The returned item serialized to `{"reorderPoint":30}`: `sku`, `name`, and `unit` were all `undefined`, though the keys still existed. The open SOAP alert was updated with `itemSku: undefined`. **A metadata PATCH that sets one field erases the other three.** This is the most damaging single bug found in this review, and no test covers it. A fix is either to build the patch only from keys present in `input`, or to make `updateItem()` skip `undefined` values.

---

## Debugging scenarios grounded in these flows

### "Available stock is lower than the sum of active holds says it should be"
- **Signature:** the lost-decrement flow above.
- **Confirm:** compare `item.reservedQuantity` with the sum of `quantity` over `listReservations({ itemId, status: 'active' })`. Both values are visible in the workbench.
- **Recover:** restart the server. The in-memory state resets to the seed.
- **Fix:** move check-and-set into one synchronous repository method.

### "Release returns 409 'The item record no longer matches the reservation quantity'"
- **Thrown at:** `reservationService.ts:107-112`.
- **Cause:** through the services, this only happens after a lost increment. Two concurrent holds left `reservedQuantity` smaller than the sum of the holds.
- **Consequence:** the hold can never be released.

### "Two open alerts for the same item"
- **Cause:** concurrent syncs, as in the race flow.
- **What the UI shows:** both alerts, because `listAlerts()` returns every row.
- **What later syncs do:** they update only the first one `.find()` returns (`inMemoryInventoryRepository.ts:176`).

### "BREAD-SD shows as low on the dashboard math but there is no alert"
- **Cause:** seed inconsistency (`src/data/seed.ts:46-48`, `:80-93`). Any hold, release, or adjustment on bread will create the alert.

### "Stock adjustment reason is missing from the record"
- **Cause:** it was never stored (`inventoryService.ts:113-115`). There is no field for it on `InventoryItem`.
