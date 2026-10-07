# Domain Model

The app models a single store, so the core entities are inventory items, reservations, and low-stock alerts.

```mermaid
erDiagram
  InventoryItem ||--o{ InventoryReservation : has_holds
  InventoryItem ||--o{ LowStockAlert : triggers

  InventoryItem {
    string id
    string sku
    string name
    string unit
    number onHand
    number reservedQuantity
    number reorderPoint
  }

  InventoryReservation {
    string id
    string itemId
    string createdByUserId
    number quantity
    string status
  }

  LowStockAlert {
    string id
    string itemId
    number threshold
    number availableQuantity
    string status
  }
```

Entity ownership:

- `InventoryItem` is defined in `src/domain/inventory.ts` and its business rules are owned by `src/services/inventoryService.ts`.
- `InventoryReservation` is defined in `src/domain/inventory.ts` and its business rules are owned by `src/services/reservationService.ts`.
- `LowStockAlert` is defined in `src/domain/inventory.ts` and its lifecycle is owned by `src/services/alertService.ts`.

The junior mistake to avoid here is storing `availableQuantity` as an independent field. In this codebase it is always derived from `onHand - reservedQuantity` through `src/domain/inventory.ts`, which is why the service layer can safely recompute it after every mutation.

**Correction:** That is true for `InventoryItem`, but not for the whole model. `LowStockAlert` stores `availableQuantity` and `threshold` as fields (`src/domain/inventory.ts:45-46`). They are a snapshot taken at the alert's last sync (`src/services/alertService.ts:34`, `:46`, `:57`), and they go stale whenever the item changes without a sync. In the current code every item mutation does sync, so they stay current only as long as no write path skips the sync.

## The two derived rules

```ts
// src/domain/inventory.ts:54-60
getAvailableQuantity(item) = item.onHand - item.reservedQuantity
isItemLowStock(item)       = getAvailableQuantity(item) <= item.reorderPoint
```

"Low" includes equality. With `available === reorderPoint`, an item is low. The alert message says "is **below** its reorder point" (`alertService.ts:18`), which is slightly wrong at the boundary. `BREAD-SD` in the seed sits exactly at that boundary (8 − 2 = 6, reorder point 6).

## Invariants and who enforces them

There is no database, so nothing enforces anything except service code.

| Invariant | Enforced at | Gaps |
|---|---|---|
| `onHand >= 0` | `adjustStock()` `inventoryService.ts:98-103`; `createItemSchema` `nonnegative` (`itemSchemas.ts:15`) | none on the service paths |
| `onHand >= reservedQuantity` | `adjustStock()` `:105-111`; `createHold()` availability check `reservationService.ts:56-62` | concurrent `createHold()` calls break it (run: 40 held against 24 on hand) |
| `reservedQuantity == sum(active hold quantities)` | maintained incrementally by `createHold()` and `releaseHold()` | lost updates under concurrency (run: 5 phantom units); nothing recomputes it |
| `reservedQuantity >= 0` | `releaseHold()` refuses if `reservedQuantity < reservation.quantity` (`:107-112`) | — |
| SKU unique | **nowhere** | run: a duplicate `MILK-1L` was accepted by `createItem()`; `updateItem()` can also rename to an existing SKU |
| At most one open alert per item | `syncLowStockAlertForItem()` checks first (`alertService.ts:24`) | concurrent syncs create two (run) |
| Reservation `status` only moves `active → released` | `releaseHold()` `:94-96` | concurrent releases both pass (run) |
| `sku`, `name`, `unit` always present on an item | `createItemSchema` requires them (`itemSchemas.ts:12-14`) | `updateItem()` with a partial body writes `undefined` over them (run: a PATCH of `{ reorderPoint: 30 }` erased all three) |

## Reservation state machine

```
createHold() ──> active ──releaseHold()──> released
```

That is the whole machine (`src/domain/inventory.ts:8`). There is no `completed` or `sold` state, so there is no way to turn a hold into a sale that reduces `onHand`. To sell held stock, an operator has to release the hold and then call `adjust-stock` with a negative delta. Those are two separate requests with no link between them. There is no expiry either: the reservation has no `expiresAt` field.

`updateReservation()` in the repository accepts `quantity`, `reason`, and `status` (`src/repositories/inventoryRepository.ts:42-49`). No service calls it with anything except the release fields, but the contract would allow changing a hold's quantity without touching the item counter.

## Alert lifecycle

| Situation | What `syncLowStockAlertForItem()` does | Line |
|---|---|---|
| low, no open alert | **creates a new alert row** | `alertService.ts:41-49` |
| low, open alert exists | updates it in place | `:30-38` |
| not low, open alert exists | sets `status: 'cleared'` and `clearedAt` | `:52-62` |
| not low, no open alert | returns `null` and writes nothing | `:64` |

Because only *open* alerts are looked up (`getOpenAlertByItemId()`, `inMemoryInventoryRepository.ts:175-178`), each new low-stock episode creates a new row, and cleared rows accumulate as history. That differs from a one-row-per-item design. It also means "one open alert per item" depends entirely on the check-then-create in the sync method.

## Seed versus rules

`src/data/seed.ts`:
- `MILK-1L`: 24 on hand, 0 reserved, reorder point 10. Not low, and no alert. Consistent.
- `BREAD-SD`: 8 on hand, 2 reserved, reorder point 6. **Low** (6 ≤ 6), but **no alert** is seeded. Inconsistent, even though the seed's own header (`:5`) warns against this.
- `SOAP-BAR`: 4 on hand, 0 reserved, reorder point 5. Low, with an open alert (`:80-93`). Consistent.
- The one seeded reservation (2 × `BREAD-SD`, `clerk-01`) matches `BREAD-SD.reservedQuantity: 2`. Consistent.

`docs/architecture/README.md` claimed the seed "keeps the starting inventory consistent with the alert state". That claim has been corrected there.

## Lifetime of the data

`inventoryRepository` is a module-level singleton (`inMemoryInventoryRepository.ts:217`), seeded once when the module first loads (`:41-53`). All state is lost when the server process restarts. Under `next dev`, it may also be reset whenever the module is re-evaluated. If more than one server instance runs, each instance has its own separate inventory. The repository interface (`src/repositories/inventoryRepository.ts:72-87`) is the seam where persistent storage would plug in.
