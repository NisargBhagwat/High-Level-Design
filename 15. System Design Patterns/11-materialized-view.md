# Materialized View Pattern

## 1. What a Materialized View Is

A materialized view stores a precomputed representation derived from authoritative data so frequent reads avoid repeating expensive joins, aggregation, cross-service calls, or cross-shard fanout.

~~~text
authoritative data + update/refresh process
                  -> query-optimized stored view
                  -> fast reads
~~~

It shifts computation from read time to write/refresh time.

## 2. The Problem Before Materialization

A dashboard may repeatedly:

- Join orders, customers, payments, and shipments.
- Scan millions of rows.
- Aggregate totals.
- Call several services.
- Query every shard.
- Sort/rank large results.

This creates high latency and repeated CPU/I/O/network work.

A materialized view pays storage and maintenance cost to make reads predictable.

### Benefits

- Expensive joins and aggregation move out of the request path.
- Read latency and database work become more predictable.
- Cross-service or cross-shard data can be presented in one query-oriented representation.

### Costs and New Problems

- Derived data consumes storage and can be stale or wrong.
- Refresh, ordering, idempotency, rebuild, and reconciliation become production responsibilities.
- Each additional view increases write and operational amplification.

## 3. Core Architecture

~~~mermaid
flowchart LR
    S1[("Orders source")] --> U["Projection / refresh"]
    S2[("Payments source")] --> U
    S3[("Shipping source")] --> U
    U --> V[("Order support view")]
    Q["Support queries"] --> V
    U --> R["Lag / reconciliation metrics"]
~~~

Source data remains authoritative unless the domain explicitly transfers ownership.

## 4. Normal View vs Materialized View

### Normal/database view

Stores query definition; computes from base tables at read time.

**Benefits:** no copied result, reflects base state under query transaction.  
**Costs:** expensive query repeats.

### Materialized view

Physically stores query output.

**Benefits:** fast simple reads and indexing.  
**Costs:** storage, refresh, staleness, drift/rebuild.

## 5. Forms of Materialized View

- Database-managed materialized view
- Indexed/synchronously maintained view
- Application-maintained projection table
- CQRS read model in another database
- Search index
- Streaming aggregate
- Precomputed file/table in analytics system

The pattern is about persisted derived state, not a specific SQL feature.

## 6. Full Refresh

Recompute everything:

~~~text
read source snapshot -> build complete new view -> validate -> switch
~~~

Advantages:

- Simple correctness
- Removes accumulated drift
- Easy for small/periodic reports

Costs:

- Expensive source scan
- Long stale interval
- Extra temporary storage
- Catch-up changes during build

Build into a new generation and switch rather than exposing half-refreshed results.

## 7. Incremental Maintenance

Apply changes:

~~~text
OrderPaid -> add amount to store/day total
RefundIssued -> subtract amount
OrderDeleted -> remove row / privacy action
~~~

Advantages:

- Fresher
- Lower ongoing work for large data

Costs:

- Duplicate/out-of-order/missing changes
- Corrections and deletes
- Aggregate hotspots
- Schema evolution
- Drift

Periodic full comparison/rebuild remains useful.

## 8. Synchronous Maintenance

Update source and view in one local transaction.

~~~text
order update + local summary update -> one commit
~~~

**Pros:** strongly current, simple read-after-write.  
**Cons:** increases write latency/contention and couples view availability to source transaction.

Good when view is local, small, cheap, and freshness is critical.

## 9. Asynchronous Maintenance

Source commits; outbox/CDC/events update view later.

**Pros:** isolates source write, cross-service/store support, scalable.  
**Cons:** eventual consistency, lag, duplicates, replay and operations.

Define freshness:

~~~text
95% within 5 seconds
99.9% within 60 seconds
maximum alert at 2 minutes
~~~

## 10. Reliable Change Capture

Options:

- Transactional outbox with business events
- CDC from database log
- Event-sourced stream
- Periodic incremental query by version/time
- Synchronous transaction

Timestamp polling can miss equal timestamps/late commits. Prefer monotonic change position/version plus overlap/idempotency.

## 11. Idempotency

For entity projection:

~~~sql
INSERT INTO order_view(order_id, status, source_version)
VALUES (:order_id, :status, :version)
ON CONFLICT (order_id) DO UPDATE
SET status = EXCLUDED.status,
    source_version = EXCLUDED.source_version
WHERE order_view.source_version < EXCLUDED.source_version;
~~~

The first event inserts the row. A later event updates it only when its source version is newer; duplicate and older events make no change.

For additive aggregate, simple `total += amount` is not idempotent. Store event ID/inbox with update or derive from immutable detail rows.

## 12. Ordering and Gaps

If view has version 8 and receives version 10:

- Apply if event carries complete latest state and version 10 supersedes 9.
- Wait/repair gap if transition 9 matters.
- Fetch authoritative current state.
- Quarantine and alert.

Policy depends on event semantics.

Do not apply version 7 after version 8 and move backward.

## 13. Join Across Services

A support view may duplicate:

- Order status
- Customer display name
- Payment status
- Shipment tracking

Each service publishes owned facts. Projection joins by stable IDs.

The view must not become shared write authority. Support action routes a command to owning service.

## 14. Freshness and UI

Expose when useful:

- "Updated 20 seconds ago"
- Pending state after command
- Refresh/retry
- Authoritative fallback for critical data

Do not show a stale projection as proof that payment or inventory action did not happen.

## 15. Rebuild Pattern

Safe rebuild:

1. Create view generation v2.
2. Read consistent snapshot or replay from start/checkpoint.
3. Apply changes arriving after snapshot.
4. Validate row counts/checksums/business invariants.
5. Compare sample queries.
6. Atomically route reads to v2.
7. Retain v1 for rollback window.
8. Remove v1.

Throttle so rebuild does not harm source or live consumers.

## 16. Snapshot Plus Change Stream

Challenge: changes happen during backfill.

Common:

1. Record source/change-log position P.
2. Take snapshot corresponding to/around P.
3. Build base view.
4. Replay changes after P.
5. Catch live.

Exact coordination depends on source. Avoid gap or double application through position and idempotency.

## 17. Reconciliation

Compare view with source:

- Row/entity counts
- Version watermarks
- Aggregate totals
- Checksums by partition/time
- Sample/full business invariants
- Missing/orphan records

Repair:

- Reprocess entity/events
- Fetch authoritative snapshot
- Rebuild partition/view

Silent drift is expected over long periods unless detected.

## 18. Index and Partition Design

Materialization helps only if stored view matches queries:

- Partition by tenant/time/key
- Index filters/order/pagination
- Precompute sort/rank
- Bound document/row size
- Avoid one hot aggregate row
- Archive old data

Measure write amplification and storage.

## 19. Materialized View vs Cache

### Materialized view

- Durable derived query model
- Explicit update/rebuild/checkpoint
- Often serves as primary query source

### Cache

- Disposable acceleration
- Miss falls back to source
- TTL/eviction common

A view can also be cached, but recovery/freshness responsibilities differ.

## 20. Materialized View vs Read Replica

Read replica copies same database/schema/logical state.

Materialized view can:

- Denormalize
- Aggregate
- Join several sources
- Use different technology/index

Replica provides read scale/failover with lag; it does not remove complex query shape by itself.

## 21. Materialized View and CQRS

CQRS query side often contains one or more materialized views.

But a materialized view can be used in a traditional system for one dashboard without adopting CQRS across the application.

Choose pattern scope narrowly.

## 22. Deletes and Privacy

Derived copies must process:

- Entity deletion
- Personal-data erasure
- Tenant removal
- Retention expiration
- Correction/redaction

Replays must not resurrect deleted data. Maintain tombstones/deletion stream or filter against current privacy state.

Restrict read model fields and access separately from sources.

## 23. Failure Modes

| Failure | Result | Control |
|---|---|---|
| Consumer down | Stale view | Lag/age alert, resume |
| Duplicate | Double aggregate | Inbox/version/idempotency |
| Out-of-order | State regression | Version/gap policy |
| Missing event | Drift | Outbox/CDC, reconciliation/rebuild |
| Schema incompatibility | Projection stalls/corrupts | Compatibility, quarantine |
| Rebuild overload | Source/live incident | Throttle/snapshot/isolated generation |
| Partial refresh visible | Inconsistent query | Build/swap generation |
| Delete omitted | Privacy violation | Owned deletion/tombstone/reconcile |

## 24. Observability

- Source/change position
- Projection checkpoint
- Time/record lag
- Update rate/error/retry
- Duplicate/gap/quarantine
- View query latency/error
- Rebuild progress/ETA/resource
- Reconciliation mismatches
- Source-to-view end-to-end freshness
- Storage/index growth
- Privacy deletion completion

## 25. Testing

- Full and incremental refresh
- Duplicate/out-of-order/gap/delete/correction
- Consumer crash around checkpoint/update
- Old/new event/schema
- Snapshot/change handoff
- Rebuild with live writes
- Atomic switch/rollback
- Source/view outage
- Hot aggregate/load
- Reconciliation/repair
- Privacy deletion and replay
- Query correctness/pagination

## 26. E-Commerce Example

Product listing view:

~~~json
{
  "productId": "p-42",
  "title": "Keyboard",
  "displayPrice": 4999,
  "currency": "INR",
  "availability": "IN_STOCK",
  "rating": 4.6,
  "sourceVersions": {
    "catalog": 18,
    "pricing": 44,
    "inventory": 901,
    "reviews": 72
  }
}
~~~

It avoids calling four services for every listing item. Checkout still asks Pricing/Inventory authorities for final decisions.

## 27. AWS Example

Possible:

- Source in Aurora/RDS/DynamoDB
- Outbox, DMS/CDC, DynamoDB Streams, Kinesis/MSK
- Lambda/ECS/EKS/Flink consumers
- View in DynamoDB, OpenSearch, Aurora, ElastiCache, S3/Athena/Redshift

Store choice follows query, update, consistency, and rebuild requirements.

## 28. When to Use

- Same expensive query repeats frequently.
- Cross-service/shard fanout hurts latency.
- Read scale/shape differs from write model.
- Bounded staleness is acceptable.
- View can be reliably maintained/rebuilt.

## 29. When Not to Use

- Source query is already simple/fast.
- Immediate strong consistency is mandatory and synchronous maintenance is too costly.
- Update volume makes view more expensive than reads saved.
- No reliable change/reconciliation path.
- Query is rare/ad hoc.

## 30. Common Mistakes

- View treated as write authority
- No freshness contract
- Additive projection not idempotent
- Missing order/version/gap handling
- Timestamp poll misses changes
- Rebuild writes into live view
- No snapshot/live handoff
- Search/index schema changed in place
- View called cache with no recovery plan
- Critical command uses stale view
- Privacy deletion omitted
- No reconciliation

## 31. Materialized View Checklist

- Repeated measured query cost justifies stored derived data.
- Every field has authoritative source and stable key.
- Full/incremental and sync/async update strategy is explicit.
- Reliable change capture and checkpoint exist.
- Duplicate, order, gap, correction, and delete semantics are defined.
- Freshness/read-after-write and critical fallback are documented.
- View schema/index/partition matches bounded queries.
- Rebuild uses isolated generation, catch-up, validation, and atomic switch.
- Reconciliation detects/repairs drift.
- Source/view load and backpressure are capacity planned.
- Privacy/retention/replay do not resurrect deleted data.
- Simpler index, query optimization, replica, or cache was considered.

## 32. Popular Interview Questions

1. **What is a materialized view?**  
   Expected answer points: physically stored precomputed derived query representation maintained from authoritative sources.
2. **Normal view versus materialized view?**  
   Expected answer points: query computed at read versus result stored with refresh/staleness/storage cost.
3. **How is a materialized view updated?**  
   Expected answer points: synchronous transaction, full refresh, incremental outbox/events/CDC/stream; each consistency/cost trade-off.
4. **How do you handle duplicate events?**  
   Expected answer points: event inbox, source version conditional replace, unique detail; additive updates require atomic dedup.
5. **How do you rebuild without downtime?**  
   Expected answer points: build new generation from snapshot/replay, catch live changes, validate/reconcile, atomic switch, retain old.
6. **How do you avoid snapshot-to-live gaps?**  
   Expected answer points: capture source/change position, snapshot, replay after position with idempotency, then live.
7. **Materialized view versus cache?**  
   Expected answer points: durable managed read model/rebuild versus disposable acceleration/miss fallback/TTL.
8. **Materialized view versus read replica?**  
   Expected answer points: transformed/denormalized/aggregate/multi-source versus copy of same database state/schema.
9. **Can a materialized view enforce a write invariant?**  
   Expected answer points: not if async/stale; authoritative owning transaction validates critical current state.
10. **How is freshness communicated?**  
    Expected answer points: lag SLO, source version/timestamp, pending UI/min-version wait/fallback for critical read.
11. **How do you detect drift?**  
    Expected answer points: positions, counts/checksums/aggregates/invariants, sample/full reconciliation and entity/partition rebuild.
12. **When should you avoid materialization?**  
    Expected answer points: cheap/rare query, strict freshness impossible, update/rebuild cost exceeds benefit, no reliable changes.
