# Guided Reading Path

## How to use this path

Read the thirteen steps in order. Each step names one file, what to look for, and what to trace next. Every `file:line` reference in these docs was checked against the current source. If code changes and a number drifts, search for the function name and correct it.

The second half of this document, "Exercise ladder", turns the path into Goal + **Check** exercises. Most checks were run against the real source while these docs were written, and the results are recorded.

> **Scope and honesty cap.** The original request for these docs was a 5–7x word expansion. This codebase is small: 6 route files with 9 handlers, 3 services, one in-memory repository, one domain file, and one test file with 4 tests. The expansion stops where more text would repeat the same evidence. It lands at about 2.9x the original (4,350 → about 12,600 words across these ten files), not 5–7x. Nothing was added to fill space. Statements that contradict earlier claims in these docs are marked **Correction**.

> **Sibling implementation.** `organized-experiment-inventory-reservation-app` (without the `-ww37` suffix) builds the same product on Prisma and PostgreSQL. It uses serializable transactions, cookie sessions, and a completed-sale state. It is a useful contrast for the race findings below. The code is different, so nothing said here carries over automatically.

## Step 1 — `src/app/page.tsx`
**Why read this:** This is the entry shell for the app and shows how little page code should do in a backend-shaped frontend.
**What to look for:** The page only composes the workbench and the headline copy; it does not own business rules.
**What to trace:** It renders `src/components/dashboard/inventory-workbench.tsx`.
**What a junior would likely miss:** Putting fetch logic or permission checks here instead of in the route/service layers.

## Step 2 — `src/components/dashboard/inventory-workbench.tsx`
**Why read this:** It shows how the UI exercises the actual API routes instead of faking the data locally.
**What to look for:** The `fetchJson()` helper and the session header builder.
**What to trace:** It calls `src/app/api/items/route.ts`, `src/app/api/reservations/route.ts`, `src/app/api/alerts/route.ts`, and the mutation routes.
**What a junior would likely miss:** Assuming UI controls are enough to enforce permissions.
**Also notice:** The role picker offers every value in `userRoles`, including `viewer` (`src/components/dashboard/inventory-workbench.tsx:181-187`). `loadData()` fetches items, reservations, and alerts with a single `Promise.all` (`:105-109`). `GET /api/alerts` rejects `viewer` with 403 (`src/app/api/alerts/route.ts:14`), so for a viewer the whole `Promise.all` rejects, and the `catch` replaces *all* dashboard data with `emptyData` (`:117-119`). A viewer is allowed to see items and their own reservations, yet sees nothing.

## Step 3 — `src/lib/auth/roles.ts`
**Why read this:** This file defines the role vocabulary the rest of the app uses.
**What to look for:** The permission helpers like `canManageInventory()` and `canViewAllReservations()`.
**What to trace:** It is consumed by `src/lib/middleware/withRole.ts`, `src/services/inventoryService.ts`, and `src/services/reservationService.ts`.
**Correction:** The services do not import `roles.ts`. They import the `*Action` wrappers from `src/lib/middleware/withRole.ts` (`inventoryService.ts:11`, `reservationService.ts:11`), and only `withRole.ts:9` imports the helpers. `roles.ts` is also imported by `src/lib/auth/session.ts:8` for `isUserRole()`, by `withAuth.ts:12` for the type, and by the workbench for `userRoles` (`inventory-workbench.tsx:13`).
**What a junior would likely miss:** Re-encoding the same role rules in multiple routes.
**Also notice:** The routes do re-encode them. Each route passes a literal role list to `withAuth()`, for example `['owner', 'manager', 'clerk']` at `src/app/api/alerts/route.ts:14`, instead of calling the helper. `canReadAlertsAction()` (`withRole.ts:34-36`) and `privilegedRoles` (`roles.ts:12`) have no callers. The literal lists match the helpers today. Nothing keeps them matched.

## Step 4 — `src/lib/auth/session.ts`
**Why read this:** It shows how request identity is created from headers in this learning build.
**What to look for:** The `getSessionFromRequest()` header parsing and null rejection path.
**What to trace:** Called by `src/lib/middleware/withAuth.ts`.
**What a junior would likely miss:** Returning a half-valid session when the role header is malformed.
**Also notice:** Identity is whatever the caller says it is. Any HTTP client can send `x-user-role: owner` (`src/lib/auth/session.ts:17-19`). The file header and `src/app/page.tsx:21-22` both call this a learning substitute, which is accurate. It means every authorization rule in this codebase can be bypassed by anyone who can reach the server, so treat it as a teaching scaffold only.

## Step 5 — `src/lib/middleware/withAuth.ts`
**Why read this:** This is the shared request gate for all protected routes.
**What to look for:** The 401 vs 403 split and the error-to-response conversion.
**What to trace:** It calls `src/lib/middleware/withRole.ts` and `src/lib/http/api.ts`.
**What a junior would likely miss:** Letting the service layer see unauthenticated requests.

## Step 6 — `src/lib/validation/itemSchemas.ts`
**Why read this:** This is the item mutation boundary and the first place bad input should die.
**What to look for:** The strict object shapes and the zero-delta / nonnegative checks.
**What to trace:** Used by `src/app/api/items/route.ts`, `src/app/api/items/[itemId]/route.ts`, and `src/app/api/items/[itemId]/adjust-stock/route.ts`.
**What a junior would likely miss:** Trusting the UI to never send invalid stock numbers.

## Step 7 — `src/lib/validation/reservationSchemas.ts`
**Why read this:** It protects reservation creation and release before any stock math runs.
**What to look for:** The UUID item id, positive quantity, and release-reason checks.
**What to trace:** Used by `src/app/api/reservations/route.ts` and `src/app/api/reservations/[reservationId]/release/route.ts`.
**What a junior would likely miss:** Letting hold creation proceed with an empty reason or zero quantity.

## Step 8 — `src/domain/inventory.ts`
**Why read this:** It defines the canonical state shape for items, reservations, and alerts.
**What to look for:** `getAvailableQuantity()` and `isItemLowStock()`.
**What to trace:** Called by `src/services/inventoryService.ts`, `src/services/reservationService.ts`, and `src/services/alertService.ts`.
**What a junior would likely miss:** Storing derived stock values in multiple places.

## Step 9 — `src/repositories/inventoryRepository.ts`
**Why read this:** It is the persistence contract every service depends on.
**What to look for:** The method surface area is intentionally narrow and async.
**What to trace:** Implemented by `src/repositories/inMemoryInventoryRepository.ts`.
**What a junior would likely miss:** Letting services reach into repository internals instead of using the interface.

## Step 10 — `src/repositories/inMemoryInventoryRepository.ts`
**Why read this:** It is the current storage engine and the easiest place to see what data the services really mutate.
**What to look for:** The clone-on-read pattern and the deterministic list ordering.
**What to trace:** Called by all service singletons.
**What a junior would likely miss:** Returning live references and accidentally mutating state from the caller.
**Also notice:** Cloning protects the Maps from callers, but it also means every caller holds a *snapshot*. `updateItem()` merges whatever patch it receives (`src/repositories/inMemoryInventoryRepository.ts:90-94`), and `UpdateItemRecord` includes `reservedQuantity` (`src/repositories/inventoryRepository.ts:24`). Services compute new counter values from their snapshot and write them back as absolute numbers. Every repository method is `async`, so another request can run between the read and the write. Steps 11 and 13 show what that costs.

## Step 11 — `src/services/alertService.ts`
**Why read this:** It shows how alerts stay synchronized without a background worker.
**What to look for:** The open-alert update path versus the clear path.
**What to trace:** Called by `src/services/inventoryService.ts` and `src/services/reservationService.ts`.
**What a junior would likely miss:** Creating a new alert every time instead of updating the existing one.
**Also notice:** The "update instead of duplicate" rule holds only for sequential calls. `getOpenAlertByItemId()` (`:24`) and `createAlert()` (`:41-49`) are separate awaited calls. When two concurrent holds hit an item that has no open alert, both create one. This was run: two simultaneous holds on `BREAD-SD` produced **2** open alerts. Later, `getOpenAlertByItemId()` returns whichever one `.find()` reaches first (`inMemoryInventoryRepository.ts:176`), so the other stays open for good. Separately, the clear path still writes the message "... is below its reorder point" (`alertService.ts:58`, which uses `buildAlertMessage()` from `:17-19`). The run showed a `cleared` alert with exactly that message.

## Step 12 — `src/services/inventoryService.ts`
**Why read this:** This file owns item writes and the stock math rules.
**What to look for:** The negative-stock guard and the reserved-stock guard.
**What to trace:** Called by item API routes.
**What a junior would likely miss:** Moving stock validation into the UI or route layer only.
**Also notice:**
- `adjustStock()` requires a `reason` (`src/lib/validation/itemSchemas.ts:37`) but never stores it: `updateItem()` receives only `{ onHand }` (`inventoryService.ts:113-115`).
- Neither `createItem()` (`:51-64`) nor `updateItem()` (`:66-87`) checks that the SKU is unique. A duplicate `MILK-1L` was accepted by `createItem()` when run.
- `updateItem()` builds its patch as `{ sku: input.sku, name: input.name, unit: input.unit, reorderPoint: input.reorderPoint }` (`:74-79`). Fields the caller did not send are therefore present as `undefined`. The repository's spread (`inMemoryInventoryRepository.ts:90-94`) then overwrites the stored values with `undefined`. **Check (run):** a PATCH of `{ reorderPoint: 30 }` left the item with `sku`, `name`, and `unit` all `undefined`.
- Every mutation here calls `assertInventoryManager()` (`:31-35`) even though the route already gated the role. That is defense in depth, so a future caller that skips `withAuth()` is still checked.

## Step 13 — `src/services/reservationService.ts`
**Why read this:** This file owns the most important business workflow in the app.
**What to look for:** The permission-aware list scope, the hold creation path, and the double-release rejection.
**What to trace:** Called by reservation API routes.
**What a junior would likely miss:** Forgetting that release is a state transition with audit data.
**Also notice (all run, see the ladder):**
- `createHold()` reads the item (`:51`), checks availability (`:56-62`), and then writes `reservedQuantity: item.reservedQuantity + input.quantity` (`:64-66`), an absolute value from the snapshot. When two holds of 20 on a 24-unit item run concurrently, **both succeed**. That gives 40 units promised against 24 on hand, and `reservedQuantity` ends at 20 because one increment was lost. The senior note at `:72` names this race but places it after the counter write. The code takes no step against it.
- `releaseHold()` checks `status !== 'active'` (`:94-96`) and only then checks ownership (`:98-100`). A clerk probing another clerk's reservation therefore gets 404 for unknown IDs, 409 for released ones, and 403 for active ones. Those three answers reveal existence and status.
- Two concurrent releases of the same hold both succeed, with no 409. Two concurrent releases of *different* holds on the same item lose one decrement: in the run, both holds were released and `reservedQuantity` was left at 5 instead of 0.
- There is no "complete/sell" transition and no expiry. `ReservationStatus` is only `'active' | 'released'` (`src/domain/inventory.ts:8`).

---

## Exercise ladder

Each rung has a **Goal** and a **Check**. *(run)* means the check was executed while writing these docs, and the result is quoted.

### How the checks were run

`npm test` is `node --test` (`package.json:10`). On Node 22.16 that command was run against a `git archive` export of this repo. It discovered **0 tests and exited 0**, because Node's default test pattern does not match `tests/inventory.test.ts`. Re-running it with `--experimental-strip-types` found the file and failed with `ERR_MODULE_NOT_FOUND: Cannot find package '@/app'`. The `@/` alias exists only in `tsconfig.json:15-18`. Node does not read it.

To exercise the real code anyway, a scratch harness outside the repo loaded the archived `src/` with `--experimental-strip-types`. A `module.register()` resolve hook mapped `@/x` to `src/x.ts`. No source file was modified, and `zod` was never needed, because the services import only *types* from the validation files. The harness ran 15 checks, and all passed, meaning each observed behavior matched what the check asserted. The full list is in `docs/learning/testing-rationale.md`.

### Rung 1 — Role matrix
**Goal:** State what each of the four roles can do.
**Check (run):** Calling each helper in `src/lib/auth/roles.ts` for every role gave:

| Role | manage inventory | create hold | view all | release any | view alerts |
|---|---|---|---|---|---|
| owner | yes | yes | yes | yes | yes |
| manager | yes | yes | yes | yes | yes |
| clerk | no | yes | no | no | yes |
| viewer | no | no | no | no | no |

### Rung 2 — Header spoofing
**Goal:** Show that identity comes from the caller.
**Check (run):** `getSessionFromRequest()` with headers `x-user-id: anyone` and `x-user-role: owner` returned `{ userId: 'anyone', displayName: 'Unnamed User', role: 'owner' }`. With `x-user-role: admin` it returned `null`.

### Rung 3 — Seed consistency
**Goal:** Decide whether `src/data/seed.ts` matches the alert rule.
**Check (run):** `BREAD-SD` has `onHand 8`, `reservedQuantity 2`, and `reorderPoint 6` (`seed.ts:46-48`). Available stock is 6, and `isItemLowStock()` uses `<=` (`src/domain/inventory.ts:59`), so the item is low. The only seeded alert is for `SOAP-BAR` (`seed.ts:80-93`). The seed's own header comment names this exact mistake as a junior error (`seed.ts:5`).

### Rung 4 — Oversell race
**Goal:** Predict the outcome of two concurrent 20-unit holds on `MILK-1L` (24 on hand).
**Check (run):** Both fulfilled. The sum of active holds was 40, `onHand` was 24, and `reservedQuantity` was 20. **Control (run):** the same two holds run one after the other gave a 409 on the second.

### Rung 5 — Double release
**Goal:** Is "release twice" rejected?
**Check (run):** Sequentially, yes, the second call gets 409, which is what the repo's own test asserts. Concurrently, no: both calls were fulfilled.

### Rung 6 — Lost decrement
**Goal:** Release a 5-unit hold and a 3-unit hold on the same item at the same time.
**Check (run):** Both reservations ended `released`, but `reservedQuantity` was 5, not 0. Those 5 units are now permanently unavailable, and nothing will reconcile them.

### Rung 7 — Duplicate open alerts
**Check (run):** Two concurrent 1-unit holds on `BREAD-SD` produced 2 open alerts.

### Rung 8 — Enumeration through status codes
**Check (run):** `clerk-02` releasing `clerk-01`'s active hold got 403. After `clerk-01` released it, the same call from `clerk-02` got 409. An unknown UUID got 404.

### Rung 9 — Audit gaps
**Check (run):** After `adjustStock(delta: 10, reason: 'Received shipment #42')`, the returned item's keys were `id, sku, name, unit, onHand, reservedQuantity, reorderPoint, createdAt, updatedAt`. The reason does not appear anywhere.

### Rung 9b — Partial update
**Goal:** Predict what `PATCH /api/items/{id}` with `{ "reorderPoint": 30 }` does to the item's `name`.
**Check (run):** It becomes `undefined`, and so do `sku` and `unit`. See Step 12.

### Rung 9c — The stuck hold
**Goal:** After Rung 4's race, release both holds.
**Check (run):** The first release succeeds and takes `reservedQuantity` from 20 to 0. The second fails with 409, "The item record no longer matches the reservation quantity." (`reservationService.ts:107-112`), so that hold can never be released.

### Rung 10 — Fix one race
**Goal:** Make `createHold()` safe without a database.
**Check (not run, design exercise):** Add a repository method such as `reserve(itemId, qty)` that performs the check and the increment *synchronously*, with no `await` between them, inside the in-memory implementation. Then re-run Rung 4 and expect one 201 and one 409. In a real database, the equivalent is a conditional `UPDATE ... WHERE onHand - reservedQuantity >= qty`.
