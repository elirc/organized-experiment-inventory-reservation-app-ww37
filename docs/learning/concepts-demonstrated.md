# Concepts Demonstrated

## Service Layer
Where to look: `src/services/reservationService.ts` - `createHold()` and `releaseHold()` own the reservation workflow and stock math.
Also see: `src/services/inventoryService.ts` - `adjustStock()` owns inventory receiving and stock-shrinkage rules.
Risk if wrong: route files would start duplicating business rules and the permission surface would spread across the app.

## Repository Pattern
Where to look: `src/repositories/inventoryRepository.ts` - the interface defines the persistence contract.
Also see: `src/repositories/inMemoryInventoryRepository.ts` - the in-memory implementation stores and clones records.
Risk if wrong: services would couple to Maps or database-specific APIs and be hard to swap later.

## Zod Validation Boundary
Where to look: `src/lib/validation/itemSchemas.ts` - `createItemSchema`, `updateItemSchema`, and `adjustStockSchema` reject invalid shapes before business logic runs.
Also see: `src/lib/validation/reservationSchemas.ts` - `createHoldSchema` and `releaseReservationSchema` protect reservation writes.
Risk if wrong: malformed payloads would reach the stock math and produce hidden production bugs.

## Auth / Session Flow
Where to look: `src/lib/auth/session.ts` - `getSessionFromRequest()` builds the mock session from request headers.
Also see: `src/lib/middleware/withAuth.ts` - `withAuth()` blocks requests before handlers execute.
Risk if wrong: missing or fake session data would flow into the service layer.

## Role-Based Access Control
Where to look: `src/lib/auth/roles.ts` - `canManageInventory()`, `canCreateHold()`, and `canViewAllReservations()` define the role model.
Also see: `src/lib/middleware/withRole.ts` - `assertRoleAllowed()` and the boolean helpers turn role intent into reusable checks.
Risk if wrong: permission rules would drift between routes and services, which is how unauthorized writes happen.

## State Transitions
Where to look: `src/services/reservationService.ts` - `releaseHold()` changes a reservation from `active` to `released` and rejects a second release.
Also see: `src/services/inventoryService.ts` - `adjustStock()` prevents invalid inventory transitions like negative stock.
Risk if wrong: repeated releases or bad adjustments would silently corrupt counts.

## Audit Logging / Audit Fields
Where to look: `src/domain/inventory.ts` - `InventoryReservation` includes `createdByUserId`, `createdByUserName`, `releasedByUserId`, and `releaseReason`.
Also see: `src/services/reservationService.ts` - `createHold()` and `releaseHold()` populate those fields.
Risk if wrong: operators would not be able to tell who created or released a hold after the fact.

## Background Job Design
Where to look: `src/services/alertService.ts` - `syncLowStockAlertForItem()` runs inline after writes instead of in a worker.
Also see: `src/services/inventoryService.ts` and `src/services/reservationService.ts` - both call the sync method synchronously after mutations.
Risk if wrong: moving alert sync to a background job without idempotency would cause duplicate or stale alerts.

## Multi-Tenancy
Where to look: `src/lib/auth/session.ts` and `src/repositories/inventoryRepository.ts` - there is no `tenantId` in the current shape because this app models one store.
Also see: `src/services/reservationService.ts` - data isolation is user-based for reservations, not tenant-based.
Risk if wrong: adding tenants later without threading `tenantId` through every repository method would leak records across organizations.

---

# Concepts in depth: how each one shows up in this code

The summaries above say where to look. This section explains what the code at those spots actually does, including where it falls short. Line numbers were checked against the current source. Behavior marked *(run)* was observed by executing the real services. The method is in `docs/learning/testing-rationale.md`.

## Service layer, with dependency injection

**In this code:** Each service is built by a factory that receives its collaborators: `createInventoryService(repository, alertSync)` (`src/services/inventoryService.ts:41`), `createReservationService(repository, alertSync)` (`src/services/reservationService.ts:34`), and `createAlertService(repository)` (`src/services/alertService.ts:21`). The module also exports a singleton wired to the shared repository (`inventoryService.ts:128`, `reservationService.ts:139`, `alertService.ts:73`).

**What it buys:** `tests/inventory.test.ts:68-70` builds an isolated world per test with no mocking library. The same seam let the concurrency checks in these docs run against the real code.

## Repository pattern and clone-on-read

**In this code:** `InMemoryInventoryRepository` returns `{ ...record }` copies (`inMemoryInventoryRepository.ts:22-32`) from every read and write method. A caller that mutates a returned item cannot change the stored one.

**Where it falls short:** The clones are shallow. That is harmless today, because every field is a primitive. The deeper issue is the shape of the contract. `updateItem(itemId, patch)` takes absolute values (`inventoryRepository.ts:19-26`), so a service must read, compute, and write. That is exactly the shape that loses updates under concurrency. A contract method like `reserve(itemId, qty)` would let the repository own the check-and-set.

## Check-then-act races in single-threaded JavaScript

**In this code:** This concept is not listed above, but it is the one the code teaches most clearly. Node runs one callback at a time, so a single *synchronous* block cannot be interrupted. But `createHold()` contains these awaits:
1. `await repository.getItemById` (`reservationService.ts:51`)
2. `await repository.updateItem` (`:64`)
3. `await repository.createReservation` (`:73`)
4. `await alertSync.syncLowStockAlertForItem` (`:84`)

Every `await` is a point where another request's code can run. In the run, two holds started with `Promise.all` both read `reservedQuantity: 0` before either wrote. Both passed the check, and both wrote an absolute value.

**Fixes that fit this codebase:**
1. Make the check and the write one synchronous section inside the repository, with no `await` between the read and the `Map.set`.
2. Use a per-item promise-chain mutex in the service.
3. With a real database, use a conditional update or a transaction with an appropriate isolation level.

## Zod validation boundary

**In this code:** Every schema is `.strict()` (`itemSchemas.ts:18`, `:27`, `:39`; `reservationSchemas.ts:16`, `:22`; `alertSchemas.ts:14`), so unknown keys are rejected rather than silently dropped. Numbers use `z.coerce.number()` (`itemSchemas.ts:15-16`, `:25`, `:34`; `reservationSchemas.ts:13`), so `"5"` is accepted as `5`. Coercion can produce surprises, because `Number("")` is `0`. That is caught for quantity by `positive()` and for delta by the non-zero refine. For `initialOnHand` and `reorderPoint`, which accept `0`, an empty string would pass as zero.

**Where validation results go:** a `ZodError` becomes **400** (`src/lib/http/api.ts:34-38`). A body that is not JSON at all throws `SyntaxError` from `request.json()` and becomes **500** (`api.ts:40`).

## Auth/session flow

**In this code:** `getSessionFromRequest()` reads three headers (`src/lib/auth/session.ts:16-30`). It checks presence and role spelling, not authenticity. *(run)* A request with `x-user-role: owner` became an owner. So the risk named in the summary above, "fake session data would flow into the service layer", is not prevented. It is the intended behavior of this learning build.

## Role-based access control, two layers deep

**In this code:** Layer 1 is the `withAuth` role list in each route. Layer 2 is a service check. Layer 2 matters for direct service callers such as tests, and for the one rule a role list cannot express: "a clerk may release only their own hold" (`reservationService.ts:98-100`).

**Where it falls short:** The route role lists are literals, not calls to `roles.ts`. In `releaseHold()`, the status check runs before the ownership check. *(run)* A clerk can tell another clerk's released hold (409) from an active one (403).

## State transitions

**In this code:** There is one transition, `active → released`, guarded at `reservationService.ts:94-96`.

**Where it falls short:** *(run)* Two overlapping releases both pass the guard. There is no `completed` state, so "sell what was held" cannot be recorded as one operation.

## Audit fields

**In this code:** Reservations record `createdByUserId`, `createdByUserName`, `releasedByUserId`, `releasedAt`, and `releaseReason` (`src/domain/inventory.ts:32-37`). `createdByUserName` comes from the caller-supplied `x-user-name` header, which defaults to `'Unnamed User'`.

**Where it falls short:**
- Items record only `updatedAt`. `adjustStock()` requires a reason (`itemSchemas.ts:37`) and then drops it (`inventoryService.ts:113-115`). *(run)* The reason was absent afterwards.
- A double release overwrites `releaseReason` and `releasedAt` with the second caller's values, because `updateReservation()` merges the patch (`inMemoryInventoryRepository.ts:151-154`).

## Background job design

**In this code:** There is no background job. Alert sync runs inline, in the same request, after each mutation. **Correction:** The summary says that moving the sync to a background job "without idempotency would cause duplicate or stale alerts". The inline version already produces duplicates under concurrency. *(run)* Two concurrent holds produced two open alerts for `BREAD-SD`. Nothing re-checks alerts across all items, so the seed's missing `BREAD-SD` alert stays missing until something mutates that item.

## Derived state

**In this code:** `getAvailableQuantity()` and `isItemLowStock()` (`src/domain/inventory.ts:54-60`) are the only places the stock rule is written down. Every service calls them. This is the codebase's cleanest example of one source of truth. The exception is `LowStockAlert.availableQuantity`, a stored snapshot (`inventory.ts:46`).
