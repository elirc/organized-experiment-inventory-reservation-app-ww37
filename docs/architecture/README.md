# Architecture Overview

This app is a small-store inventory reservation system built around three core workflows: create a hold, release a hold, and keep low-stock alerts in sync when inventory changes. The backend shape is intentionally production-style even though persistence is mocked in-memory for a no-install learning build.

Top-level folders map to the system like this:

- `src/app` contains the request entrypoints and the page shell. `src/app/api/reservations/route.ts` and `src/app/api/items/route.ts` are the server boundaries, while `src/app/page.tsx` renders the dashboard shell.
- `src/components` contains the client workbench. `src/components/dashboard/inventory-workbench.tsx` is the only interactive UI and it exercises the actual API routes with mock session headers.
- `src/lib` contains shared infrastructure: `src/lib/auth/session.ts` reads the fake session, `src/lib/middleware/withAuth.ts` enforces auth and roles, `src/lib/validation/*.ts` defines the Zod boundary, and `src/lib/http/api.ts` turns errors into JSON responses.
- `src/services` contains business logic. `src/services/reservationService.ts` owns hold/release rules, `src/services/inventoryService.ts` owns item changes and stock math, and `src/services/alertService.ts` keeps low-stock alerts aligned with item state.
- `src/repositories` contains the persistence boundary. `src/repositories/inventoryRepository.ts` defines the contract and `src/repositories/inMemoryInventoryRepository.ts` provides the current in-memory implementation.
- `src/domain` contains pure entities and helpers. `src/domain/inventory.ts` defines the item, reservation, and alert shapes plus derived stock helpers.
- `src/data` contains seed data for learning and demo use. **Correction:** an earlier version of this line said `src/data/seed.ts` "keeps the starting inventory consistent with the alert state". It does not. `BREAD-SD` (8 on hand, 2 reserved, reorder point 6, `seed.ts:46-48`) is low stock by `isItemLowStock()`, but the only seeded alert is for `SOAP-BAR`. This was confirmed by running the real seed through the domain helpers. See `docs/architecture/domain-model.md`.
- `tests` contains focused behavior tests. `tests/inventory.test.ts` pins the auth rejection, validation, state transition, and data-scoping rules.

The important architectural choice is that all request handlers call into services instead of touching the repository directly. That is why the route files stay small and the stateful rules live in `src/services/*.ts`.

## Layer map with line anchors

| Layer | File(s) | Owns | Key lines |
|---|---|---|---|
| Page | `src/app/page.tsx` | copy + `<InventoryWorkbench />` | `:10-29` |
| Client | `src/components/dashboard/inventory-workbench.tsx` | mock-session headers, fetch, forms | `buildHeaders` `:39-46`, `fetchJson` `:48-64`, `loadData` `:100-123` |
| Route | `src/app/api/**/route.ts` (9 handlers) | `withAuth` role list, Zod parse, one service call | e.g. `reservations/route.ts:20-30` |
| Auth | `src/lib/auth/session.ts`, `roles.ts`, `src/lib/middleware/withAuth.ts`, `withRole.ts` | header → `Session`; 401/403 | `withAuth.ts:19-39` |
| Errors | `src/lib/errors.ts`, `src/lib/http/api.ts` | `AppError` → JSON | `api.ts:29-41` |
| Validation | `src/lib/validation/*.ts` | strict Zod shapes | `itemSchemas.ts:10-39` |
| Services | `src/services/*.ts` | stock math, hold lifecycle, alert sync | `reservationService.ts:46-135` |
| Repository | `inventoryRepository.ts` (interface), `inMemoryInventoryRepository.ts` | Maps; every returned record is a shallow clone | interface `:72-87` |
| Domain | `src/domain/inventory.ts` | types + `getAvailableQuantity`, `isItemLowStock` | `:54-60` |

Each service module exports two things: a factory (`createReservationService(repository, alertSync)`) and a singleton wired to the module-level repository (`reservationService.ts:139`, `inventoryService.ts:128`, `alertService.ts:73`). Routes use the singletons. Tests use the factories, with a fresh `InMemoryInventoryRepository(createSeedData())` per test (`tests/inventory.test.ts:68-70`). That dependency injection is what makes the services testable without the server.

## What this build does not include (verified absences)

- **No persistence.** State lives in three `Map`s (`inMemoryInventoryRepository.ts:35-39`) and is lost when the process restarts.
- **No real authentication.** Identity comes from caller-supplied headers. See `docs/architecture/auth-and-permissions.md`.
- **No transactions or locking.** Concurrent requests can interleave at every `await`. The races are demonstrated in `docs/architecture/request-lifecycle.md`.
- **No sale or completion transition, and no reservation expiry.** `ReservationStatus` is `'active' | 'released'` only.
- **No alert reconciliation job.** Alerts are synced inline after each mutation. Nothing re-checks every item.
- **No general audit log.** Reservations carry creator and releaser fields. Stock adjustments record nothing about who or why.
- **No working test command.** `npm test` (`node --test`) discovers 0 tests on Node 22 and exits 0 (run). See `docs/learning/testing-rationale.md`.
- **No UI for `PATCH /api/items/[itemId]`.** The workbench submits to 4 endpoints only (`inventory-workbench.tsx:221`, `:252`, `:277`, `:303`).

## Sibling implementation

`organized-experiment-inventory-reservation-app` implements the same product on Prisma and PostgreSQL. It has serializable transactions, cookie sessions, a `COMPLETED` state, and a manual alert reconcile route. Comparing `createHold()` here with `createReservation()` there is the fastest way to see what a database transaction actually buys.
