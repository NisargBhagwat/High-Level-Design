# Denormalization

## 1. What Denormalization Is

**Denormalization** intentionally stores duplicated, combined, or precomputed data to make important reads faster or simpler.

Normalized model:

```text
orders -> customer_id -> customers
```

Denormalized order view:

```text
order_id, customer_id, customer_display_name, total, status
```

Denormalization trades extra storage and write-maintenance complexity for lower read latency, fewer joins, fewer network calls, or predictable query cost.

## 2. The Problem Before Denormalization

Normalized data minimizes duplicated facts and update anomalies. At scale, some read paths may require:

- Many joins
- Calls to several services
- Expensive aggregations
- Cross-shard data movement
- Repeated computation
- High tail latency

Example product page:

```text
Product + seller + ratings + inventory display + promotion + category
```

Fetching each source separately may be too slow or costly. A denormalized read model stores the answer shape or frequently needed parts in advance.

## 3. Normalize First, Denormalize Deliberately

Normalization provides a clear authoritative model. Denormalization should be introduced for a measured access pattern.

Good process:

1. Identify slow/high-volume read.
2. Measure join/network/computation cost.
3. Define freshness requirement.
4. Choose authoritative source for every copied field.
5. Define update, replay, and repair.
6. Measure write/storage amplification.

Copying fields without ownership or synchronization is accidental duplication, not a reliable optimization.

## 4. Common Forms of Denormalization

### Duplicate attributes

Copy customer display name into an order read view.

### Pre-joined record

Store product, seller, and category display fields together.

### Precomputed aggregate

Store post like count instead of counting all likes per request.

### Query-specific table

Maintain `orders_by_customer` and `pending_orders_by_center`.

### Embedded document

Store order items inside an order aggregate.

### Summary/rollup

Store hourly sales totals from individual transactions.

### Duplicated relationship direction

Maintain followers-by-user and following-by-user.

Each type has different update and consistency behavior.

## 5. Historical Snapshot Is Not Stale Duplication

An order should preserve purchased facts:

```text
product_id
product_name_at_purchase
unit_price_at_purchase
tax_at_purchase
```

If the current product changes, the order snapshot should not.

This is intentional historical truth, not a cache of current catalog data.

Classify copied fields as:

- Historical snapshot
- Current mirrored value
- Derived aggregate
- Optional display cache

Update rules follow that classification.

## 6. Synchronous Denormalization

Update source and derived copy in one transaction when they share a transactional database.

```sql
BEGIN;

UPDATE posts SET body = ? WHERE id = ?;
UPDATE feed_items SET post_body = ? WHERE post_id = ?;

COMMIT;
```

Advantages:

- Strong consistency between copies
- Simple read semantics

Disadvantages:

- More write work and locks
- Large fanout makes transactions slow
- Cross-service/store transaction is difficult
- One derived failure blocks authoritative write

Good for a small bounded number of local copies, not millions of feed rows.

## 7. Asynchronous Denormalization

Commit source data, then publish/change-capture an event that updates derived views.

```mermaid
flowchart LR
    S[("Authoritative database")] --> O["Outbox/CDC"]
    O --> B["Event stream"]
    B --> D1[("Denormalized read model")]
    B --> D2[("Search index")]
    B --> D3[("Analytics rollup")]
```

Advantages:

- Source write remains fast and available
- Many derived views scale independently
- Natural across services

Disadvantages:

- Temporary staleness
- Duplicate/out-of-order events
- Replay, dead-letter, and repair needed
- Consumers can fall behind

## 8. Dual-Write Problem

Unsafe flow:

```text
Write source database succeeds
Write denormalized database fails
```

or the reverse.

Do not rely on two independent calls succeeding together.

Use:

- Transactional outbox
- Change Data Capture (CDC)
- Database-supported transaction across local tables
- Durable event log
- Idempotent derived writes
- Reconciliation

## 9. Transactional Outbox

Store source change and event record in one local transaction.

```sql
BEGIN;
UPDATE products SET name = ?, version = version + 1 WHERE id = ?;
INSERT INTO outbox (event_id, type, aggregate_id, version, payload)
VALUES (?, 'ProductUpdated', ?, ?, ?);
COMMIT;
```

A publisher sends the event. It may publish more than once, so consumers upsert idempotently by ID/version.

## 10. Change Data Capture

CDC reads committed database logs and emits changes.

Advantages:

- Captures writes from several applications
- Avoids application dual-write
- Ordered by log/partition position

Disadvantages:

- Low-level row changes may lack business meaning.
- Schema changes affect consumers.
- Deletes and transaction boundaries need handling.
- Log retention/connector lag can become critical.

Outbox plus CDC combines business events with reliable log extraction.

## 11. Versioned Derived Updates

Events can arrive out of order:

```text
Product version 8 arrives
Then delayed version 7 arrives
```

Derived store should reject stale versions:

```text
apply update only when incoming_version > stored_version
```

Requirements:

- Authoritative monotonic version per aggregate
- Idempotent upsert
- Defined delete/tombstone version
- Full rebuild compatibility

Wall-clock timestamps are vulnerable to clock skew and equal-time collisions.

## 12. Write Amplification

One authoritative update may produce:

- Base table update
- Secondary index updates
- Cache invalidation
- Search document update
- Customer read model update
- Analytics event
- Audit event

This is write amplification.

Costs:

- More storage and network
- More failure points
- Higher event volume
- Longer catch-up after outage

Denormalize only high-value read paths and batch/coalesce replaceable updates.

## 13. Read Amplification vs Write Amplification

Normalized model:

- Low duplication on write
- More joins/calls on read

Denormalized model:

- More copies on write
- Fewer operations on read

Choose based on read/write ratio, latency target, consistency, and operational burden.

## 14. Fanout on Write

For a social feed, when a user posts, copy the item into follower feeds.

Advantages:

- Feed read is fast.

Disadvantages:

- Celebrity with millions of followers creates huge write fanout.
- Deleted/edited post must propagate.
- Offline users consume storage.

Mitigations:

- Fanout on write for ordinary users.
- Fanout on read for celebrities.
- Hybrid merge at read time.
- Queue, batching, and backpressure.

## 15. Fanout on Read

Store posts once and build feed by reading followed users at request time.

Advantages:

- Cheap writes
- No duplicate feed entries

Disadvantages:

- Expensive high-fanout read
- Hard global ordering
- Tail latency

Hybrid strategies use denormalization selectively based on follower count and activity.

## 16. Precomputed Counters

Instead of:

```sql
SELECT COUNT(*) FROM likes WHERE post_id = ?;
```

store:

```text
post.like_count
```

Problems:

- Concurrent increments
- Duplicate events
- Deletes/unlikes
- Counter drift
- Hot row/key

Solutions:

- Atomic increment
- Idempotency per like identity
- Sharded counters
- Periodic reconciliation from source records
- Approximate counters when acceptable

## 17. Sharded Counters

One hot counter is divided:

```text
post:42:count:0
post:42:count:1
...
post:42:count:31
```

Writers choose a bucket; readers sum buckets or use a periodically aggregated total.

Benefits:

- Distributes writes

Costs:

- More expensive reads
- Eventual total
- Bucket repair and resizing

Use for truly hot counters, not ordinary counts.

## 18. Query-Specific Tables

Wide-column/NoSQL designs may store:

```text
orders_by_id
orders_by_customer
orders_by_status_center
```

Each table directly serves one access pattern.

Benefits:

- Predictable partition-local reads

Costs:

- Every order change updates several tables.
- Partial failure creates divergence.
- New query requires a backfilled table.

Maintain via logged idempotent updates and reconciliation.

## 19. Denormalization Across Microservices

Order service may copy customer display name for rendering.

Benefits:

- Order reads do not synchronously call customer service.
- Customer service outage does not block order history.

Questions:

- Should old orders reflect a changed name?
- How quickly must update propagate?
- What happens if event is missed?
- Does deletion/privacy request propagate?

The copy's semantics must be a domain decision, not only a performance shortcut.

## 20. Cache vs Denormalized Store

| Concern | Cache | Denormalized read model |
|---|---|---|
| Purpose | Avoid repeated work temporarily | Persist query-shaped derived data |
| Loss | Usually repopulated on demand | Rebuilt/replayed, may be operationally durable |
| Freshness | TTL/invalidation | Event/refresh lag |
| Query | Often key lookup | Can support indexed/query-specific reads |
| Authority | Usually not authoritative | Usually derived, still not authority |

A denormalized read model can be cached further.

## 21. Materialized View vs Denormalization

A materialized view is a maintained result of a defined query. Denormalization is the broader modeling practice of storing duplicate or precomputed data.

```text
Every materialized view is denormalized derived data.
Not every denormalized field is a formal materialized view.
```

## 22. Consistency Choices

### Strong synchronous

Source and copy update atomically.

### Eventual asynchronous

Source commits first; copy follows.

### Bounded staleness

Serve copy only if lag/version is within threshold; otherwise fall back or fail.

### Snapshot semantics

Copy intentionally represents state at a reporting cutoff.

State expected behavior in the API or product.

## 23. Reconciliation

Compare source and derived data periodically:

- Missing records
- Extra records
- Version mismatch
- Count mismatch
- Deletion not propagated

Repair flow:

1. Scan bounded key range.
2. Compare versions/checksums.
3. Rebuild incorrect derived item idempotently.
4. Record audit and metrics.
5. Continue from checkpoint.

Reconciliation is essential because rare event loss and bugs accumulate over time.

## 24. Backfill and Rebuild

When adding a new view:

1. Define schema/version.
2. Start capturing new changes at a known position.
3. Bulk copy historical source data.
4. Replay captured changes.
5. Validate counts/versions.
6. Shadow-read/compare.
7. Shift traffic gradually.

Bulk backfill must be throttled to protect source production traffic.

## 25. Delete and Privacy Propagation

Every copy expands deletion scope:

- Read models
- Search indexes
- Caches
- Analytics
- Backups under retention policy

Use versioned tombstones, consumer acknowledgements, deletion audit, and reconciliation.

An untracked duplicate is a privacy and compliance liability.

## 26. Schema Evolution

Derived consumers may run different versions.

Use:

- Additive event fields
- Schema version
- Tolerant readers
- Dual-read/write during migration when needed
- Rebuild from source
- Contract tests

Do not remove source fields until all read models no longer depend on them.

## 27. Failure Behavior

### Derived store unavailable

Source write should usually continue if view is asynchronous. Queue/log retains work.

### Consumer lag

View becomes stale. Alert on oldest-event age and scale/recover consumer.

### Poison event

Isolate to dead letter, continue partitions where safe, fix and replay.

### Out-of-order event

Reject stale version.

### Rebuild in progress

Use versioned index/view and switch alias after validation.

## 28. Real-World Example: Product Read Model

Authoritative sources:

- Product service: name, description, attributes
- Pricing service: current price
- Review service: rating summary
- Inventory service: display availability band

Read model:

```json
{
  "productId": "100",
  "name": "Keyboard",
  "price": {"currency":"INR","amountMinor":250000},
  "rating": 4.6,
  "availability": "IN_STOCK",
  "versions": {
    "product": 18,
    "price": 44,
    "rating": 9001,
    "inventoryDisplay": 721
  }
}
```

Checkout still verifies authoritative price and reserves inventory transactionally. The read model optimizes browsing, not final correctness.

## 29. Monitoring

- Event/CDC lag
- Oldest unprocessed event
- Derived-source version difference
- Consumer retries and dead letters
- Reconciliation mismatch rate
- Backfill progress
- Write amplification
- Derived query latency
- Stale-response rate
- Delete propagation time
- Source load from rebuild

## 30. Advantages

- Lower read latency
- Fewer joins and service calls
- Predictable query shape
- Supports sharded/distributed reads
- Reduces source workload
- Enables graceful source-service degradation
- Supports precomputed aggregates

## 31. Disadvantages and New Problems

- Duplicate storage
- Write amplification
- Staleness
- Event ordering and duplication
- More schemas and migrations
- Repair/backfill tooling
- Privacy deletion across copies
- Ambiguous source of truth if ownership is unclear
- Complex debugging of mismatches

## 32. When to Denormalize

Use when:

- A read is frequent and latency-sensitive.
- Joins/fanout are measured bottlenecks.
- Query crosses shards or services.
- Bounded staleness is acceptable or synchronous maintenance is affordable.
- Team can operate rebuild and reconciliation.

Avoid when:

- Data is small and joins are efficient.
- Copied facts change frequently and must be instantly consistent.
- No authoritative source is clear.
- The read is rare.
- Operational repair is not planned.

## 33. Design Guidelines

- Name the authoritative source for every copied field.
- Distinguish historical snapshot from current mirror.
- Choose synchronous vs asynchronous from consistency needs.
- Avoid uncoordinated dual writes.
- Include aggregate version and idempotent upsert.
- Design delete propagation.
- Monitor lag in business time.
- Build replay, backfill, and reconciliation before relying on the view.
- Throttle rebuilds and fanout.
- Use the authoritative store for final critical decisions.
- Remove derived copies that no longer justify their cost.

## 34. Common Misconceptions

### "Denormalization is always bad database design"

Intentional, measured, owned denormalization is a standard read optimization. Uncontrolled duplication is the problem.

### "A denormalized copy becomes the source of truth"

Not unless ownership is deliberately transferred. Most read models remain derived.

### "Events make dual writes atomic"

Only if event creation is durably coordinated with source commit, such as through outbox/CDC.

### "Eventually consistent means no repair is needed"

Consumers can miss, fail, or contain bugs. Reconciliation and rebuild are required.

### "Historical snapshots should update with source"

Purchase-time or audit facts intentionally remain unchanged.

### "Storage is cheap, so duplication is free"

Write, replication, backup, schema, privacy, and operational costs remain.

## 35. Interview-Ready Summary

Denormalization stores duplicated, joined, or precomputed data to reduce read joins, fanout, and aggregation cost. It trades read efficiency for storage, write amplification, staleness, and repair. Small local copies can update synchronously; cross-service views usually use outbox/CDC and idempotent versioned consumers. Every copy needs an authoritative source, freshness contract, delete propagation, replay, backfill, and reconciliation. Critical writes still validate against authoritative transactional data.

## 36. Popular Interview Questions

### 1. What is denormalization?

Expected answer: Intentionally storing duplicated or precomputed data to optimize reads, trading write/storage/consistency complexity.

### 2. Normalization vs denormalization?

Expected answer: Normalization minimizes duplicate facts and update anomalies; denormalization reduces read joins/calls by maintaining copies.

### 3. When should you denormalize?

Expected answer: For measured frequent latency-sensitive reads whose joins/fanout are expensive and whose consistency can be maintained or bounded.

### 4. What is the dual-write problem?

Expected answer: Two independent writes can partially succeed and diverge. Use local transactions, outbox, CDC, idempotency, and repair.

### 5. How do you keep denormalized data consistent?

Expected answer: Synchronous transaction for local bounded copies or asynchronous versioned events/CDC, plus idempotency, lag monitoring, reconciliation, and rebuild.

### 6. What is write amplification?

Expected answer: One source mutation causes several index, view, event, cache, and replica updates.

### 7. Is an order's product price denormalization?

Expected answer: It is an intentional historical snapshot required for order truth, not a stale current-price cache.

### 8. Fanout on write vs fanout on read?

Expected answer: Fanout on write precomputes recipient views for fast reads; fanout on read keeps writes cheap but composes many sources. Hybrid handles celebrity skew.

### 9. How do you handle out-of-order events?

Expected answer: Include authoritative aggregate versions and conditionally apply only newer updates.

### 10. How do you rebuild a denormalized view?

Expected answer: Capture changes from a known position, bulk backfill source, replay changes, validate versions/counts, shadow-read, then switch traffic.

### 11. Cache vs denormalized read model?

Expected answer: Cache is usually disposable/on-demand; a read model is a maintained query-shaped derived dataset, though still rebuildable.

### 12. How do privacy deletions work with denormalization?

Expected answer: Track all copies, emit versioned deletion/tombstone, audit consumers, reconcile, and apply backup-retention policy.

### 13. How do you prevent counter drift?

Expected answer: Atomic/idempotent updates, unique source events, periodic recomputation/reconciliation, and sharded counters only when needed.

### 14. What metrics matter?

Expected answer: Event lag, version mismatch, dead letters, reconciliation drift, write amplification, rebuild progress, stale reads, and deletion propagation.

### 15. What is the biggest design requirement for denormalized data?

Expected answer: Explicit source of truth and a tested path to replay, repair, or rebuild every derived copy.
