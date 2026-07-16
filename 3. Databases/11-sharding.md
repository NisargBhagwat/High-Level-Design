# Database Sharding

## 1. What Sharding Is

**Sharding** horizontally divides one logical dataset across multiple independently owning database partitions or nodes called shards.

```mermaid
flowchart TB
    A["Application"] --> R["Shard router"]
    R --> S1[("Shard 1: customers A-H")]
    R --> S2[("Shard 2: customers I-P")]
    R --> S3[("Shard 3: customers Q-Z")]
```

Each shard stores only a subset of data and can have its own replicas. Sharding can scale storage, writes, reads, and connections beyond one database node, but it moves significant complexity into routing, data modeling, operations, and cross-shard behavior.

## 2. The Problem Before Sharding

A single database can be improved through:

1. Query and schema optimization
2. Correct indexing
3. Connection pooling
4. Vertical scaling
5. Caching
6. Read replicas
7. Table partitioning and archive

Eventually one primary may still reach limits:

- Write throughput
- Storage capacity
- IOPS
- CPU and memory
- Connection count
- Maintenance window
- Backup/restore time
- One-node failure blast radius

Read replicas do not distribute writes. Sharding assigns different data and write ownership to different primaries.

## 3. Sharding vs Replication

```text
Replication: same data on several nodes
Sharding:    different subsets on different nodes
```

A production sharded system usually combines both:

```mermaid
flowchart LR
    R["Router"] --> P1[("Shard 1 primary")]
    P1 --> R1[("Shard 1 replica")]
    R --> P2[("Shard 2 primary")]
    P2 --> R2[("Shard 2 replica")]
```

Sharding provides capacity. Replication provides per-shard availability and optional read scaling.

## 4. Sharding vs Table Partitioning

Table partitioning often divides a table within one logical database engine. Sharding distributes ownership across independently scalable database nodes or clusters.

Consequences of sharding:

- Cross-shard transactions require distributed coordination.
- Joins may move data over network.
- Global constraints are difficult.
- Routing becomes part of the architecture.
- Each shard has independent failure and maintenance.

Terminology varies by product; describe node ownership explicitly.

## 5. Main Components

### Shard key

Attribute(s) deciding placement.

### Shard map

Mapping from key ranges/buckets to shards.

### Router

Determines destination for requests.

### Shard

Owns and stores a data subset.

### Rebalancer

Moves data when capacity or topology changes.

### Global/control metadata

Stores routing versions, placement, and health.

All must remain compatible during migration and failure.

## 6. Shard Key Requirements

A good shard key balances:

- High cardinality
- Even stored data
- Even read/write traffic
- Query locality
- Transaction locality
- Stable value
- Bounded tenant/key growth

There is no perfect key. Distribution and locality often conflict.

Example:

- `customer_id` keeps a customer's orders together.
- Queries by customer are local.
- Global queries by status scatter.
- One huge customer can hotspot.

## 7. Range-Based Sharding

Assign key ranges:

```text
Shard 1: customer_id 1-1,000,000
Shard 2: customer_id 1,000,001-2,000,000
```

Advantages:

- Range queries can target adjacent shards.
- Easy to understand.
- Ordered data placement.

Disadvantages:

- Monotonic keys send new writes to the final shard.
- Unequal ranges create skew.
- Split points require management.

Adaptive range splitting can help, but traffic hotspots can exist even in a small range.

## 8. Hash-Based Sharding

Map a hash of the key to a bucket/shard:

```text
shard = hash(customer_id) mod shard_count
```

Advantages:

- Good distribution for high-cardinality keys
- Avoids monotonic range hotspot

Disadvantages:

- Range queries scatter.
- Related keys separate unless the same routing key is used.
- Changing shard count with simple modulo moves most keys.

Consistent hashing or virtual buckets reduce remapping cost.

## 9. Directory-Based Sharding

A lookup service stores explicit placement:

```text
tenant_42 -> shard_7
tenant_91 -> shard_2
```

Advantages:

- Flexible placement
- Move one tenant independently
- Isolate large tenants
- Supports heterogeneous shard capacity

Disadvantages:

- Directory is critical infrastructure.
- Lookup/cache consistency is required.
- Migration updates must be atomic/versioned.
- Directory can become a hotspot.

Clients or routers cache the shard map rather than query it for every request.

## 10. Geographic Sharding

Place data by user/tenant region:

```text
EU users -> EU shards
India users -> India shards
US users -> US shards
```

Advantages:

- Lower latency
- Data-residency alignment
- Regional failure isolation

Disadvantages:

- Cross-region users and transfers
- Uneven regional growth
- Global queries
- Regional disaster recovery
- Policy changes and migration

Geographic placement can be combined with hash sharding within each region.

## 11. Tenant-Based Sharding

SaaS systems often route by tenant.

Advantages:

- Tenant data co-located
- Easy tenant export/deletion
- Transaction locality
- Large tenants can move to dedicated shards

Problems:

- Tenant sizes and traffic vary.
- One large tenant overloads a shard.
- Many small tenants need bin-packing.

A directory-based tenant-to-shard map supports rebalancing and dedicated placement.

## 12. Virtual Shards/Buckets

Instead of mapping keys directly to physical shards, map them to many logical buckets:

```text
hash(key) -> virtual bucket 0..4095
virtual bucket -> physical shard
```

Benefits:

- Move selected buckets when adding a shard.
- Balance heterogeneous nodes.
- Avoid changing application hash logic.

Costs:

- More routing metadata
- Bucket movement and consistency
- Too few buckets limit flexibility; too many increase metadata/operations

## 13. Shard Routing Patterns

### Application-side routing

Application library computes/looks up shard.

Pros:

- Direct connection
- Low extra hop

Cons:

- Logic in every service/language
- Map updates and connection pools multiply

### Proxy/router

Application sends a shard-aware request to a routing tier.

Pros:

- Central routing and migration logic
- Simpler applications

Cons:

- Additional hop and critical tier
- Must scale and preserve transaction semantics

### Database-native distributed router

Database system exposes one logical endpoint and manages partitions.

Pros:

- Integrated query planning and transactions

Cons:

- Product-specific behavior and operational complexity remain

## 14. Query Routing

### Single-shard query

Includes shard key:

```sql
SELECT *
FROM orders
WHERE customer_id = ? AND order_id = ?;
```

### Scatter-gather query

Does not include shard key:

```sql
SELECT *
FROM orders
WHERE status = 'PENDING';
```

The router queries every shard and combines results.

Costs:

- Network fanout
- Tail latency determined by slowest shard
- Work multiplied by shard count
- Global sorting/limiting complexity
- Partial failure semantics

Avoid frequent online scatter-gather by building a query-specific view/index.

## 15. Global Ordering and Pagination

To list newest orders across shards:

1. Ask each shard for its newest results.
2. Merge sorted streams.
3. Return global top `N`.
4. Carry a cursor containing per-shard progress or a global ordering token.

Problems:

- More shards increase fanout.
- Concurrent inserts move boundaries.
- Clock-based ordering can be wrong.
- Cursor becomes large/complex.

Use a separate globally ordered event/index service when this is a core high-volume query.

## 16. Cross-Shard Joins

If related rows are on different shards, a join may require:

- Fetch one side then fan out keys
- Broadcast a small table
- Repartition data across workers
- Application-side composition
- Precomputed denormalized view

These are slower and failure-prone compared with local joins.

Co-locate data that participates in frequent transactions/joins using the same shard key.

## 17. Cross-Shard Transactions

One transaction touching several shards needs distributed commit and often distributed isolation.

Costs:

- More round trips
- Locks/resources across shards
- Coordinator recovery
- Lower availability during failure
- Higher contention and abort rate

Alternatives:

- Redesign ownership so invariant is local.
- Use saga/workflow with local transactions.
- Use escrow/preallocated rights.
- Use asynchronous derived views.

Do not claim all cross-shard transactions are impossible; they are possible in some systems, but expensive.

## 18. Referential Integrity

Foreign keys across shards are difficult because validation requires remote coordination.

Strategies:

- Co-locate parent and children.
- Enforce references in application/workflow.
- Maintain asynchronous orphan detection.
- Store immutable reference snapshots.
- Use globally owned identity directory.

Deleting a parent must account for children on other shards; broad cascade can be dangerous.

## 19. Global Uniqueness

Examples:

- Username
- Email
- External payment ID

Options:

### Central uniqueness table/service

Strong but may bottleneck; partition by normalized value.

### Deterministic shard by unique value

All claims for an email route to one owner.

### Tenant-scoped uniqueness

Include tenant in key, reducing global coordination.

### Probabilistic/application check

Not sufficient for hard uniqueness without conflict handling.

## 20. Global ID Generation

Requirements may include:

- Unique across shards
- No central bottleneck
- Rough time ordering
- Unpredictability
- Compact storage

Options:

- UUID
- Time-sortable distributed IDs
- Range allocation per shard
- Central ID service
- Composite `(shard_id, local_id)`

Trade-offs involve index locality, coordination, information leakage, and clock behavior.

## 21. Secondary Indexes Across Shards

Local secondary index answers queries within one shard. A global secondary index needs its own distributed mapping.

Example:

```text
Orders sharded by customer_id
Need lookup by payment_reference
```

Create a global lookup:

```text
payment_reference -> customer_id/shard + order_id
```

Update strategies:

- Synchronous transaction: stronger but coordinated.
- Asynchronous event: scalable but temporarily stale.

Define source of truth and repair.

## 22. Hot Shards

Causes:

- Celebrity or huge tenant
- Time-based monotonic writes
- Poor hash cardinality
- One popular product
- Unequal shard hardware
- Scatter queries hitting all shards

Mitigations:

- Split hot tenant/key
- Cache reads
- Isolate tenant
- Add write buckets
- Rebalance virtual shards
- Rate limit
- Change data model/query path

Adding ordinary shards does not cool a single unsplittable hot key.

## 23. Resharding

Adding a shard requires moving data ownership.

Safe online migration:

1. Create target shard and capacity.
2. Mark source range/buckets as migrating.
3. Copy historical data.
4. Capture or dual-apply new writes.
5. Validate counts/checksums/versions.
6. Switch routing version.
7. Drain old readers/writers.
8. Remove old copy after safety window.

Every step must be restartable and idempotent.

## 24. Dual Writes During Migration

Naive dual write:

```text
Write old shard succeeds
Write new shard fails
```

Now copies diverge.

Safer approaches:

- Change log/CDC from authoritative source
- Transactional outbox
- Versioned idempotent writes
- Read fallback and repair
- Migration coordinator with checkpoints

Do not depend on two unrelated network writes both succeeding.

## 25. Routing Version and Stale Routers

During movement, some application instances may have an old shard map.

Mechanisms:

- Versioned maps
- Redirect response from old owner
- Forwarding from old to new shard temporarily
- Short map TTL/watch updates
- Compare-and-set ownership epoch
- Fencing stale writes

Never silently accept writes on both old and new owners without defined conflict behavior.

## 26. Shard Failure

If one shard fails, only its data subset may be unavailable, but shared routers or metadata can expand the outage.

Each shard needs:

- Replicas
- Failover
- Backup
- Capacity headroom
- Monitoring

Application behavior can degrade by shard:

- Return partial analytics with explicit completeness.
- Fail requests for affected tenants.
- Avoid showing incomplete financial totals as complete.

## 27. Rebalancing Load vs Data

Moving equal bytes may not balance work.

Track per shard:

- Read QPS
- Write QPS
- CPU
- I/O
- Storage
- Connections
- Tail latency
- Large tenant/key contribution

Move hot virtual buckets or isolate tenants based on workload, not only disk percentage.

## 28. Shard Count

Too few:

- Limited growth room
- Large reshard operations

Too many:

- More connections and metadata
- Scatter-gather cost
- Operational overhead
- Underutilized nodes
- More failure events

Virtual buckets provide placement flexibility without requiring one physical database per future unit.

## 29. Operational Complexity

Sharding multiplies:

- Schema migrations
- Backups and restore
- Monitoring
- Failover
- Index creation
- Capacity planning
- Security credentials
- Data validation
- Incident response

Automation must execute changes gradually, track per-shard state, pause on errors, and resume safely.

## 30. Schema Migrations

Run migrations with:

- Backward-compatible application versions
- Bounded concurrency across shards
- Per-shard progress tracking
- Canary shard first
- Lag/load monitoring
- Retry/resume
- Rollback or forward-fix plan

Running a blocking migration simultaneously on every shard can create a global outage.

## 31. Backup and Restore

Challenges:

- Consistent point across shards
- Routing metadata backup
- Different shard restore speeds
- Cross-shard event/order recovery
- Restoring one tenant/range

Use coordinated snapshots or logs when global consistency is required. Test both full-system and single-shard recovery.

## 32. Alternatives Before Sharding

- Query/index optimization
- Vertical scale
- Caching
- Read replicas
- Archive cold data
- Table partitioning
- Queue/batch write smoothing
- Separate search/analytics workloads
- Denormalized materialized views
- Split one monolith database by bounded domains

Sharding is often the last database scaling step because it changes every operational surface.

## 33. Real-World Example: Multi-Tenant SaaS

Design:

```text
tenant_directory(tenant_id -> shard_id, placement_version)
```

Each tenant's operational rows use `tenant_id` and live on one shard.

- Small tenants are packed across shared shards.
- Large tenants receive dedicated shards.
- Router caches versioned mappings.
- Each shard has primary/replica and backup.
- Cross-tenant analytics flows asynchronously to a warehouse.
- Tenant migration uses snapshot + CDC + versioned cutover.

This preserves tenant-local transactions while removing global analytics from the OLTP path.

## 34. Monitoring

- Storage, CPU, I/O, connections per shard
- QPS and latency per shard
- Hot tenants/keys
- Scatter-gather count and fanout
- Cross-shard transaction rate
- Routing errors and stale-map redirects
- Migration progress and divergence
- Replica lag per shard
- Backup/restore status
- Schema version per shard
- Capacity headroom after one shard node failure

Global averages hide one failing shard. Alert on outliers and per-tenant impact.

## 35. Advantages

- Horizontal write and storage scaling
- Per-shard failure and maintenance scope
- Tenant/geographic isolation
- Independent capacity placement
- Parallel backups and processing
- Enables growth beyond one database primary

## 36. Disadvantages and New Problems

- Shard-key lock-in
- Cross-shard joins/transactions/aggregations
- Global uniqueness difficulty
- Rebalancing complexity
- Hot shards and large tenants
- Distributed routing and metadata
- Multiplied operations and migrations
- More difficult backup/restore
- Scatter-gather tail latency
- Application/data-access coupling

## 37. When to Shard

Shard when:

- One optimized primary approaches a real write/storage limit.
- Growth exceeds vertical scaling horizon.
- Data has a natural ownership key.
- Workload can remain mostly shard-local.
- Team can operate routing, migration, and per-shard recovery.

Avoid premature sharding when:

- Read load can use cache/replicas.
- Cold data can be archived.
- Poor queries/indexes are the bottleneck.
- Cross-entity transactions dominate.
- Operational automation is immature.

## 38. Design Guidelines

- Shard only after simpler scaling steps.
- Choose key from both traffic and transaction locality.
- Keep shard mapping versioned and cached.
- Use virtual buckets or directory placement for movement.
- Co-locate related data.
- Avoid critical online scatter-gather.
- Design global uniqueness explicitly.
- Make migration writes idempotent and replayable.
- Fence stale owners during cutover.
- Replicate and back up every shard.
- Automate migrations and schema rollout with per-shard state.
- Monitor per-shard outliers, not only global averages.

## 39. Common Misconceptions

### "Sharding and replication are the same"

Sharding divides data; replication copies it. Most sharded systems use replication within each shard.

### "Adding shards automatically fixes a hot key"

One key remains on one owner unless split, cached, replicated, or redesigned.

### "Hash sharding makes rebalancing easy"

Simple modulo remaps most keys when shard count changes. Consistent hashing or virtual buckets help but data still moves.

### "Cross-shard transactions are impossible"

Some systems support them using distributed commit; the issue is latency, coordination, failure, and operational cost.

### "Every query can scatter to all shards"

It may work at small shard counts but tail latency and work grow with fanout. Build targeted views for critical queries.

### "Sharding is the first step for large data"

Optimization, vertical scale, partitioning, replicas, cache, and archive are usually simpler first.

## 40. Interview-Ready Summary

Sharding distributes different key ranges or buckets across independently owning database nodes, scaling writes and storage beyond one primary. The shard key must balance traffic, storage, query locality, and transaction boundaries. Range, hash, directory, tenant, and geographic strategies have different hotspot and query trade-offs. Sharding introduces cross-shard queries, transactions, uniqueness, routing, rebalancing, schema rollout, and backup complexity. Strong designs use replication per shard, versioned maps, virtual buckets, idempotent online migration, and shard-local access patterns.

## 41. Popular Interview Questions

### 1. What is database sharding?

Expected answer: Horizontal distribution of different data subsets across independently owning database nodes or clusters.

### 2. Sharding vs replication?

Expected answer: Sharding divides data for capacity; replication copies data for availability/read scale. They are commonly combined.

### 3. Sharding vs partitioning?

Expected answer: Partitioning may be inside one database for pruning/lifecycle; sharding usually distributes partitions across separate database owners and introduces routing/distributed operations.

### 4. How do you choose a shard key?

Expected answer: Balance high cardinality, storage/QPS distribution, query locality, transaction locality, stability, and bounded hot-key/tenant growth.

### 5. Range vs hash sharding?

Expected answer: Range supports locality/range queries but hotspots; hash balances keys but scatters ranges and complicates resizing.

### 6. What is a hot shard?

Expected answer: One shard receives disproportionate load/data because of key skew, tenant size, popularity, or query pattern.

### 7. What is scatter-gather?

Expected answer: Send a query to many/all shards and merge results, multiplying work and making tail latency depend on slow shards.

### 8. How do you handle cross-shard joins?

Expected answer: Co-locate data where possible; otherwise application composition, broadcast, repartition, or precomputed global view with stated consistency.

### 9. How do you handle cross-shard transactions?

Expected answer: Prefer local invariants; otherwise distributed transaction support or saga/escrow workflow with latency and failure trade-offs.

### 10. How do you enforce global uniqueness?

Expected answer: Deterministic unique-value owner, partitioned uniqueness service/table, supported global index, or reduce scope such as tenant uniqueness.

### 11. How do you reshard without downtime?

Expected answer: Snapshot/copy, capture concurrent changes, versioned idempotent dual application, validate, switch ownership atomically/fenced, drain, then remove old copy.

### 12. What are virtual shards?

Expected answer: Many logical buckets mapped to fewer physical shards, allowing selected bucket movement and weighted balancing.

### 13. How do you route requests to shards?

Expected answer: Application library, proxy/router, or database-native coordinator using a deterministic rule or versioned directory.

### 14. How do you back up a sharded database?

Expected answer: Back up each shard plus routing metadata, coordinate a consistent point if required, retain logs, and test full and partial restore.

### 15. When should you avoid sharding?

Expected answer: Before simpler optimizations are exhausted, when cross-shard operations dominate, or when the team cannot safely automate migration and recovery.
