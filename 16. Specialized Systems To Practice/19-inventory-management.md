# Design an Inventory Management System

This mock interview designs inventory across warehouses, stores, sellers, and sales channels. It distinguishes physical on-hand stock from reserved, allocated, available-to-promise, in-transit, damaged, and shipped quantities; uses idempotent immutable movements plus transactional balance snapshots; prevents oversell at the reservation authority; and reconciles digital state with physical counts.

## 1. Interview Prompt

> Design an inventory management system for a large retailer. It should track stock across warehouses, support checkout reservations, transfers, receipts, shipment, returns, and prevent overselling.

## 2. Clarifying Conversation

**Candidate:** Is inventory tracked only by SKU quantity, or also serial numbers, lots, and expiration?

**Interviewer:** Start with quantity by SKU and location. Discuss lot/serial extensions.

**Candidate:** Which channels consume inventory?

**Interviewer:** Web/mobile orders, physical stores, and marketplace channels. Several fulfillment locations can serve one order.

**Candidate:** Is zero oversell absolute, and can we under-sell through safety stock?

**Interviewer:** The system must not intentionally reserve more than available allocation. Temporary under-selling is acceptable. Physical discrepancies still occur and must be reconciled.

**Candidate:** What scale?

**Interviewer:** 100 million SKUs, 10,000 locations, 500 million inventory movements/day, and flash sales on individual SKUs.

**Candidate:** How long are checkout holds?

**Interviewer:** Usually ten minutes, configurable by channel/product.

## 3. Functional Requirements

- Receive inventory into a location.
- Adjust for count correction, damage, loss, or quarantine with reason/audit.
- Query available-to-promise by SKU/location/channel.
- Reserve quantity idempotently with expiry.
- Commit/allocate reservation to an order.
- Release or expire reservation.
- Pick, pack, ship, cancel, and return stock through valid transitions.
- Transfer inventory between locations with in-transit state.
- Publish inventory changes to catalog, checkout, warehouse, and analytics.
- Reconcile ledger/balance and physical cycle counts.
- Support safety stock and channel allocation.

## 4. Non-Functional Requirements

| Requirement | Meaning |
|---|---|
| Reservation correctness | Atomic conditional decrement/hold at owner |
| Auditability | Every movement has immutable reason/reference/actor |
| Read scale | Availability views may be cached/derived with freshness contract |
| Hot SKU | Flash demand cannot overload one balance key uncontrolled |
| Idempotency | Replayed order/warehouse events do not change quantity twice |
| Recovery | Rebuild balances and reconcile physical/provider differences |
| Isolation | One warehouse/channel/hot SKU issue has bounded blast radius |
| Precision | Integer quantities in smallest tracked unit; no silent negative stock |

## 5. Scale Estimation

~~~text
500 million movements/day
500,000,000 / 86,400 ~= 5,800 movements/second average
assume 10x peak          ~= 58,000 movements/second
~~~

Movement fanout may update balance, order projection, availability, analytics, replenishment, and marketplace channels, producing billions of downstream events/day.

Key cardinality upper bound is not `100M x 10K` because most SKUs are not in every location, but active `(sku, location, condition, owner/channel)` combinations can still be hundreds of millions.

Flash-sale traffic is skewed to one SKU allocation; average throughput does not prove that key can handle reservation demand.

## 6. Inventory Quantity Model

Define quantities precisely:

~~~text
on_hand       physically recorded at location
reserved      temporarily held for checkout/order
allocated     committed to an order/fulfillment task
picked        removed from shelf but not shipped
in_transit    moving between locations
damaged       physically present but not sellable
quarantined   blocked pending inspection
safety_stock  intentionally unavailable buffer
~~~

One possible formula:

~~~text
available_to_promise
= sellable_on_hand
 - active_reserved
 - allocated_not_removed
 - safety_stock
 - channel_reserved_capacity
~~~

Do not use one ambiguous `inventory_count` column.

## 7. Core Entities

~~~text
SKU(sku_id, unit, product_ref, state, version)
Location(location_id, type, region, state, version)
StockBalance(sku_id, location_id, condition, owner,
             on_hand, reserved, allocated, picked,
             safety_stock, version, updated_at)
InventoryMovement(movement_id, sku_id, location_id,
                  type, quantity, from_bucket, to_bucket,
                  business_ref, reason, actor, occurred_at)
Reservation(reservation_id, order/checkout_id, sku_id, location_id,
            quantity, state, expires_at, version)
Transfer(transfer_id, source, destination, state, version)
TransferLine(transfer_id, sku_id, quantity_shipped, quantity_received)
CycleCount(count_id, location, sku, observed, expected, state)
AllocationPolicy(sku/channel/region, safety stock, quota, version)
~~~

Balance is fast current state; movement history is immutable audit/rebuild input.

## 8. API Design

### Reserve

~~~http
POST /v1/inventory/reservations
Idempotency-Key: order-842-line-1-reserve-v1

{
  "reservationId": "res-991",
  "orderId": "order-842",
  "skuId": "sku-42",
  "quantity": 2,
  "candidateLocations": ["wh-1", "wh-2"],
  "expiresAt": "2026-07-17T16:10:00Z"
}
~~~

### Commit reservation

~~~http
POST /v1/inventory/reservations/res-991/commit
Idempotency-Key: order-842-confirm-v1
~~~

### Release

~~~http
POST /v1/inventory/reservations/res-991/release
Idempotency-Key: order-842-cancel-v1
~~~

### Adjustment

~~~http
POST /v1/inventory/adjustments
Idempotency-Key: cycle-count-771-adjustment

{"skuId":"sku-42","locationId":"wh-1","delta":-3,
 "reason":"PHYSICAL_COUNT_DIFFERENCE"}
~~~

Never expose unrestricted arbitrary delta to ordinary callers; operation/role/reason determines allowed movement.

## 9. High-Level Architecture

~~~mermaid
flowchart LR
    ORD["Order/checkout"] --> API["Inventory command API"]
    WH["Warehouse/store systems"] --> API
    API --> ROUTE["SKU-location ownership router"]
    ROUTE --> BAL[("Transactional balances/reservations")]
    BAL --> MOV[("Immutable movement ledger")]
    BAL --> OB["Transactional outbox"]
    OB --> EV["Partitioned inventory event stream"]
    EV --> VIEW["Availability views/cache"]
    EV --> REP["Replenishment/analytics/channels"]
    TIMER["Reservation expiry workers"] --> BAL
    REC["Reconciliation/cycle count"] --> API
~~~

Command path uses authoritative owned balance. Browse/catalog/marketplace availability reads derived views.

## 10. Inventory Movement Ledger

Model state changes as named movements, not direct unaudited updates:

~~~text
RECEIPT:        external/in-transit -> on_hand
RESERVE:        available notion -> reserved
RELEASE:        reserved -> available notion
ALLOCATE:       reserved -> allocated
PICK:           allocated -> picked
SHIP:           picked/on_hand -> shipped/external
DAMAGE:         sellable -> damaged
TRANSFER_SHIP:  source on_hand -> in_transit
TRANSFER_RECEIVE: in_transit -> destination on_hand
ADJUSTMENT:     correction with approval/reason
~~~

One local transaction writes movement, updates balance buckets/version, dedupe record, and outbox. Movement quantity is positive; direction comes from type/from/to fields.

Never edit/delete an old movement to correct it. Post a compensating adjustment/reversal with reference.

## 11. Reservation Invariant

At one SKU-location owner:

~~~text
available_to_promise >= requested quantity
~~~

Atomic transaction:

1. Deduplicate reservation command.
2. Check allocation policy and balance version.
3. Increment `reserved` only if formula remains nonnegative.
4. Create `ACTIVE` reservation with server expiry.
5. Append `RESERVE` movement and outbox event.
6. Commit.

Illustrative condition:

~~~sql
UPDATE stock_balance
SET reserved = reserved + :quantity,
    version = version + 1
WHERE sku_id = :sku
  AND location_id = :location
  AND on_hand - reserved - allocated - safety_stock >= :quantity;
~~~

The full transaction also writes reservation/movement. Affected row count zero means insufficient or conflicting state.

## 12. Reservation State Machine

~~~mermaid
stateDiagram-v2
    [*] --> ACTIVE
    ACTIVE --> COMMITTED
    ACTIVE --> RELEASED
    ACTIVE --> EXPIRED
    COMMITTED --> ALLOCATED
    COMMITTED --> RELEASED: order cancelled before allocation
    ALLOCATED --> PICKED
    PICKED --> SHIPPED
    ALLOCATED --> RELEASED: fulfilment cancellation/reversal
~~~

Exact fulfillment buckets vary. Allowed transitions and quantity movements must agree atomically.

Late commit after logical expiry fails even if expiry worker has not released physically. If payment is in progress, checkout can request a bounded explicit extension before expiry under policy.

## 13. Idempotency and Deduplication

Stable IDs:

- Reservation ID from order line/attempt
- Movement ID from business event
- Transfer line operation ID
- Warehouse scan event ID
- Cycle-count adjustment ID

Command stores canonical request hash and outcome. Same ID with different SKU/quantity/location is conflict.

Consumer inbox/dedupe and business movement commit in the same transaction. Transport dedupe TTL alone is insufficient for late warehouse/offline event replay; movement ID uniqueness can be retained for the audit lifetime.

## 14. Location Selection

Order may provide candidate locations; inventory/fulfillment chooses based on:

- Available stock and safety buffer
- Delivery promise/distance
- Split-shipment count
- Warehouse capacity/cutoff
- Shipping cost
- Lot/expiry requirements
- Seller/owner/channel allocation

For one line, attempt locations in ranked deterministic order under deadline. For multi-line order, allocation is an optimization problem: minimize split/cost while meeting availability and promise.

Options:

- Central planner proposes allocation, then each location reserves.
- If partial reservations fail, release and replan.
- Reserve scarce lines first.

Do not hold locks across several warehouse databases while optimizing.

## 15. Multi-Line Order Saga

An order with several SKU-locations cannot be one local transaction.

~~~text
reserve line A at wh-1
reserve line B at wh-2
line C fails
-> release A/B or accept partial/backorder according to order policy
~~~

Order/inventory orchestrator stores every reservation outcome and compensates idempotently. Product decision may allow split order, backorder, substitute, or all-or-none cart.

Temporary reserved units during saga reduce availability. Set deadlines and release promptly.

## 16. Reservation Expiry

Use server timestamp and two controls:

- Logical expiry checked by every command.
- Timer/expiry-index workers release physically.

Expiry operation conditionally changes only `ACTIVE` reservation whose deadline passed, decrements reserved, appends `EXPIRE`, and emits event in one transaction.

Reconciliation scans old active reservations and compares to order/payment state. Blind expiry can release stock from a confirmed order if state transition messages were lost; reservation commit and order saga need durable command/retry and a short recovery policy.

## 17. Receiving Inventory

Purchase order/advance shipment notice creates expected receipt. At dock:

1. Scan shipment/container/SKU/lot.
2. Record actual quantity and condition idempotently.
3. Put into quarantine/receiving bucket if inspection required.
4. On acceptance, move to sellable on-hand.
5. Differences create discrepancy case, not silent overwrite.

Offline handheld devices need globally unique scan IDs and local queue. Replayed scans must not double receipt.

## 18. Pick, Pack, and Ship

- Allocation creates fulfillment task/reserves location units.
- Picker scan moves quantity to picked/tote state.
- Packing verifies correct item/order and creates package.
- Shipping confirmation moves picked/on-hand out of location and emits shipment/inventory event.

Each scan is state/version/idempotency checked. Picking wrong/damaged item creates reversal/exception movement.

Order status and carrier label are separate domains; inventory does not declare customer delivery.

## 19. Transfers

Transfer state:

~~~text
PLANNED -> RESERVED_AT_SOURCE -> SHIPPED_IN_TRANSIT
        -> PARTIALLY_RECEIVED -> RECEIVED/CLOSED
~~~

Source shipment reduces source on-hand and increases in-transit owned quantity. Destination receipt decreases in-transit and increases destination quarantine/on-hand.

Do not instantly decrement source and increment destination at shipment time; that invents physical stock at destination.

Partial/lost/damaged transfer differences create adjustment/discrepancy with audit and reconciliation.

## 20. Returns

Customer return received is not immediately sellable:

~~~text
RETURN_RECEIVED -> INSPECTION
INSPECTION -> SELLABLE | REFURBISH | DAMAGED | DISPOSED
~~~

Refund can occur before/after inspection according to order policy, but inventory condition state remains explicit.

Use original order/serial/lot references to prevent duplicate/fraudulent receipt. Return movement and refund are coordinated but owned by separate domains.

## 21. Cycle Counts and Reconciliation

Physical reality can diverge due to theft, damage, missed scans, unit errors, or software bugs.

Cycle count:

1. Snapshot expected balance/version for count scope.
2. Count physical units under operational process.
3. Account for movements during count or temporarily freeze/bin partition.
4. Compare expected versus observed.
5. Require approval above threshold.
6. Post immutable adjustment movement.
7. Investigate recurring root cause.

System reconciliation also verifies:

- Balance equals fold of movements from checkpoint.
- Active reservations sum equals reserved bucket.
- Allocations/picks match fulfillment tasks.
- In-transit sums match open transfers.
- Channel views match source within lag objective.

## 22. Availability Read Models

Consumers need different views:

- Product page: region-level `IN_STOCK/LOW/OUT`, approximate.
- Checkout: authoritative reservable quantity/command.
- Store associate: location/bin detail with operational freshness.
- Marketplace channel: allocated publishable quantity with safety buffer.
- Replenishment: forecasts plus on-hand/in-transit/allocated.

Publish versioned availability events and materialize each view. Never expose exact raw stock publicly if it creates scraping/security/business risk.

Read model lag can cause failed reservation, but cannot cause authoritative oversell.

## 23. Channel Allocation and Safety Stock

Shared stock sold on web, store, and external marketplaces can oversell due to channel update lag.

Strategies:

- Central reservation for every channel order.
- Allocate bounded stock quota to each channel and reconcile/rebalance.
- Publish available minus safety buffer to slow external channels.
- Reduce/stop channel listing when event lag exceeds threshold.

Channel quotas improve autonomy but strand inventory. Dynamic leases balance utilization against oversell/error budget.

Safety stock is a business policy/version, not hidden manual subtraction.

## 24. Flash Sale and Hot SKU

A single SKU-location counter becomes hot.

Controls:

1. Cache product page; do not cache reservation result.
2. Waiting room/admission limits mutation QPS.
3. Authenticate/rate-limit one purchase per eligible user if policy.
4. Preallocate bounded stock leases to reservation shards/cells.
5. Each shard conditionally reserves only within local allocation.
6. Return unused leases and reconcile global sum.
7. Short reservation expiry and queue backpressure.

Leases ensure:

~~~text
sum(shard remaining + shard reserved/booked allocation)
<= globally allocated sale stock
~~~

If strict global owner can handle admitted rate, keep one authoritative counter. Leasing is justified only by measured hot-key limit.

## 25. Lot, Batch, Expiry, and Serial Extensions

### Lot/batch

Balance key adds lot, manufacture/expiry, quality status. Allocation may use FEFO (first-expire-first-out).

### Serial number

Each physical unit has identity/state/location/ownership. Reservation may choose SKU quantity first and bind serial at pick, or reserve serial for regulated/high-value goods.

### Unit of measure

Conversions must be explicit/versioned; avoid rounding half a case incorrectly. Track smallest relevant integer unit and packaging relationship.

These dimensions multiply key/cardinality and transaction complexity; add only when domain requires.

## 26. Partitioning

Natural command key:

~~~text
(inventory_owner, sku_id, location_id, condition/lot)
~~~

Hash distributes ordinary keys. Co-locate balance, reservations, and movements for atomic updates when possible.

Secondary access by location/bin, order, reservation, transfer, and time uses indexes/read models.

Problems:

- Hot SKU-location
- Huge warehouse scan load
- Cross-location order/transfer saga
- Repartition movement history

Use location cells and dedicated partitions for giant tenants, with global routing map and explicit ownership handoff.

## 27. Ordering and Events

Partition inventory event stream by SKU-location aggregate or movement owner to preserve local version order.

Event contains:

~~~text
event_id
aggregate key
aggregate version
movement_id/type/quantity
balance summary or deltas
source business reference
occurred/recorded time
schema version
~~~

Consumers ignore duplicate/older version and detect gaps. A full current snapshot/reconciliation endpoint repairs missing sequence.

Do not require global order across all SKUs/warehouses.

## 28. Multi-Region Design

- SKU-location has one active command owner near physical location.
- Orders route reservation to location owner; read availability replicates globally.
- Globally distributed sale stock can be centrally owned or leased to regional owners with bounded allocation.
- Warehouse operations continue from last-known local state during some WAN failures only if ownership prevents conflicting external reservation.
- Replicate movement log/balance to DR and analytics.
- Failover uses term/fencing; old owner cannot accept movement after handoff.
- Reconcile offline warehouse scans and in-flight reservations before widening availability.

Multi-leader last-write-wins quantity is unsafe; two decrements cannot be merged by choosing a later timestamp.

## 29. Security and Audit

- Authenticate service, warehouse device, associate, seller, and admin roles.
- Authorize operation type/location/SKU/quantity thresholds.
- Require reason and approval for manual/large adjustments.
- Sign/bind offline scan events to device/user/session where feasible.
- Prevent IDOR and cross-seller/location access.
- Encrypt supplier, location, cost, and serial data; avoid exposing exact public counts.
- Audit every movement, policy, reservation override, transfer, and reconciliation action.
- Rate-limit reservation abuse/stock hoarding and marketplace replay.
- Segregate duties for adjustment approval and investigation.
- Retain immutable evidence according to financial/operational policy.

## 30. Observability and Correctness Metrics

- Reservation p50/p95/p99, success/reject/conflict by SKU/location/channel
- Active reservation count/age, expiry lag, stuck/grace state
- Hot key/shard throttle/lock/CAS rate
- Movement ingest/retry/dedupe/gap/outbox lag
- Available-view propagation age by channel
- Negative-balance/invariant violations (zero target)
- Balance versus movement-fold difference
- Reserved bucket versus active reservation sum
- Physical cycle-count variance value/units
- Transfer in-transit age/discrepancy
- Oversell, undersell/safety-stock, cancellation due to stock
- Manual adjustment volume and approval

Alert by business value and SKU criticality, not only event count.

## 31. Reliability and Recovery

- Multi-zone transactional owner for balance/reservation/movement.
- Durable outbox/event retention and idempotent consumers.
- Periodic balance checkpoints plus immutable movement archive.
- Point-in-time backup and restore tested against invariants.
- Rebuild availability views from snapshots/events.
- Reconciliation jobs and manual case workflow.
- Expiry timer redundancy and stale reservation sweeps.
- Cell isolation by warehouse/tenant and flash-sale load tests.

After restore, reconcile movements/orders/warehouse/provider events that occurred beyond RPO before reopening availability broadly.

## 32. AWS Mapping Example

- Aurora/RDS for transactional balances/reservations/movements, or DynamoDB conditional transactions with aggregate-coherent keys
- MSK/Kinesis for ordered inventory events and projections
- SQS/EventBridge/Step Functions for expiry, transfer, reconciliation workflows
- DynamoDB/ElastiCache for derived availability and bounded allocation/admission state where appropriate
- S3/Glue/Athena/Redshift/EMR for movement archive, reconciliation, forecasting
- API Gateway/ALB and regional services/cells
- KMS/IAM/Secrets Manager/CloudWatch/OpenTelemetry for security and operations

Choose after testing one hot SKU and multi-record reservation transaction, not only aggregate QPS.

## 33. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Two orders request last unit | Atomic condition lets only one reservation succeed |
| Reserve request repeats | Stable reservation ID returns same result; no second decrement |
| Expiry worker is late | Logical expiry blocks commit; later conditional release repairs bucket |
| Commit event is lost | Order retries idempotent commit/outbox; reconciliation finds stale active hold |
| Warehouse scan replays offline | Movement ID dedupe prevents double receipt/ship |
| One line of multi-line order fails | Saga releases successful reservations or follows partial/backorder policy |
| Transfer shipment lost | In-transit remains and discrepancy workflow adjusts after investigation |
| Channel event lags | Buffer/safety stock/reduce listing; authoritative reservation protects central channels |
| Flash SKU overloads | Waiting room/admission and bounded leases; no unrestricted DB retries |
| Region owner fails | Fenced promotion/reconcile outstanding commands before reopening |

## 34. Common Interview Mistakes

- One ambiguous `inventory_count`
- Cache as reservation authority
- Read available then decrement separately
- Cart item automatically reserves indefinitely
- Event consumer updates quantity without idempotent movement ID
- Last-write-wins multi-region counters
- Expiry worker delay treated as valid hold
- Transfer immediately appears at destination
- Editing movement history to fix counts
- Physical count assumed equal to digital state forever
- One hot SKU solved by ordinary hash sharding
- No safety stock/channel allocation policy
- No balance/movement/physical reconciliation

## 35. Five-Minute Interview Answer

> I model stock by SKU-location and explicit buckets: sellable on-hand, reserved, allocated, picked, damaged/quarantine, in-transit, and safety stock. Available-to-promise is a defined formula, not one cached count. Every command is an idempotent named movement. In one local transaction the service deduplicates, conditionally updates balance/version, creates or transitions reservation, appends immutable movement, and writes outbox.
>
> Checkout reservation succeeds only if authoritative available quantity remains nonnegative and expires at server time. Every command enforces logical expiry; timer workers physically release and reconciliation repairs stale holds. Multi-line/multi-warehouse orders use a saga with explicit partial/backorder or all-or-none compensation. Receiving, pick/ship, transfer, and return each move quantity between real states; a transfer is in transit until destination receipt.
>
> Product pages and marketplace channels use versioned derived availability and may lag; checkout calls the authority. Hot flash SKUs use waiting-room admission and, only when required, bounded stock leases to regional/shard owners whose total never exceeds global allocation. SKU-location has one active regional owner and fenced failover. Immutable movement history rebuilds balances, while cycle counts and reconciliation compare digital balances, active reservations, fulfillment, transfers, and physical reality. I monitor negative/oversell invariants, hot conflicts, reservation age, projection lag, movement gaps, physical variance, and reconciliation value.

## 36. Design Checklist

- SKU/location/channel/lot scope, hold duration, oversell policy, scale clarified
- Movement and active-key/hot-SKU estimates shown
- Quantity buckets and available-to-promise formula explicit
- Balance, immutable movement, reservation, transfer entities separated
- Atomic conditional reserve plus movement/outbox/idempotency transaction designed
- Logical and physical expiry included
- Multi-line/location saga and allocation optimization covered
- Receive/pick/ship/transfer/return states modeled
- Read views separated from reservation authority
- Flash-sale admission and bounded lease invariant explained
- Lot/serial extension, partition/order, multi-region fencing addressed
- Physical cycle count, system reconciliation, security, observability, recovery covered

## 37. Popular Interview Questions

1. **What is available inventory?**  
   Expected answer points: explicit formula from sellable on-hand minus active reserved/allocated/safety/channel allocation; distinguish physical and sellable states.
2. **How do you prevent overselling?**  
   Expected answer points: one SKU-location authority, atomic conditional reservation transaction, idempotent ID, admission/leases for hot key; no cache check-then-write.
3. **Does adding to cart reserve stock?**  
   Expected answer points: usually no; cart intent is long-lived, reserve at checkout for bounded TTL; explain exceptions.
4. **How do reservation expiry and cleanup work?**  
   Expected answer points: server logical expiry on commands plus idempotent timer release/sweep; cleanup delay does not validate hold.
5. **Why keep an inventory movement ledger?**  
   Expected answer points: immutable audit/rebuild/reason/business reference, dedupe, correction via adjustment/reversal; balance is materialized current state.
6. **How do multi-item orders reserve atomically?**  
   Expected answer points: local transaction if co-located; otherwise saga, reserve lines, compensate or partial/backorder policy, deadline.
7. **How do warehouse transfers work?**  
   Expected answer points: source reserve/ship -> in-transit -> destination receive/quarantine/on-hand, partial/lost discrepancy; no instant destination stock.
8. **How do physical counts reconcile?**  
   Expected answer points: cycle-count snapshot/concurrent movement control, observed difference, approved adjustment, root cause; system invariants too.
9. **How do external sales channels avoid oversell?**  
   Expected answer points: central reservation or bounded channel quota/lease, safety buffer, update-lag monitoring, stop listings/reconcile; utilization trade-off.
10. **How do you scale a flash-sale SKU?**  
    Expected answer points: waiting room/rate admission, one-per-user/risk, short holds, optional preallocated leases with sum invariant/rebalance, bounded retries.
11. **How do inventory events stay ordered?**  
    Expected answer points: partition by SKU-location aggregate, version/event ID, duplicate/old ignore, gap detect/snapshot reconcile; no global order.
12. **How would lots/serials change the model?**  
    Expected answer points: lot/expiry/condition dimensions and FEFO; serial unit identity/state and bind at reserve/pick; greater cardinality.
13. **How does multi-region work?**  
    Expected answer points: SKU-location active owner, global derived reads, centrally owned or leased stock, term/fencing, no LWW quantity merge.
14. **What is the source of truth for product-page availability?**  
    Expected answer points: product page is derived bounded-stale hint; inventory balance/reservation service is command authority at checkout.
15. **What should be monitored?**  
    Expected answer points: reservation latency/conflict/hot key, active/expiry, movement dedupe/gap, view lag, negative/oversell, balance-fold/physical/transfer variance.
