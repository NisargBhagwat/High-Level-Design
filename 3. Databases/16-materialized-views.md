# Materialized Views

## 1. What a Materialized View Is

A **materialized view** stores the result of a query so reads can use precomputed data instead of recomputing from base records every time.

Base query:

```sql
SELECT store_id, DATE(created_at), SUM(total_amount)
FROM orders
WHERE status = 'PAID'
GROUP BY store_id, DATE(created_at);
```

Materialized result:

| store_id | day | paid_total |
|---:|---|---:|
| 7 | 2026-07-14 | 250000.00 |

## 2. The Problem Before Materialization

Repeated complex queries can require:

- Scanning millions of rows
- Joining several tables
- Grouping and sorting
- Cross-shard fanout
- Calling multiple services
- Repeating the same computation

This consumes CPU/I/O and produces high latency. A materialized view moves computation from read time to refresh/update time.

## 3. Normal View vs Materialized View

### Normal view

Stores a query definition and computes from base tables when queried.

```sql
CREATE VIEW paid_orders AS
SELECT * FROM orders WHERE status = 'PAID';
```

Advantages:

- Always reflects base data under transaction/query semantics
- No duplicate stored result

Costs:

- Computation happens on every read

### Materialized view

Stores query output physically.

Advantages:

- Fast reads
- Lower repeated computation

Costs:

- Storage
- Refresh/update work
- Possible staleness

## 4. Materialized View Mental Model

```mermaid
flowchart LR
    B1[("Orders") ] --> C["Refresh or incremental computation"]
    B2[("Customers") ] --> C
    C --> M[("Materialized view")]
    Q["Read queries"] --> M
```

The base data remains authoritative unless ownership is deliberately transferred.

## 5. Types of Materialized Views

### Database-managed materialized view

Database stores and refreshes a query result.

### Indexed view

Some databases maintain a restricted view synchronously using an index.

### Application-maintained read model

Application/events update a separate table or store.

### Streaming materialized view

Stream processor continuously updates aggregates from events.

### Cache-like computed view

Result is lazily built and expires, though this is closer to caching than durable materialization.

The architecture matters more than product terminology.

## 6. Full Refresh

Recompute the entire result:

```text
Read all required base data
Rebuild complete view
Replace old result
```

Advantages:

- Simple correctness model
- Removes accumulated drift
- Good for small or infrequently updated datasets

Disadvantages:

- Expensive for large data
- High source load
- Long refresh time
- Temporary storage needed
- View may be unavailable or stale during refresh without careful swap

## 7. Incremental Refresh

Apply only changes since a known position:

```text
New paid order -> add amount to store/day total
Refund -> subtract amount
Order moved from pending to paid -> add once
```

Advantages:

- Lower ongoing work
- Fresher views
- Scales to large datasets

Disadvantages:

- Complex update semantics
- Deletes and corrections must reverse effects
- Duplicate/out-of-order changes
- Aggregate drift
- Schema evolution

Periodic full validation or rebuild remains valuable.

## 8. Synchronous Maintenance

Update the materialized result in the same transaction as base data.

Advantages:

- Strongly current view
- Simple read consistency

Disadvantages:

- Every source write does more work.
- Contended aggregate rows become hotspots.
- Complex/global views cannot be updated cheaply.
- View failure blocks source transaction.

Good for small local summaries where freshness is essential and update cost is bounded.

## 9. Asynchronous Maintenance

Base transaction commits, then events/CDC update the view.

```mermaid
sequenceDiagram
    participant S as Source database
    participant E as Outbox/CDC stream
    participant V as View updater
    participant M as Materialized view

    S->>S: Commit base change
    S-->>E: Emit committed change
    E-->>V: Deliver at least once
    V->>M: Idempotent versioned update
```

Advantages:

- Source write decoupled
- Independent scaling
- Cross-service/store views possible

Disadvantages:

- Staleness
- Replay and repair
- Consumer lag and failure

## 10. Refresh-on-Demand

Refresh is triggered manually or when a request detects staleness.

Good for:

- Infrequent reports
- Expensive views used occasionally
- Administrative workflows

Problems:

- First reader waits.
- Concurrent refreshes can stampede.
- Freshness is unpredictable.

Use a distributed lock/request coalescing and serve prior result if acceptable.

## 11. Scheduled Refresh

Refresh every minute, hour, or day.

Advantages:

- Predictable operations
- Simple freshness contract

Disadvantages:

- Data can be almost one full interval stale.
- Scheduled jobs may overlap.
- Many views refreshing simultaneously create load spikes.

Add jitter and prevent overlapping refresh. Schedule based on business cutoff, not merely convenient clock intervals.

## 12. Concurrent Refresh

A safe strategy builds a new version while readers use the old one:

```text
view_v41 serves reads
build view_v42
validate view_v42
atomically switch alias/pointer to v42
retire v41 later
```

Benefits:

- No empty/partial view
- Easy rollback

Costs:

- Temporary duplicate storage
- Need change capture during build
- Atomic pointer/alias switch

## 13. View Keys and Indexes

A materialized view still needs a data model and indexes.

Example view:

```text
daily_sales(store_id, day, paid_total, order_count)
```

Index based on reads:

```sql
CREATE UNIQUE INDEX ON daily_sales(store_id, day);
```

Poorly indexed views can remain slow despite precomputation.

## 14. Aggregate Updates

For additive events:

```text
sum += amount
count += 1
```

But real systems include:

- Refund
- Cancellation
- Correction
- Duplicate event
- Late event
- Currency conversion change

Use event IDs, versions, and explicit positive/negative adjustments. Avoid recomputing an irreversible aggregate from ambiguous state changes.

## 15. Idempotency

At-least-once delivery can repeat updates.

Unsafe:

```text
Receive OrderPaid twice -> add amount twice
```

Solutions:

- Deduplicate event ID
- Upsert a source contribution, then aggregate
- Conditional version application
- Transactionally record processed event with view update
- Use recomputable commutative state where applicable

Deduplication retention must cover replay behavior.

## 16. Out-of-Order Events

Example:

```text
OrderPaid version 5
OrderRefunded version 6
Delayed OrderPaid version 5 arrives again
```

Store source version and ignore older changes. For event history, define ordering per aggregate/partition.

Global ordering is usually unnecessary; correct scoped ordering is more scalable.

## 17. Late-Arriving Data

An event for yesterday arrives today.

Options:

- Update yesterday's bucket.
- Keep a watermark and accept bounded lateness.
- Recompute affected window.
- Record correction in current period according to accounting policy.

The correct choice is business-specific. Event time and processing time must be distinct.

## 18. Source of Truth

Materialized views are usually derived.

Rules:

- Critical corrections occur in the source.
- View can be deleted and rebuilt.
- Consumers know the freshness.
- View should not accept independent writes unless ownership changes.

If both source and view are editable, conflicts and authority become ambiguous.

## 19. Staleness Contract

Define:

- Expected lag: e.g. p99 under 30 seconds
- Maximum allowed age
- Read behavior when too stale
- Manual refresh option
- Display timestamp

Possible behavior:

- Serve stale with "updated at"
- Fall back to source query
- Reject with temporary unavailable
- Serve partial results explicitly

Do not call a view "real-time" without a measurable lag objective.

## 20. Materialized Views and CQRS

Command Query Responsibility Segregation separates write and read models.

```mermaid
flowchart LR
    C["Commands"] --> W[("Write model")]
    W --> E["Events/CDC"]
    E --> R1[("Customer read model")]
    E --> R2[("Operations dashboard")]
    E --> R3[("Search view")]
    Q["Queries"] --> R1
```

Benefits:

- Read models tailored to consumers
- Independent scaling

Costs:

- Eventual consistency
- More models and operations
- Replay, schema evolution, and repair

CQRS is useful when read/write needs differ materially, not as a default pattern.

## 21. Cross-Shard Materialized View

Sharded source data makes global queries expensive. A view can aggregate centrally or partition by query key.

Example:

```text
Orders sharded by customer
Operations needs pending orders by fulfillment center
```

Maintain:

```text
pending_orders_by_center
```

The view avoids querying every customer shard, at the cost of asynchronous consistency and repair.

## 22. Join Materialization

Prejoin data from several sources:

```text
product + seller + rating summary -> product_card_view
```

Challenges:

- Each source has independent version.
- Update order creates mixed snapshots.
- One source outage delays freshness.
- Deletion and authorization propagate.

Store component versions or an assembled-at timestamp and define acceptable consistency.

## 23. Authorization and Security

A materialized view may copy data into a broader access path.

Risks:

- Sensitive fields included accidentally
- Row-level authorization lost during prejoin
- Tenant key omitted
- Deleted private data remains
- Search/filter reveals existence

Design view-specific access control, tenant partitioning, field allowlists, encryption, and deletion audit.

## 24. Refresh Failure

Failure modes:

- Job crashes halfway
- Consumer stops
- Source log expires
- Schema mismatch
- Disk fills
- One malformed record blocks partition
- Full refresh overloads source

Controls:

- Checkpoints
- Idempotent batches
- Versioned builds
- Dead-letter isolation
- Backpressure
- Replay retention
- Source throttling
- Alert on age, not only job status

## 25. Reconciliation

Periodically verify:

- Row/document count
- Aggregate totals
- Per-record version
- Checksums by key range
- Missing/deleted items
- Tenant boundaries

Reconciliation should repair safely or generate actionable exceptions. Aggregate-level checks alone can hide offsetting errors.

## 26. Rebuild Strategy

1. Create new version/schema.
2. Record change-stream position.
3. Bulk load source snapshot.
4. Apply changes from recorded position.
5. Validate.
6. Shadow query and compare.
7. Atomically switch reads.
8. Keep old view for rollback window.

A view without a tested rebuild path becomes an accidental second source of truth.

## 27. Materialized View vs Cache

| Concern | Materialized view | Cache |
|---|---|---|
| Creation | Maintained from source changes/query | Often populated on demand |
| Query model | Rich, indexed, aggregate | Usually key lookup or limited structures |
| Durability | Often persisted/rebuildable | Usually disposable |
| Freshness | Refresh/event lag | TTL/invalidation |
| Miss | View may be incomplete/stale | Fetch source synchronously |

They can coexist: cache the most popular view queries.

## 28. Materialized View vs Read Replica

Read replica stores the same database data and query model, with replication lag.

Materialized view stores transformed or aggregated output.

```text
Read replica: copy source structure for more read capacity
Materialized view: change structure/computation for a specific query
```

## 29. Real-World Example: Seller Dashboard

Requirement:

- Daily orders, revenue, refund, and average order value
- Dashboard p95 below 200 ms
- Data may lag by one minute

View:

```text
seller_daily_metrics(
  seller_id,
  day,
  paid_amount,
  refunded_amount,
  order_count,
  source_position,
  updated_at
)
```

Order/payment events update the view idempotently. Nightly reconciliation recomputes recent days. UI displays last-updated time. Financial settlement still uses authoritative ledger records.

## 30. Monitoring

- Refresh duration and success
- Source-to-view lag
- Oldest event age
- Rows/events processed
- Deduplication/conflict count
- View query latency
- Source load from refresh
- Reconciliation mismatch
- Last successful complete refresh
- View size and index growth
- Delete propagation
- Rebuild progress

## 31. Advantages

- Very fast complex reads
- Reduced source CPU/I/O
- Avoid repeated joins/aggregations
- Cross-shard/global query optimization
- Read-model-specific indexes
- Independent read scaling
- Graceful source isolation

## 32. Disadvantages and New Problems

- Extra storage
- Refresh/update cost
- Stale results
- Duplicate/out-of-order handling
- Rebuild and reconciliation
- Schema/version complexity
- Hot aggregate rows
- Security and deletion propagation
- Risk of accidental second authority

## 33. When to Use Materialized Views

Use when:

- Query is expensive and frequent.
- Results can be precomputed incrementally or periodically.
- Staleness is acceptable or synchronous maintenance is bounded.
- Global/sharded query fanout is too expensive.
- Reporting/dashboard latency matters.

Avoid when:

- Base query is already cheap.
- Every result must be transactionally current and maintenance is too expensive.
- Read frequency is low.
- No reliable refresh/rebuild path exists.

## 34. Design Guidelines

- Define source of truth.
- Choose full, incremental, synchronous, or scheduled refresh explicitly.
- State freshness SLO and stale behavior.
- Use idempotent updates and source versions.
- Handle deletes, corrections, and late events.
- Index the view for its real query patterns.
- Build versioned concurrent refresh where availability matters.
- Retain change history for rebuild.
- Reconcile aggregates and per-record versions.
- Protect tenant and sensitive-data boundaries.
- Keep final critical decisions on authoritative data.

## 35. Common Misconceptions

### "A materialized view is always current"

Only if maintained synchronously under defined transaction semantics. Many refresh asynchronously.

### "A normal view stores data"

Usually it stores a query definition and executes against base tables.

### "Incremental refresh is always simple"

Deletes, corrections, duplicates, late data, joins, and schema changes make it complex.

### "Materialized views replace source tables"

They are usually derived and should be rebuildable.

### "Refresh every minute means data is at most one minute old"

Refresh duration, failure, queueing, and overlapping jobs can make it older. Monitor actual source-to-view lag.

### "One aggregate total is enough to verify correctness"

Offsetting errors can match the total. Reconcile per key/range and versions.

## 36. Interview-Ready Summary

A materialized view stores a query result to move expensive joins, aggregation, and cross-shard work from read time to maintenance time. Full refresh is simple but expensive; incremental refresh is efficient but requires idempotency, ordering, deletes, corrections, and repair. Views can update synchronously for strong freshness or asynchronously for decoupled scale. Every production view needs a source of truth, freshness contract, indexing, versioned rebuild, reconciliation, security, and stale behavior.

## 37. Popular Interview Questions

### 1. What is a materialized view?

Expected answer: A physically stored result of a query maintained or refreshed to accelerate reads.

### 2. View vs materialized view?

Expected answer: A normal view generally stores query definition and computes on read; a materialized view stores result data and can become stale.

### 3. Full vs incremental refresh?

Expected answer: Full recomputes everything and is simple/expensive; incremental applies changes and is efficient/complex.

### 4. Synchronous vs asynchronous maintenance?

Expected answer: Synchronous gives current view but adds source write cost; asynchronous decouples writes but introduces lag, replay, and repair.

### 5. How do you handle duplicate events updating an aggregate?

Expected answer: Deduplicate event IDs or transactionally store source contribution/version so replay produces the same final state.

### 6. How do you handle out-of-order events?

Expected answer: Use per-aggregate versions/sequence and ignore stale updates or recompute affected state.

### 7. Materialized view vs cache?

Expected answer: A view is a maintained query-shaped dataset; a cache is usually populated on demand and disposable, though both are derived.

### 8. Materialized view vs read replica?

Expected answer: Replica copies source structure for capacity; materialized view transforms/precomputes a specific query result.

### 9. How do you refresh without downtime?

Expected answer: Build a new version concurrently, capture ongoing changes, validate, atomically switch an alias/pointer, retain old version for rollback.

### 10. How do you rebuild a view?

Expected answer: Snapshot/backfill source from a known position, replay later changes, validate counts/versions, shadow compare, then switch.

### 11. How do you define freshness?

Expected answer: Source-to-view lag percentile/maximum, updated timestamp, and explicit fallback or stale-serving behavior.

### 12. How do materialized views help sharded systems?

Expected answer: They precompute global or alternate-key queries, avoiding online scatter-gather across every shard.

### 13. What is a hot aggregate problem?

Expected answer: Many updates contend on one summary row/key; use partitioned partial aggregates, batching, or stream-local combination.

### 14. How do you secure a materialized view?

Expected answer: Field allowlist, tenant keys, view-specific authorization, encryption, deletion propagation, and audit; do not copy source permissions blindly.

### 15. What metrics matter?

Expected answer: Actual lag, refresh duration/failure, oldest event, dedupe/errors, reconciliation drift, query latency, source load, size, and deletion time.
