# Auth and Permissions

Auth is intentionally explicit and header-based in this learning build. `src/lib/auth/session.ts` reads `x-user-id`, `x-user-name`, and `x-user-role` from the incoming request and turns them into a `Session` object. If the headers are missing or the role is invalid, the request never reaches the business logic.

Permission enforcement is centralized in `src/lib/middleware/withAuth.ts` and `src/lib/middleware/withRole.ts`. The route wrappers call `withAuth()` first, which rejects unauthenticated requests with `401` and blocks forbidden roles with `403` before the handler body runs. The actual role rules live in `src/lib/auth/roles.ts` as helpers such as `canManageInventory()`, `canCreateHold()`, and `canViewAllReservations()`.

Concrete examples from the code:

- `src/app/api/items/route.ts` uses `withAuth(... { roles: ['owner', 'manager'] })` so only managers and owners can create items.
- `src/app/api/items/[itemId]/adjust-stock/route.ts` uses the same role gate because stock adjustments are inventory mutations, not UI-only actions.
- `src/services/reservationService.ts` checks `canViewAllReservationAction()` and the reservation owner before releasing a hold, so clerks can only release their own reservations. **Correction on ordering:** these checks run *after* the existence check (`:89-92`, 404) and the status check (`:94-96`, 409). They do not run before the reservation is touched. The ownership check is at `:98-100`. A clerk can therefore learn whether someone else's reservation exists (404 versus 403) and whether it has been released (409 versus 403). This was verified by running the real service.
- `src/services/reservationService.ts` also scopes `listReservations(session)` to `createdByUserId` for non-manager roles, which is the data-isolation rule this app uses instead of multi-tenancy.

Multi-tenancy is not included because the product requirement describes one small store, not multiple organizations or tenants. If we added tenants later, we would need to thread `tenantId` through `src/lib/auth/session.ts`, all route contexts, `src/repositories/inventoryRepository.ts`, and every repository method that currently reads or writes items, reservations, or alerts. The important thing would be making tenant scoping impossible to forget, not sprinkling `tenantId` checks in the UI.

The senior concern in this design is that the auth headers are only a learning substitute. In a real deployment, `src/lib/auth/session.ts` would become an adapter over a real session source, but `withAuth.ts` and the service-layer authorization checks should stay in place.

## What "authenticated" means here

`getSessionFromRequest()` (`src/lib/auth/session.ts:16-30`) trusts three request headers:
- `x-user-id` is required and trimmed.
- `x-user-name` defaults to `'Unnamed User'`.
- `x-user-role` must be one of `owner | manager | clerk | viewer` (`src/lib/auth/roles.ts:8`, checked by `isUserRole()` at `:14-16`).

Nothing is signed, nothing is looked up, and nothing expires. **Check (run):** a request with `x-user-id: anyone` and `x-user-role: owner` produced an owner session. So the 401/403 split is a *shape* check, not a security boundary. Any HTTP client can choose its role. The docs' phrase "learning substitute" is accurate. Do not read "the request never reaches the business logic" as a security claim.

## Route-by-route gates (verified)

| Handler | `withAuth` roles | Line | Service-level check |
|---|---|---|---|
| `GET /api/items` | any valid session | `src/app/api/items/route.ts:14` | none |
| `POST /api/items` | owner, manager | `:23` | `assertInventoryManager` (`inventoryService.ts:52`) |
| `GET /api/items/[itemId]` | any valid session | `src/app/api/items/[itemId]/route.ts:18` | none |
| `PATCH /api/items/[itemId]` | owner, manager | `:34` | `assertInventoryManager` (`inventoryService.ts:67`) |
| `POST /api/items/[itemId]/adjust-stock` | owner, manager | `adjust-stock/route.ts:19` | `assertInventoryManager` (`inventoryService.ts:90`) |
| `GET /api/reservations` | any valid session | `src/app/api/reservations/route.ts:14` | scoped by role (`reservationService.ts:37-43`) |
| `POST /api/reservations` | owner, manager, clerk | `:23` | `canCreateHoldAction` (`reservationService.ts:47-49`) |
| `POST /api/reservations/[id]/release` | owner, manager, clerk | `release/route.ts:19` | owner-or-privileged (`reservationService.ts:98-100`) |
| `GET /api/alerts` | owner, manager, clerk | `src/app/api/alerts/route.ts:14` | none |

Every handler goes through `withAuth()`, and no route is public. The role lists are string literals in each route, not calls to `roles.ts`. Today they agree with the helpers, as the Rung 1 matrix in `docs/learning/guided-reading-path.md` shows. A `viewer` can list items, read a single item, and list reservations, which is always empty for a viewer because they cannot create holds. A viewer cannot see alerts.

## Inside `withAuth()`

`src/lib/middleware/withAuth.ts:19-39`:
1. Parse the session. If it is missing or invalid, return `401 UNAUTHORIZED` (`:24-28`). This happens before the `try`, so it never reaches `toErrorResponse()`.
2. If `options.roles` is set, call `assertRoleAllowed()` (`:31-33`). It throws `403` with a message listing the allowed roles: "You must be one of owner, manager to ...". That message reveals the role model to the caller.
3. Run the handler. Any thrown `AppError` → its status. `ZodError` → **400** `VALIDATION_ERROR` with `issues` (`src/lib/http/api.ts:34-38`). Anything else → `500` (`:40`).

Body parsing happens *inside* the handler, after the role gate. So for a forbidden role, malformed JSON yields 403, not 400. Malformed JSON from an allowed role makes `request.json()` throw a `SyntaxError`. That is neither an `AppError` nor a `ZodError`, so the client gets **500**, not 400.

## Unused authorization helpers

- `privilegedRoles` (`roles.ts:12`): no callers.
- `canReadAlertsAction()` (`withRole.ts:34-36`): no callers. The alerts route hardcodes its list instead.
- `validationError()` (`src/lib/errors.ts:38-40`): no callers. Validation errors come from Zod and go through `toErrorResponse()`.

## Findings

1. **Identity is caller-asserted.** This is by design for a learning build. It must not ship.
2. **Status codes leak reservation state across clerks.** See the correction above. Fix it by checking visibility first and returning 404 for anything the caller cannot see, before any status check.
3. **Viewer dashboard is empty.** `inventory-workbench.tsx:105-119` loads alerts in the same `Promise.all` as items. The 403 for a viewer's alerts request discards all the data. The API is behaving correctly; the bug is in the client.
4. **Release permission is two-layered and inconsistent with listing.** The route allows `clerk`. The service allows a clerk to release only their own hold (`reservationService.ts:98`). The first clause, `!canViewReservation(...)`, is redundant with the second for clerks, because a clerk can view a reservation exactly when they own it (`:30-32`).

## Debugging scenarios

- **"Every request returns 401."** Check that the client sends `x-user-id` and a lowercase role. `isUserRole('Manager')` is false, because the comparison is case-sensitive (`roles.ts:15`).
- **"Clerk gets 403 releasing a hold they can see in the list."** They cannot see it, because the list is scoped (`reservationService.ts:41-43`). Look for a second tab or a pasted ID.
- **"Viewer sees an empty dashboard with an error banner."** This is expected with the current client. See finding 3.
- **"POST with a typo in the JSON returns 500."** That is the `SyntaxError` path described in "Inside `withAuth()`".
