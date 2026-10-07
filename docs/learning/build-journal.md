# Build Journal

## Stage Log

1. Defined the app as a single-store inventory reservation system with mock header auth and no multi-tenancy.
2. Chose an in-memory repository boundary instead of Prisma/Postgres for this learning build, while keeping the repository interface shaped so a Prisma adapter could be added later without rewriting services.
3. Built the domain, validation, auth, and repository layers first so the service layer could enforce real business rules instead of acting like glue.
4. Added the item, reservation, and alert services next so stock holds, releases, and low-stock alert sync all live in one reviewable place.
5. Added the API routes and dashboard workbench after the backend rules existed so the UI could exercise the real request path.
6. Added focused tests for auth rejection, schema rejection, invalid state transition, and data-scoped reads.

## PR Slices

### Slice 1 - Core domain, auth, validation, and repository boundary
Purpose: Establish the data model and the reusable request guardrails before any route logic exists.
Files with novel logic: `src/domain/inventory.ts`, `src/lib/auth/roles.ts`, `src/lib/auth/session.ts`, `src/lib/errors.ts`, `src/lib/http/api.ts`, `src/lib/middleware/withAuth.ts`, `src/lib/middleware/withRole.ts`, `src/lib/validation/itemSchemas.ts`, `src/lib/validation/reservationSchemas.ts`, `src/lib/validation/alertSchemas.ts`, `src/repositories/inventoryRepository.ts`, `src/repositories/inMemoryInventoryRepository.ts`, `src/data/seed.ts`.
Reviewer focus:
- `src/lib/middleware/withAuth.ts` near the `if (!session)` branch and the role-gate call. Verify 401 vs 403 behavior.
- `src/repositories/inMemoryInventoryRepository.ts` near the list/update methods. Verify clone-on-read and deterministic ordering.
- `src/lib/validation/itemSchemas.ts` and `src/lib/validation/reservationSchemas.ts` near the schema definitions. Verify the nonnegative, positive, and strict-object constraints.
Junior reviewer miss: approving the repository because it "works" without noticing that returning live references would leak mutable state.

### Slice 2 - Business services
Purpose: Put the stock math, hold/release workflow, and alert sync behind service functions.
Files with novel logic: `src/services/alertService.ts`, `src/services/inventoryService.ts`, `src/services/reservationService.ts`.
Reviewer focus:
- `src/services/reservationService.ts` near `createHold()` and `releaseHold()`. Verify the permission checks, availability check, and double-release rejection.
- `src/services/inventoryService.ts` near `adjustStock()`. Verify negative stock and reserved-stock guards.
- `src/services/alertService.ts` near `syncLowStockAlertForItem()`. Verify it updates an existing open alert instead of creating duplicates.
Junior reviewer miss: approving the service layer without checking that the alert sync is called after every stock-changing mutation.

### Slice 3 - API routes
Purpose: Expose the service layer through thin, reviewable HTTP handlers.
Files with novel logic: `src/app/api/items/route.ts`, `src/app/api/items/[itemId]/route.ts`, `src/app/api/items/[itemId]/adjust-stock/route.ts`, `src/app/api/reservations/route.ts`, `src/app/api/reservations/[reservationId]/release/route.ts`, `src/app/api/alerts/route.ts`.
Reviewer focus:
- `src/app/api/reservations/[reservationId]/release/route.ts` near the `withAuth()` wrapper and schema parse. Verify the handler cannot release without auth and body validation.
- `src/app/api/items/route.ts` near the POST handler. Verify only owners and managers can create items.
- `src/app/api/alerts/route.ts` near the query parse. Verify the alert state query is validated before the service is called.
Junior reviewer miss: approving the routes because they are "thin" without noticing that the role lists are the real security boundary.

### Slice 4 - Dashboard UI
Purpose: Give the app a realistic surface for exercising the API paths and mock auth headers.
Files with novel logic: `src/app/layout.tsx`, `src/app/page.tsx`, `src/components/dashboard/inventory-workbench.tsx`, `src/app/globals.css`.
Reviewer focus:
- `src/components/dashboard/inventory-workbench.tsx` near `loadData()` and the form submit handlers. Verify it hits the API routes and passes the mock session headers.
- `src/app/page.tsx` near the `InventoryWorkbench` render. Verify the page is just composition and not business logic.
- `src/app/globals.css` near the background and color variables. Verify the page has a deliberate visual direction rather than boilerplate styling.
Junior reviewer miss: approving the UI because it "looks good" while not checking whether it actually exercises the backend rules.

### Slice 5 - Tests and documentation
Purpose: Lock the most load-bearing behaviors and teach the architecture through code-anchored docs.
Files with novel logic: `tests/inventory.test.ts`, `docs/architecture/*.md`, `docs/learning/*.md`.
Reviewer focus:
- `tests/inventory.test.ts` near each test body. Verify the tests cover auth rejection, validation rejection, invalid transition, and scoped reads.
- `docs/architecture/request-lifecycle.md` and `docs/learning/flow-traces.md`. Verify every request trace names the real files and functions in the actual order.
- `docs/learning/build-journal.md` near the PR slices section. Verify the slices match the implementation boundaries.
Junior reviewer miss: skipping the docs because they are "just docs" even though they are the learning artifact for this project.

---

## Post-build review: which journal claims hold up

This section was added during a documentation review. Each claim below was checked against the code. Where the verdict cites *(run)*, the real services were executed (see `docs/learning/testing-rationale.md`).

| Journal claim | Verdict | Evidence |
|---|---|---|
| Stage 2: the repository interface lets "a Prisma adapter be added later without rewriting services" | partly | The interface is a clean seam (`inventoryRepository.ts:72-87`). But the services do read-compute-write across separate calls (`reservationService.ts:51-66`). A database adapter alone would inherit the same races unless the contract gains atomic operations or a transaction scope. |
| Stage 3: services "enforce real business rules instead of acting like glue" | holds for single requests | the guards at `inventoryService.ts:98-111` and `reservationService.ts:56-62`, `:94-96`, `:107-112` all fire sequentially *(run)* |
| Stage 6: tests for auth rejection, schema rejection, invalid transition, data-scoped reads | the tests exist; the command does not run them | `node --test` → 0 tests, exit 0 *(run)* |
| Slice 1 reviewer focus: "Verify clone-on-read" | holds | `inMemoryInventoryRepository.ts:22-32` |
| Slice 1 reviewer focus: strict-object constraints | holds | every schema calls `.strict()` |
| Slice 2 reviewer focus: "Verify it updates an existing open alert instead of creating duplicates" | holds sequentially only | two concurrent holds created two open alerts *(run)* |
| Slice 2 junior miss: "alert sync is called after every stock-changing mutation" | holds | `inventoryService.ts:62`, `:85`, `:122`; `reservationService.ts:84`, `:133` |
| Slice 3: "the role lists are the real security boundary" | not accurate | The role lists are only as strong as the headers they read. Any caller can claim any role *(run)*. The lists are a correctness boundary, not a security one. |
| Slice 4: the UI "exercises the backend rules" | holds | the 4 form submissions plus `loadData()` hit real routes |
| Slice 5: "Verify the slices match the implementation boundaries" | holds | each file named in the slices exists at that path |

## Defects found in review that the slices did not anticipate

1. **Partial metadata update wipes fields.** `inventoryService.updateItem()` (`:74-79`) passes `undefined` for omitted fields, and the repository spread (`inMemoryInventoryRepository.ts:90-94`) stores them. *(run)*
2. **Oversell and lost updates under concurrent requests.** `createHold()` and `releaseHold()`. *(run)*
3. **The hold gets stuck after a lost increment.** The release guard at `reservationService.ts:107-112` can then never pass. *(run)*
4. **Seed inconsistency.** `BREAD-SD` is low with no alert. *(run)*
5. **Stock adjustment reason is discarded.** `inventoryService.ts:113-115`. *(run)*
6. **Release leaks other clerks' hold status** through 409 versus 403. *(run)*
7. **The viewer dashboard empties itself** (`inventory-workbench.tsx:105-119`). *(by reading)*
8. **`npm test` is a silent no-op.** *(run)*

## Decisions the journal does not record

### No sale/complete transition
`ReservationStatus` is `'active' | 'released'`. To sell held stock, an operator has to release the hold and then adjust stock separately, which is two requests with no atomicity and no link between them in the data. The sibling Prisma implementation has a `COMPLETED` state that decrements both counters in one transaction. Choosing not to model that is a product decision that should be written down.

### No expiry
Holds have no `expiresAt`. A forgotten hold reserves stock until someone releases it by hand.

### 400 for validation errors
`toErrorResponse()` uses 400 (`src/lib/http/api.ts:35`). That is a reasonable choice. Note it because clients and docs elsewhere often assume 422.

### Error message reveals the role model
`assertRoleAllowed()` lists the allowed roles in the 403 message (`withRole.ts:14`). That is useful while learning. In a real deployment it is a small information leak.

## What a reviewer at each level would catch here

- **Junior:** the header auth, which the code itself labels as mock.
- **Mid-level:**
  - the literal role lists in routes versus the unused `canReadAlertsAction()` and `privilegedRoles`;
  - the dropped `reason`;
  - the duplicate-SKU gap;
  - the viewer dashboard.
- **Senior:**
  - every `await` between a read and its dependent write is a race window, even in single-threaded Node;
  - the partial-update bug in `updateItem()`;
  - a test script that reports success with zero tests.
