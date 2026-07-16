# Read/Write Separation Pattern

## 1. What Read/Write Separation Is

Read/write separation routes state-changing operations to an authoritative write path and eligible read operations to one or more separately scaled read paths.

Common database form:

~~~mermaid
flowchart LR
    W["Writes + consistency-critical reads"] --> L[("Leader / writer")]
    L -. "replication" .-> R1[("Read replica 1")]
    L -. "replication" .-> R2[("Read replica 2")]
    Q["Eligible reads"] --> RR["Read router"]
    RR --> R1
    RR --> R2
~~~

The schema/model may remain identical. That distinguishes simple read/write separation from full CQRS.

## 2. The Problem Before Separation

One database handles:

- Writes
- User reads
- Reports
- Exports
- Backups/admin queries

Read-heavy workloads can consume CPU, I/O, memory, locks, and connections needed for writes.

Read replicas or read-specific endpoints move eligible work away from the writer.

### Benefits

- Read traffic and reporting can use independent capacity.
- Failure or saturation of an eligible read replica can be isolated from the writer.
- Read capacity can scale without changing the authoritative write path.

### Costs and New Problems

- Replica lag creates stale, non-monotonic, or missing reads.
- Routing rules, health checks, connection pools, and failover behavior become more complex.
- It does not increase write capacity and may add replication work to the writer.

## 3. Core Benefits

- Higher read throughput
- Workload isolation
- Geographic read locality
- Dedicated reporting/analytics copy
- Writer resources preserved for transactions
- Independent read connection pools

It usually does not increase write throughput and introduces stale-read/routing/failover complexity.

## 4. Implementation Levels

### Separate code paths/pools, one database

Read-only and write transaction APIs use the same database.

Benefit: clearer intent/security/pooling without replication lag.

### Leader plus read replicas

Same data model, async/sync replicated copies.

Benefit: read scale/isolation; stale reads possible.

### Query store/materialized view

Read path has different structure/technology.

This approaches CQRS and adds projection maintenance.

Use terminology matching the actual level.

## 5. Classifying Reads

Safe-ish replica reads:

- Product browse
- Public profiles
- Historical order list
- Reports
- Recommendation inputs

Consistency-sensitive:

- Read just-created order
- Current inventory before reservation
- Account balance for transfer
- Revoked permission/session
- Locking read/update transaction

Route by business consistency, not only HTTP `GET` or SQL `SELECT`.

## 6. Replica Lag

Write commits at leader position 500; replica is at 498.

Immediate query may return:

- Old row
- Not found
- Old relationship

Lag can come from:

- Network
- Replica disk/CPU
- Apply conflict/long query
- Large transaction
- Schema operation
- Source overload

Measure log positions and visibility, not only a generic health check.

## 7. Read-After-Write Strategies

### Writer pin

Route user's reads to writer for a bounded period.

### Position token

Write response returns commit version/position. Router chooses/waits for replica that has applied it.

### Session minimum version

Track highest required position.

### Command response

Return authoritative resulting state and update UI optimistically.

### Synchronous replication/apply

Pay write latency/availability for stronger follower freshness.

Avoid fixed sleep.

## 8. Monotonic Reads

User should not see version 20 then version 18.

Solutions:

- Session affinity to one replica
- Track minimum observed version
- Route to sufficiently current replica
- Fallback writer

Affinity improves monotonicity but not read-after-write unless replica had the write.

## 9. Read Routing

### Application-aware

Code selects writer or reader pool from business semantics.

**Pros:** knows consistency need.  
**Cons:** duplicated logic and mistakes.

### Proxy/driver

Routes based on transaction/query/lag policy.

**Pros:** centralized.  
**Cons:** SQL classification and transaction context are hard; proxy is critical.

### Separate endpoint/API

Explicit strong versus eventual query interface.

Make the default safe. One incorrectly routed critical read can violate business rules.

## 10. Transactions

Once a transaction writes, subsequent reads in that transaction must use writer:

~~~text
BEGIN on writer
UPDATE ...
SELECT ...  // same writer transaction
COMMIT
~~~

Splitting transaction across writer and replica loses atomic snapshot/own-write visibility.

Read-only transactions may use replicas if staleness is acceptable.

## 11. Connection Pools

Separate:

~~~text
writer pool: small, protected
reader pool: larger, load balanced
reporting pool: tightly bounded
~~~

Total connections across replicas/app instances must fit each database.

After failover, pools need DNS/endpoint refresh, connection invalidation, and role verification. A stale connection to old writer can cause errors or split-brain risk if fencing fails.

## 12. Load Balancing Reads

Policies:

- Round robin
- Least connections/load
- Weighted by capacity
- Exclude lagging replica
- Region/locality-aware
- Session affinity

Health must include:

- Reachable
- Actually read-only/expected role
- Apply lag below route threshold
- Query capacity

A healthy process can be hours behind.

## 13. Reporting Isolation

Heavy reports can:

- Consume I/O/cache
- Delay replication apply
- Hold long snapshots
- Increase storage/log retention

Use:

- Dedicated reporting replica
- Resource/concurrency limits
- Warehouse/data lake
- Materialized aggregates
- Query timeout

One report should not make the replica too stale for user reads.

## 14. Geographic Reads

Local follower reduces read latency:

~~~text
India users -> India replica reads
writes -> primary region
~~~

Trade-offs:

- Write latency to leader
- Cross-region lag/RPO
- Data residency
- Failover consistency
- Read-after-write fallback distance

Do not route sensitive strong reads locally merely for latency.

## 15. Failover

When leader changes:

- Writer endpoint updates.
- Old writer is fenced.
- Reader topology/roles change.
- Application pools reconnect.
- In-flight writes have unknown outcome.
- New leader may lack latest async writes.

Applications need idempotent writes and retry classification. Read routers must not keep treating promoted leader/old topology incorrectly.

## 16. Read Replica Scaling Limits

More replicas add:

- Source replication fanout/bandwidth
- Storage/cost
- Connections
- Monitoring/failover complexity
- Schema rollout/rebuild time

Read scaling is not infinite. Cache, indexes, materialized views, sharding, and query optimization may be better.

## 17. Read/Write Separation vs CQRS

| Read/write separation | CQRS |
|---|---|
| Often same data model/schema | Distinct command/query models |
| Read replica may be exact copy | Read model often denormalized |
| Goal mainly capacity/isolation | Goal includes domain/model separation |
| Replication handles sync | Events/projections often synchronize |
| Simpler | More flexible and complex |

CQRS includes semantic separation; replica routing alone is not necessarily CQRS.

## 18. Read/Write Separation vs Caching

Read replica:

- Durable full/partial database copy
- Replication lag
- Flexible queries

Cache:

- Selected disposable values
- TTL/eviction/invalidation
- Lower latency

They can combine. Cache miss may go to read replica if freshness is acceptable.

## 19. Read/Write Separation vs Materialized View

Replica preserves source schema/state.

Materialized view precomputes transformed/aggregated/joined shape. Use it when the query itself is expensive even on a replica.

## 20. Consistency Contract

For each query document:

- Strong/current or eventual
- Maximum staleness
- Read-after-write
- Monotonicity
- Behavior when no replica satisfies
- Failover behavior
- Whether result can authorize/drive a write

Examples:

~~~text
Product description: <= 30 s stale
Order confirmation: read-your-write required
Permission revoke: writer/current security path
Analytics: <= 15 min stale
~~~

## 21. Observability

- Writer/read QPS and latency
- Connection pool use
- Replica send/receive/apply positions
- Time/byte lag
- Reads routed by class
- Writer fallback rate
- Stale-read incidents
- Replica query saturation
- Failover/reconnect
- Source replication overhead
- Business outcomes affected by freshness

## 22. Testing

- Immediate read after write
- Replica lag spike
- One replica down/overloaded
- Router excludes stale replica
- Monotonic session across replicas
- Transaction write then read
- Writer failover/old connection
- Async lost-write scenario
- Long report and apply lag
- Schema migration
- Cross-region routing
- Cache/replica fallback

## 23. E-Commerce Example

Routing:

- Browse product descriptions -> read replicas/cache.
- Historical order list -> replica with bounded lag.
- Create/cancel order -> writer.
- Confirm newly created order -> writer or replica at commit position.
- Reserve inventory -> Inventory writer authoritative.
- Finance report -> dedicated reporting replica/warehouse.

The same endpoint may choose consistency based on workflow state, not only entity.

## 24. AWS Example

Possible:

- Aurora/RDS writer and reader endpoints/read replicas
- Application separates writer/reader connection pools
- RDS Proxy or engine-aware routing where semantics fit
- ElastiCache for selected hot reads
- OpenSearch/DynamoDB projection for alternate query models

AWS database products have different replication, failover, reader endpoint, and consistency semantics. Verify the exact engine/service.

## 25. Common Mistakes

- All `SELECT` sent to replicas
- Read-after-write fixed with sleep
- Replica health ignores lag
- Write and read split inside one transaction
- Read projection used for critical invariant
- One pool accidentally writes to reader
- Failover leaves stale connections
- More replicas assumed linear/free
- Heavy report delays user replica
- Async failover assumed zero data loss
- CQRS claimed for simple replica routing
- No consistency contract per query

## 26. Read/Write Separation Checklist

- Read pressure/isolation/locality justifies separation.
- Writer remains authoritative and fenced.
- Reads are classified by business consistency.
- Replica lag stages and route thresholds are monitored.
- Read-after-write and monotonic strategies are explicit.
- Transactions remain on one correct connection/snapshot.
- Writer/reader/reporting pools are isolated and capacity planned.
- Router checks role, lag, load, region, and failover.
- Async failover RPO and idempotent write retry are understood.
- Heavy reports do not block apply/user reads.
- Replica count/source fanout/cost limits are known.
- CQRS/materialized view/cache alternatives are distinguished.

## 27. Popular Interview Questions

1. **What is read/write separation?**  
   Expected answer points: route mutations/critical reads to writer and eligible reads to separate pools/replicas/models for scale/isolation.
2. **Does it scale writes?**  
   Expected answer points: not standard leader-read-replica design; writer remains bottleneck and replication adds work.
3. **Which reads should not go to replica?**  
   Expected answer points: immediate own write, current balance/inventory/auth, locking/decision reads and writer transaction.
4. **How do you solve read-after-write?**  
   Expected answer points: writer pin, commit-position-aware wait/selection, session minimum version, command response; avoid sleep.
5. **What are monotonic reads?**  
   Expected answer points: session never moves backward; track minimum version, affinity/current replica or writer fallback.
6. **How should reads be routed?**  
   Expected answer points: application business-aware, proxy/driver, explicit endpoints; include role/lag/load/locality and safe default.
7. **What happens during leader failover?**  
   Expected answer points: fence old, promote/update endpoint, reconnect pools, unknown writes/idempotent retry, possible async RPO.
8. **Why isolate reporting?**  
   Expected answer points: long scans/snapshots use I/O/cache and delay apply; dedicated replica/warehouse with limits.
9. **Read/write separation versus CQRS?**  
   Expected answer points: same model replica routing/capacity versus distinct command/query models/domain semantics and projections.
10. **Read replica versus materialized view?**  
    Expected answer points: copy of source schema/state versus transformed precomputed query structure possibly multi-source.
11. **How many read replicas should be added?**  
    Expected answer points: measured read need/failure headroom/lag/source fanout/cost; not infinite linear scaling.
12. **What should a consistency contract specify?**  
    Expected answer points: freshness, read-after-write, monotonicity, fallback, failover and whether result can drive critical action.
