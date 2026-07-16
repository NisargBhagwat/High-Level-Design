# Read Replicas

## 1. What a Read Replica Is

A **read replica** is a database copy that receives changes from a writable source and serves eligible read-only queries.

```mermaid
flowchart LR
    W["Writes and strong reads"] --> P[("Primary")]
    P -. "Replication" .-> R1[("Read replica 1")]
    P -. "Replication" .-> R2[("Read replica 2")]
    Q["Eligible reads"] --> RR["Read router"]
    RR --> R1
    RR --> R2
```

Read replicas scale reads and isolate workloads. They do not inherently increase write capacity.

## 2. The Problem Before Read Replicas

A single primary handles:

- Writes
- User reads
- Reports
- Backups
- Data exports
- Administrative queries

As read traffic grows:

- CPU and I/O saturate.
- Query latency rises.
- Reports disturb transactional traffic.
- Connection limits are exhausted.
- Failures affect every workload.

Read replicas move selected read work away from the primary.

## 3. Why "Selected" Reads Matters

If replication is asynchronous, a replica may not include the latest commit.

Suitable reads:

- Product descriptions
- Public profiles
- Historical reports
- Analytics extracts
- Recommendations
- Browse/search support data

Potentially unsuitable reads:

- Confirming an inventory reservation immediately after write
- Reading a just-created order for user confirmation
- Authorization state requiring immediate revocation
- Final account balance
- Locking reads used to make a write decision

Route by consistency requirement, not only HTTP method or SQL `SELECT` keyword.

## 4. Read Replica Flow

```mermaid
sequenceDiagram
    participant A as Application
    participant P as Primary
    participant R as Read replica

    A->>P: Create order
    P-->>A: Commit success at position 500
    P-->>R: Replicate position 500 asynchronously
    A->>R: Read order immediately
    R-->>A: Not found if replica is at 498
```

This is a normal lag consequence, not proof that the committed order vanished.

## 5. Replication Lag

Lag has stages:

- Change not yet sent
- Received but not durably written
- Written but not applied
- Applied but read transaction uses an older snapshot

Measure:

- Source commit position
- Replica receive position
- Replica flush position
- Replica replay/apply position
- Time until query-visible

One generic "seconds behind" metric may hide stage and workload behavior.

## 6. Read-After-Write Problem

User updates profile, then reads from a lagging replica and sees the old value.

Solutions:

### Read from primary after write

Route the user's related reads to the primary for a bounded period.

Pros: simple and correct.

Cons: write-heavy active users continue loading the primary.

### Commit-position token

Return a commit position/version. A read router selects a replica that has applied at least that position or waits briefly.

Pros: uses replicas as soon as caught up.

Cons: engine/router integration and waiting complexity.

### Session state

Remember that a session wrote recently and avoid stale replicas.

Pros: easy at application layer.

Cons: session-store and timing assumptions.

### UI optimistic state

Show the acknowledged submitted value while background reads converge.

Pros: good for soft data.

Cons: not suitable as proof of critical persisted state.

## 7. Monotonic Reads

Without routing, a user can see version 20 from replica A and then version 18 from replica B.

Mitigations:

- Pin a session to one replica.
- Track the highest seen version.
- Select replicas above a minimum apply position.
- Fall back to primary.

Session affinity reduces backward movement but can overload or fail when one replica becomes unavailable.

## 8. Read Routing Strategies

### Application routing

Code chooses primary or replica connection pool.

Advantages:

- Business-aware consistency choice

Disadvantages:

- Logic duplicated across services
- Easy to route an unsafe read incorrectly

### Database-aware proxy

A proxy routes queries based on transaction state, read/write classification, lag, or policy.

Advantages:

- Centralized behavior

Disadvantages:

- SQL parsing and transaction context are complex
- Proxy is another critical component
- A `SELECT` may invoke functions or locking semantics

### Driver/cluster endpoint

Database driver or managed endpoint exposes writer and reader addresses.

Advantages:

- Standardized discovery and failover

Disadvantages:

- Application still chooses required consistency.

## 9. Replica Selection

Possible algorithms:

- Round robin
- Least connections
- Least latency
- Weighted by capacity
- Zone-local preference
- Lag-aware selection
- Consistent session affinity

Selection must consider both query workload and replay lag. A replica with low client latency but severe apply lag is not suitable for recent data.

## 10. Replica Pool Separation

Different workloads should not necessarily share replicas.

```mermaid
flowchart TB
    P[("Primary")] --> U1[("User read replica")]
    P --> U2[("User read replica")]
    P --> BI[("Reporting replica")]
    P --> BK[("Backup replica")]
```

Benefits:

- Long reports do not harm user reads.
- Workload-specific tuning.
- Clear capacity ownership.

Costs:

- More replicas and storage
- More source replication fanout or cascading
- More operations

## 11. Read Replica Does Not Mean Failover Standby

A replica may serve reads but not be suitable for immediate promotion because:

- It intentionally lags.
- It uses different indexes/configuration.
- Reporting load delays apply.
- It is in another region with higher RPO.
- Promotion procedures are not tested.

Similarly, a tightly synchronized standby may be reserved for failover and not exposed to heavy reads.

Define each replica's role explicitly.

## 12. Scaling Read Throughput

Adding replicas can increase aggregate read capacity when:

- Queries can tolerate replica semantics.
- Traffic distributes evenly.
- Each replica has sufficient indexes/cache.
- Primary can transmit the replication stream.
- Write rate does not overwhelm apply.

Limits:

- Every replica stores a full/partial copy.
- Primary/network must fan out changes.
- Cache warm-up takes time.
- One hot query/key may remain concentrated.
- More replicas do not reduce primary write cost.

Read scaling is not infinitely linear.

## 13. Writes Remain on the Primary

Standard read replicas are read-only from the application's perspective.

If writes are sent to several independent leaders, the architecture becomes multi-leader or sharded and must handle conflicts/ownership.

```text
Read replicas -> duplicate same data for reads
Shards        -> divide data and writes by ownership
```

Do not describe adding replicas as horizontal write scaling.

## 14. Replica Queries Can Increase Lag

A heavy query consumes:

- CPU
- Buffer cache
- Disk I/O
- Temporary storage
- Locks/snapshots

This competes with replication apply. Long snapshots may delay cleanup or conflict with replay depending on engine.

Use:

- Query timeouts
- Resource groups
- Dedicated reporting replicas
- Appropriate indexes
- Workload scheduling
- Lag-based traffic removal

## 15. Index Differences

Some logical-replication architectures allow read replicas with specialized indexes not present on the primary.

Benefits:

- Optimize reports without primary write cost

Problems:

- Schema/index management diverges.
- Promotion may not produce an equivalent primary.
- Logical apply must remain compatible.
- Query behavior differs by endpoint.

Physical replicas usually mirror the same storage/index state.

## 16. Consistency Options

Possible read policies:

- **Strong/latest:** primary or quorum/linearizable read.
- **Bounded staleness:** replica lag must be below threshold.
- **Read-your-writes:** minimum commit position for session.
- **Eventual:** any healthy replica.
- **Historical:** intentionally delayed replica for recovery/reporting.

Expose intent in data-access APIs:

```text
readOrder(orderId, consistency = READ_YOUR_WRITES)
listPopularProducts(consistency = EVENTUAL)
```

This is safer than hiding every read behind one unqualified replica pool.

## 17. Transactions and Replicas

A read-only transaction can run entirely on a replica and see a locally consistent snapshot.

Do not split one logical database transaction across:

```text
Read from replica
Write to primary
Assume one isolation snapshot
```

The read may be stale and does not share locks or snapshot with the write.

For decisions leading to critical writes, use the primary transaction or a database-provided distributed consistency mechanism.

## 18. Failover Routing

After a replica is promoted:

- Writer endpoint changes.
- Old read replicas may need to follow the new leader.
- Connections to old leader fail or become unsafe.
- DNS/driver/proxy caches must refresh.
- Applications retry under idempotency.

Use role-aware endpoints and test connection pool recovery. A pool can keep stale connections long after control-plane promotion.

## 19. Cross-Region Read Replicas

Advantages:

- Lower local read latency
- DR copy
- Regional reporting

Problems:

- Greater lag
- Read-after-write difficulty
- Transfer cost
- Data residency
- Users moving regions can see older state
- Region failover may lack write capacity/dependencies

Use for content whose staleness tolerance matches cross-region lag, and keep critical reads routed appropriately.

## 20. Cache vs Read Replica

| Concern | Cache | Read replica |
|---|---|---|
| Data | Selected entries, often derived | Database copy |
| Latency | Usually lower | Database-query latency |
| Query flexibility | Limited by key/model | SQL/query support |
| Freshness | TTL/invalidation | Replication lag |
| Miss | Load source | Query replica directly |
| Durability | Usually not source of truth | Replicated durable data |

They solve different problems and can coexist. A cache avoids database work; a read replica adds database read capacity.

## 21. Connection Scaling

Replicas distribute client connections, but each still has limits.

Problems:

- Each application instance creates a pool to every replica.
- Autoscaling multiplies total connections.
- Rebalance opens connection storms.
- Idle connections consume memory.

Use bounded pools, reader endpoints/proxies, connection budgets, and graceful topology refresh.

## 22. Adding a Replica

Steps:

1. Create consistent base copy.
2. Retain source logs.
3. Transfer and restore data.
4. Replay changes.
5. Build/warm caches and indexes.
6. Verify apply position and health.
7. Add gradually to read routing.

New replica bootstrap consumes source/network/storage capacity and can temporarily increase lag. Plan it like a production migration.

## 23. Removing a Replica

1. Stop routing new reads.
2. Drain active queries/connections.
3. Remove replication subscription safely.
4. Release retained logs/slots.
5. Decommission data securely.

Deleting a replica before releasing source retention can leave logs growing indefinitely.

## 24. Real-World Example: E-commerce

```mermaid
flowchart LR
    C["Checkout"] --> P[("Primary")]
    B["Product browse"] --> RR["Reader endpoint"]
    RR --> R1[("Replica 1")]
    RR --> R2[("Replica 2")]
    BI["Reports"] --> R3[("Reporting replica")]
    P --> R1
    P --> R2
    P --> R3
```

- Inventory reservation and order confirmation use primary transactions.
- Product/catalog reads can use replicas if lag is acceptable.
- After order creation, the user reads from primary or a replica at/after the commit position.
- Reports use a dedicated replica.
- Product cache can sit above replicas for frequently repeated reads.

## 25. Monitoring

- Replication receive/flush/apply lag
- Read latency by replica
- Query throughput
- CPU, memory, I/O, temporary storage
- Active/idle connections
- Long-running queries
- Replica replay conflicts
- Cache warm-up after restart
- Traffic distribution
- Primary replication fanout cost
- Read-your-writes fallback rate
- Promotion readiness

Remove a replica from routing before saturation or lag violates its consistency class.

## 26. Advantages

- Higher aggregate read capacity
- Isolates reports and backups
- Geographic read locality
- Can reduce primary CPU and I/O
- Provides additional live copies
- Enables maintenance/migration patterns

## 27. Disadvantages and New Problems

- Stale reads
- Read-after-write and monotonic-read violations
- Extra storage and network cost
- Primary replication fanout
- Heavy reads can increase lag
- More connection/routing complexity
- Not all replicas are safe failover candidates
- More nodes to patch, monitor, and back up

## 28. When to Use Read Replicas

Use when:

- Reads significantly exceed writes.
- Primary read load is a measured bottleneck.
- Eligible reads tolerate defined staleness.
- Reports need workload isolation.
- Regional read latency matters.

Avoid or delay when:

- Workload is write-bound.
- Every read must see the latest write.
- Query/index optimization is still poor.
- Operational complexity exceeds current need.
- A cache better solves repeated identical reads.

## 29. Design Guidelines

- Classify reads by consistency requirement.
- Keep critical read-modify-write logic on the primary transaction.
- Implement read-your-writes explicitly.
- Select replicas by health, load, and lag.
- Separate reporting from user-facing replica pools.
- Bound query duration and connections.
- Monitor apply stages, not one lag number.
- Test promotion and connection refresh.
- Remember that replicas do not scale primary writes.
- Keep backups independent.
- Add/remove replicas gradually and release log retention correctly.

## 30. Common Misconceptions

### "Every SELECT can go to a read replica"

Some reads require current state, locking, or participation in a primary transaction.

### "Replica lag is always only a few milliseconds"

Large writes, saturation, network failure, and long queries can increase it dramatically.

### "Read replicas improve write throughput"

Writes still occur on the primary, which also pays replication cost.

### "A read replica is automatically a failover standby"

Its lag, workload, configuration, and promotion procedures may make it unsuitable.

### "A successful write means every replica has it"

Not with asynchronous replication. Acknowledgement policy defines which copies have the change.

### "A cache and replica are interchangeable"

A cache avoids selected work with explicit invalidation/TTL; a replica supports database queries over a copied dataset with replication lag.

## 31. Interview-Ready Summary

Read replicas asynchronously or synchronously copy a writable source and serve selected read-only traffic. They scale read throughput and isolate reports but do not scale writes. The central trade-off is freshness: asynchronous replicas can violate read-after-write and monotonic reads. Strong designs classify reads, route critical ones to the primary, use commit positions or session policy for read-your-writes, select replicas by load and lag, isolate reporting, bound connections, and test failover separately from read scaling.

## 32. Popular Interview Questions

### 1. What is a read replica?

Expected answer: A replicated database copy used for eligible read-only queries, receiving changes from a writable source.

### 2. What problem do read replicas solve?

Expected answer: Primary read saturation, connection pressure, report isolation, and regional read latency.

### 3. Do read replicas scale writes?

Expected answer: No. Writes remain on the primary in a standard leader-follower model and also generate replication work.

### 4. What is replication lag?

Expected answer: The source-replica difference in sent, received, durable, applied, or visible log progress.

### 5. How do you solve read-after-write inconsistency?

Expected answer: Read the primary, pin a session briefly, or pass a commit position/version and wait/select a caught-up replica.

### 6. What is a monotonic-read violation?

Expected answer: A client first observes a newer version then a later request reaches an older replica and appears to go backward.

### 7. How do you route reads?

Expected answer: Application policy, database-aware proxy, or driver endpoints, using consistency class, health, lag, locality, and load.

### 8. Can a heavy replica query affect replication?

Expected answer: Yes. It competes for CPU/I/O/cache and may hold snapshots or cause apply conflicts, increasing lag.

### 9. Read replica vs cache?

Expected answer: Replica is a queryable database copy with replication lag; cache stores selected entries/views with TTL/invalidation and typically lower latency.

### 10. Can you run a transaction across a replica read and primary write?

Expected answer: Not as one ordinary isolation context. The replica read may be stale and does not share locks/snapshot with the primary.

### 11. How many read replicas should be added?

Expected answer: From measured read capacity, failure headroom, replication fanout, storage/cost, lag, and workload isolation; scaling is not infinitely linear.

### 12. Should reporting use the same replicas as user traffic?

Expected answer: Often no. Dedicated reporting replicas prevent long analytical queries from harming user reads and replication apply.

### 13. What happens to application pools during failover?

Expected answer: Old connections fail or point to stale roles; clients/proxies must refresh topology and retry idempotently against the new writer.

### 14. What metrics determine replica eligibility?

Expected answer: Apply position/lag, CPU/I/O, query latency, errors, connection count, long queries, and required consistency threshold.

### 15. When should you not use read replicas?

Expected answer: Write-bound workloads, universally strong-read requirements, unoptimized queries, or when caching/simple vertical scale solves the actual bottleneck.
