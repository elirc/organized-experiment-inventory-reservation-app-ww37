# Testing Rationale

## POST /api/items rejects clerk writes with 403 in tests/inventory.test.ts
This test is worth keeping because authorization bugs usually show up as "the button was hidden" while the API still accepts the write. A clerk should not be able to create item records, and the route-level `withAuth()` guard in `src/app/api/items/route.ts` is the thing that actually enforces that.

A more thorough production suite would add an integration test for each privileged route, plus a regression test that proves a manager can still create items while a clerk gets the same 403 response body shape.

## createHoldSchema rejects invalid hold payloads in tests/inventory.test.ts
This test is worth keeping because the reservation workflow depends on the request boundary rejecting bad quantities and malformed item ids before any stock math runs. If this regressed, the service layer would be forced to guess what the client meant.

A more thorough production suite would verify the exact validation messages and exercise both the hold creation route and the schema so we catch mismatches between the HTTP payload and the Zod contract.

## releaseHold rejects a second release of the same reservation in tests/inventory.test.ts
This test is worth keeping because release is a state transition, not a simple update. Without this guard, a stale client could release the same hold twice and inflate available stock.

A more thorough production suite would add a route-level integration test for `src/app/api/reservations/[reservationId]/release/route.ts` and a concurrency regression test that simulates two release attempts racing each other.

## listReservations scopes clerk visibility to the clerk's own holds in tests/inventory.test.ts
This test is worth keeping because data leakage is easy to miss when the UI filters records locally. The service layer is responsible for scoping reservation reads by `createdByUserId` for non-manager roles, so this test protects that backend rule.

A more thorough production suite would verify the same behavior through the route handler in `src/app/api/reservations/route.ts` and add a manager-case test proving elevated roles still see all reservations.

---

## Does `npm test` run these tests? (run)

No. `package.json:10` defines `"test": "node --test"`. Two attempts were made on Node 22.16 against a `git archive` export of this repo, with no `node_modules` present:

| Command | Result |
|---|---|
| `node --test` | `# tests 0`, `# pass 0`, **exit code 0**. Node's default discovery patterns do not include `.ts` files, so `tests/inventory.test.ts` is never found, and the run "passes" with nothing tested |
| `node --experimental-strip-types --test` | the file is found and fails with `ERR_MODULE_NOT_FOUND: Cannot find package '@/app'`. The `@/*` alias lives in `tsconfig.json:15-18`, and Node ignores tsconfig paths |

Even with the alias solved, the first test imports `src/app/api/items/route.ts`, which pulls in `zod` through `src/lib/validation/itemSchemas.ts` and `src/lib/http/api.ts`. That needs installed dependencies. So in CI, `npm test` would report success while testing nothing. That is the most important finding about this suite. A loader such as `tsx`, or a test runner that understands tsconfig paths, needs to be added and wired into the script.

## What each test actually proves (by reading)

| Test | Lines | Real code exercised | Not exercised |
|---|---|---|---|
| clerk `POST /api/items` → 403 | `tests/inventory.test.ts:38-53` | route → `withAuth` → `assertRoleAllowed` | the service-level `assertInventoryManager()` (`inventoryService.ts:31-35`), which the route gate shadows |
| `createHoldSchema` rejects bad payload | `:55-64` | the schema | *which* rule fired. The payload breaks three at once (not a UUID, quantity 0, blank reason), so deleting any one rule still fails the parse |
| second release → 409 | `:66-102` | `createHold()` + `releaseHold()` sequentially on a fresh repository | concurrent releases (see below) |
| clerk list scoping | `:104-130` | `listReservations()` with a manager hold present | that the manager sees both. It also relies on the seeded `clerk-01` hold to make `length > 0` (`:124`) |

## Checks that were run instead

A harness outside the repo loaded the archived `src/` unmodified, with `node --experimental-strip-types` and a `module.register()` hook that maps `@/x` to `src/x.ts`. The services import only *types* from the Zod schema files, so `zod` was not needed. All checks passed, meaning each observed behavior matched the assertion written for it:

| # | Check | Observed |
|---|---|---|
| 1 | two concurrent `createHold(20)` on 24-unit `MILK-1L` | both fulfilled; 40 held, `onHand` 24, `reservedQuantity` 20 |
| 2 | same two holds run sequentially | second rejected with 409 |
| 3 | concurrent double release of one hold | both fulfilled |
| 4 | concurrent release of a 5-hold and a 3-hold on one item | both released; `reservedQuantity` 5 |
| 5 | seed: `BREAD-SD` low with no alert | available 6, reorder point 6; alerts only for `SOAP-BAR` |
| 6 | clerk-02 releasing clerk-01's hold | 403 while active, 409 once released, 404 for an unknown UUID |
| 7 | `adjustStock` with a reason | reason absent from the stored item |
| 8 | cleared alert message | `cleared \| Hand Soap is below its reorder point of 5.` |
| 9 | duplicate SKU via `createItem` | accepted; two `MILK-1L` items |
| 10 | header session | `x-user-role: owner` → owner session; `admin` → `null` |
| 11 | baseline: the repo's sequential double-release test scenario | 409, as the repo test expects |
| 12 | two concurrent `createHold(1)` on `BREAD-SD` | 2 open alerts |
| 13 | role matrix dump | see `docs/learning/guided-reading-path.md`, Rung 1 |
| 14 | `updateItem(id, { reorderPoint: 30 })` | returned item serializes to `{"reorderPoint":30}`; `sku`, `name`, and `unit` are `undefined`; the open alert's `itemSku` became `undefined` |
| 15 | after check 1's race, release hold A then hold B | B rejected with 409 "The item record no longer matches the reservation quantity." B can never be released |

## Tests worth adding, tied to findings

1. **A test command that runs.** First, make `npm test` execute `tests/inventory.test.ts`, and assert in CI that the test count is greater than zero.
2. **Concurrent holds.** `Promise.allSettled` with two holds that each fit alone but not together → expect exactly one fulfilled and one rejected with 409. This fails today (check 1).
3. **Concurrent release.** Two releases of one hold → expect one 409. This fails today (check 3).
4. **Seed consistency.** For each seeded item, `isItemLowStock(item)` should equal "has an open alert". This fails today (check 5).
5. **Release information leak.** A non-owner clerk should get the same status code for "released", "active", and "unknown". This fails today (check 6).
6. **Schema rules one at a time.** Valid payload plus one broken field per case.
7. **Viewer dashboard.** A component or integration test that a viewer still sees items when alerts return 403.
8. **Partial metadata update.** `updateItem(id, { reorderPoint: 30 })` must leave `sku`, `name`, and `unit` unchanged. This fails today (check 14), and it is the highest-priority test on this list.
