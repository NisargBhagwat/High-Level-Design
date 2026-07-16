# Database Replication

## 1. What Replication Is

**Replication** maintains copies of data on multiple database nodes and propagates changes among them.

```mermaid
flowchart LR
    C["Application"] --> P[("Primary/leader")]
    P -. "Replication stream" .-> R1[("Replica 1")]
    P -. "Replication stream" .-> R2[("Replica 2")]
```

Replication can support:

- Higher availability
- Failure recovery
- Read scaling
- Geographic proximity
- Disaster recovery
- Analytics isolation

It also introduces lag, consistency choices, failover, conflict, and operational complexity.

## 2. The Problem Before Replication

With one database node:

- Node failure makes data unavailable.
- Storage failure can lose data.
- Maintenance requires downtime.
- One machine serves every read.
- Distant users experience high latency.
- Disaster recovery requires restoring a backup.

Replication creates additional live copies, but a copy is useful only if it is current enough, independently placed, and can be promoted or read safely.

## 3. Replication Is Not Backup

Replication copies live changes, including:

- Accidental deletion
- Incorrect update
- Application corruption
- Malicious changes
- Schema mistakes

A backup preserves historical recoverability. A replica improves live availability or capacity.

```text
Replication -> survive component failure and serve traffic
Backup      -> recover previous data state
```

Production systems need both.

## 4. Replication Terminology

Common terms:

- **Leader / primary:** node coordinating or accepting writes.
- **Follower / replica / standby:** node applying changes from another node.
- **Log Sequence Number (LSN) or position:** progress marker in the change log.
- **Replication lag:** distance in time or log position between source and replica.
- **Promotion:** making a replica writable/leader.
- **Failover:** switching traffic after a failure.
- **Switchover:** planned role change.
- **Quorum:** required subset of replicas for an operation.

Product terminology differs, so define roles rather than relying only on names.

## 5. Leader-Follower Replication

One leader accepts writes; followers copy its changes.

```mermaid
sequenceDiagram
    participant A as Application
    participant L as Leader
    participant R1 as Replica 1
    participant R2 as Replica 2

    A->>L: Write
    L->>L: Commit locally
    L-->>A: Success according to policy
    L-->>R1: Replicate change
    L-->>R2: Replicate change
    R1->>R1: Apply
    R2->>R2: Apply
```

Advantages:

- Simple write ordering
- Strong consistency on leader reads
- Followers can serve selected reads
- Common and well understood

Disadvantages:

- Leader is the write bottleneck.
- Failover requires a new leader.
- Followers can lag.
- Cross-region writes pay leader distance.

## 6. Synchronous Replication

The leader waits for one or more replicas to acknowledge before confirming commit.

```mermaid
sequenceDiagram
    participant A as Application
    participant L as Leader
    participant R as Synchronous replica

    A->>L: Write
    L->>R: Replicate required log/data
    R-->>L: Durable acknowledgement
    L-->>A: Commit success
```

Advantages:

- Lower risk of acknowledged write loss after leader failure
- Replica is closer to current for promotion

Disadvantages:

- Higher write latency
- Slow replica slows commits
- Replica/network failure can block writes
- Cross-region synchronous replication is expensive in latency

Synchronous is not automatically "wait for every replica." Many systems wait for a configured quorum or one synchronous standby.

## 7. Asynchronous Replication

The leader acknowledges after local commit, and followers catch up later.

Advantages:

- Lower write latency
- Leader can continue if replicas are temporarily unavailable
- Good for distant replicas and read scaling

Disadvantages:

- Replica reads can be stale.
- Recent acknowledged writes can be lost during failover if they never reached the promoted replica.
- Lag can grow without an immediate write failure.

Asynchronous replication trades stronger failover durability for latency and availability.

## 8. Semi-Synchronous or Quorum Acknowledgement

The leader waits for a subset, such as one nearby replica, while others remain asynchronous.

Example:

```text
Primary in zone A
Synchronous standby in zone B
Asynchronous DR replica in region C
```

This provides stronger local failure durability without paying cross-region latency for every write.

The exact guarantee depends on what each acknowledgement means: received in memory, written to log, flushed to durable storage, or applied and visible.

## 9. Physical Replication

Physical replication copies low-level storage or log changes.

Advantages:

- Faithful copy
- Efficient engine-native recovery
- Often supports full database replication

Disadvantages:

- Tight engine/version/storage-format coupling
- Less selective
- Harder to transform data

Common use: hot standby for the same database engine.

## 10. Logical Replication

Logical replication sends row/statement/change events representing data mutations.

Advantages:

- Selective tables or changes
- Version migration and data integration
- Possible transformation
- Useful for change-data capture

Disadvantages:

- More decoding/apply work
- Some schema or DDL changes need separate handling
- Conflict and identity rules matter
- Sequence and large-object behavior can be special

Logical replication is often used for migrations, search indexing, analytics feeds, and selected replicas.

## 11. Statement-Based vs Row-Based Replication

### Statement-based

Replicate the SQL operation.

Problem: nondeterministic expressions, triggers, time, or execution context can produce different results.

### Row-based

Replicate changed row values.

Benefit: deterministic result replication.

Cost: large updates can generate large logs.

Some systems use mixed or logical-change approaches. Understand the change representation because it affects correctness and volume.

## 12. Snapshot and Change Log Bootstrap

A new replica needs an initial data copy plus changes that occur during copying.

Typical flow:

1. Record a consistent snapshot point.
2. Copy the base snapshot.
3. Retain change logs generated after that point.
4. Restore the snapshot on the replica.
5. Replay retained changes.
6. Catch up to current position.
7. Mark replica ready.

Large replicas require storage, network, and log-retention planning. If logs expire before the copy finishes, bootstrap must restart.

## 13. Replication Lag

Lag can be measured as:

- Time behind leader
- Bytes/log positions behind
- Time until applied and query-visible

Causes:

- Network delay
- Slow disk
- Large transaction
- Replica CPU saturation
- Long-running read blocking cleanup/apply behavior
- Schema changes
- Insufficient apply parallelism
- Burst of writes

One "seconds behind" metric can be misleading when clocks differ or no new writes occur. Track log positions and apply progress too.

## 14. Stale Reads

An asynchronous replica can return old data.

Example:

1. User changes address on leader.
2. Next page reads a lagging replica.
3. User sees old address.

This can confuse users or violate workflows.

Mitigations:

- Read leader after user writes.
- Use session stickiness for a bounded period.
- Track commit position/version and wait for a replica to catch up.
- Route critical reads to leader.
- Design UI for acknowledged asynchronous state.

## 15. Monotonic Read Problem

A client reads replica A at version 20, then replica B at version 18 and appears to move backward.

Mitigations:

- Session affinity to one replica
- Version token and minimum-readable position
- Leader reads for critical sessions
- Replica selection based on apply position

Read consistency is a routing concern in addition to a database concern.

## 16. Failover

When the leader fails:

1. Detect failure.
2. Confirm or establish leadership authority.
3. Choose the most suitable replica.
4. Promote it.
5. Fence the old leader.
6. Redirect clients.
7. Rebuild replication topology.
8. Reconcile uncertain writes.

```mermaid
flowchart LR
    A["Old leader failed"] --> E["Election/failover controller"]
    E --> P["Promote replica"]
    P --> R["Redirect applications"]
    P --> F["Fence old leader"]
```

Failover is a process, not merely changing a DNS record.

## 17. Split Brain

Split brain occurs when multiple nodes believe they can accept authoritative writes.

Causes:

- Network partition
- Incorrect failure detection
- Manual promotion without fencing
- Stale coordination lease

Consequences:

- Divergent writes
- Duplicate IDs
- Conflicting invariants
- Difficult reconciliation

Mitigations:

- Consensus/quorum leader election
- Leases with bounded clocks
- Fencing tokens
- Storage-level write protection
- Single authoritative routing path

The old leader must be prevented from writing before the new leader is trusted.

## 18. Fencing Tokens

A monotonically increasing leadership token accompanies writes:

```text
Leader generation 41
New leader generation 42
```

Storage rejects writes from generation 41 after accepting generation 42.

Fencing is stronger than asking the old process politely to stop. It protects against paused or partitioned processes resuming later.

## 19. Data Loss During Failover

With asynchronous replication:

```text
Leader acknowledges write W
Leader fails before sending W
Replica is promoted without W
```

Possible handling:

- Accept the stated RPO and reconcile from client/external logs.
- Use synchronous/quorum acknowledgement for critical writes.
- Recover old leader logs before finalizing where safe.
- Mark uncertain operations and query by idempotency ID.

High availability does not guarantee zero data loss.

## 20. Planned Switchover

A controlled switchover can:

1. Stop or drain writes.
2. Let target catch up.
3. Verify zero/acceptable lag.
4. Transfer leadership.
5. Redirect traffic.
6. Resume writes.

This is safer than emergency failover and useful for maintenance, testing, and region migration.

Regular switchover exercises prove that replicas are usable rather than decorative.

## 21. Multi-Leader Replication

Multiple leaders accept writes, commonly in different regions.

```mermaid
flowchart LR
    C1["Region A clients"] --> L1[("Leader A")]
    C2["Region B clients"] --> L2[("Leader B")]
    L1 <-. "Replicate both ways" .-> L2
```

Advantages:

- Local write latency
- Region can accept writes during some link failures

Disadvantages:

- Concurrent write conflicts
- Uniqueness and sequence generation challenges
- Cycles and duplicate change handling
- Harder schema changes
- Conflict resolution can lose intent

Use when writes can be partitioned by region/user or have safe merge semantics.

## 22. Multi-Leader Conflict Examples

### Same field changed

Region A changes name to X; region B changes it to Y.

### Unique value collision

Two users claim the same username in separate regions.

### Delete vs update

One region deletes a record while another updates it.

### Ordering conflict

State transitions arrive in different order.

Resolution options:

- Partition write ownership
- Last-write-wins
- Version/causal merge
- Application conflict review
- CRDT for suitable data

Avoid multi-leader for invariants that cannot be merged safely.

## 23. Leaderless Replication

Clients or coordinators write to several replicas and read from several replicas without one permanent leader.

Parameters:

- `N`: replicas
- `W`: required write acknowledgements
- `R`: required read responses

Advantages:

- No single leader role
- High availability under some node failures
- Tunable read/write behavior

Disadvantages:

- Conflicting concurrent versions
- Read repair and anti-entropy required
- Quorum assumptions are subtle
- Hot keys still concentrate work

## 24. Replication Topologies

### Single leader with followers

Common for operational databases.

### Cascading replication

Follower replicates to downstream followers, reducing leader fanout.

Trade-off: additional lag and dependency chain.

### Multi-leader

Several write origins with conflict resolution.

### Leaderless

Quorum-like operations across peers.

### Cross-region standby

One remote copy primarily for disaster recovery.

Select topology from write locality, consistency, RPO, latency, and operations.

## 25. Cross-Region Replication

Benefits:

- Regional disaster recovery
- Local reads
- Geographic data copies

Problems:

- High and variable network latency
- Large transfer cost
- Replication lag
- Data residency constraints
- Regional failover capacity
- Split-brain prevention
- Different dependency readiness

Synchronous cross-region commit offers stronger RPO but user writes pay speed-of-light and network reliability cost.

## 26. Replication and Schema Changes

Schema changes must be compatible with replication/apply order.

Safe principles:

- Expand schema before new writes use it.
- Keep old replicas/readers compatible.
- Avoid long blocking rewrites.
- Monitor apply lag during index builds/migrations.
- Coordinate logical replication mappings.
- Backfill in bounded batches.

A replica applying old-format changes to a new incompatible schema can fail.

## 27. Replication Slots and Log Retention

Some databases retain logs required by each replica/consumer until acknowledged.

If a replica stops:

- Source logs can grow until disk fills.

If retention is capped:

- The replica may fall too far behind and require reinitialization.

Monitor inactive consumers, retained bytes, disk capacity, and recovery time.

## 28. Read Scaling

Followers can serve read-only workloads:

- Product catalog reads
- Reports
- Search feeder
- Backups
- Analytics extracts

But read replicas consume replication and storage resources and can lag under heavy queries.

They do not scale writes to the same leader-owned data.

Read replicas are covered separately in [Read Replicas](./09-read-replicas.md).

## 29. Backup from a Replica

Running backup on a replica can reduce leader I/O, but verify:

- Backup is transactionally consistent.
- Replica is current enough.
- Required logs are retained.
- Heavy backup does not create dangerous lag.
- Restore includes all required metadata.

A backup taken from a replica is still a backup only if it is retained independently and restore-tested.

## 30. Monitoring

- Replication lag by bytes, time, and apply position
- Replica availability
- Log send/write/flush/apply stages
- Retained log volume
- Replica read latency and saturation
- Failover readiness
- Promotion count and duration
- Conflicts
- Replica divergence/repair backlog
- Cross-region transfer
- Data loss or unknown writes after failover
- Recovery point and recovery time tests

Alert before lag becomes unrecoverable or logs fill source storage.

## 31. Real-World Example: Order Database

```mermaid
flowchart LR
    A["Order API"] --> P[("Primary in zone A")]
    P -->|"Synchronous log acknowledgement"| S[("Standby in zone B")]
    P -. "Asynchronous" .-> R[("DR replica in region C")]
    BI["Reporting jobs"] --> R
```

Design intent:

- Primary handles writes and strong reads.
- Nearby standby reduces acknowledged-write loss during zone failure.
- Remote asynchronous replica supports DR and reports.
- Backups protect historical recovery.
- Failover is tested, and the old primary is fenced.

Amazon RDS Multi-AZ/read replicas are one managed example; exact acknowledgement and failover semantics must be checked for the chosen engine/service.

## 32. Advantages

- Live redundancy
- Higher read capacity
- Faster failover than backup restore
- Geographic copies
- Maintenance and migration options
- Isolation for reports and backups

## 33. Disadvantages and New Problems

- Replication lag and stale reads
- Failover and split-brain risk
- Additional storage/network cost
- Conflict resolution in multi-writer systems
- Schema-change coordination
- Log retention pressure
- Replica queries can slow apply
- Acknowledged write loss under asynchronous failover
- More monitoring and operational procedures

## 34. Design Guidelines

- State the replication topology and acknowledgement policy.
- Place replicas across the failure domains you need to survive.
- Route consistency-sensitive reads to an appropriate node.
- Track commit positions for read-your-writes when needed.
- Fence old leaders during promotion.
- Monitor log retention and apply lag.
- Keep failover capacity ready.
- Test promotion, switchover, and client reconnection.
- Use multi-leader only with explicit conflict semantics.
- Keep independent backups and restore tests.
- Define RPO and RTO from business impact.
- Treat schema change as a replicated operation.

## 35. Common Misconceptions

### "Replication means no data loss"

Asynchronous failover can lose writes not yet copied; corruption can replicate everywhere.

### "A replica is a backup"

It usually tracks current state and copies mistakes. Backups retain historical recovery points.

### "Synchronous replication means every replica is current"

The leader often waits for a configured subset and a specific acknowledgement stage, not every replica's applied state.

### "Read replicas scale writes"

They offload selected reads; writes remain limited by the leader or ownership model.

### "Failover is just promote a replica"

It requires failure detection, leader authority, fencing, client routing, uncertain-write handling, and topology rebuild.

### "Two leaders improve every workload"

They create conflicts and global invariant problems. Use only when writes can be safely partitioned or merged.

## 36. Interview-Ready Summary

Replication copies database changes across nodes for availability, read capacity, locality, or disaster recovery. Leader-follower is simplest for ordered writes; synchronous acknowledgement improves failover durability at latency/availability cost, while asynchronous replication improves write latency but allows lag and data loss on promotion. Multi-leader and leaderless topologies improve write locality or availability but require conflict and repair semantics. Replication must include monitoring, log retention, safe schema change, tested failover, old-leader fencing, and independent backups.

## 37. Popular Interview Questions

### 1. What is database replication?

Expected answer: Maintaining data copies on multiple nodes and propagating changes according to a topology and consistency/durability policy.

### 2. Synchronous vs asynchronous replication?

Expected answer: Synchronous waits for required replica acknowledgement before success, improving failover RPO but adding latency and failure coupling; asynchronous acknowledges locally and can lag/lose recent writes on failover.

### 3. What is replication lag?

Expected answer: Difference between source commit progress and replica receive/flush/apply visibility, measured by time or log position.

### 4. Is a replica a backup?

Expected answer: No. It copies live changes, including mistakes. Backups preserve historical restore points independently.

### 5. How does leader failover work?

Expected answer: Detect failure, establish authority, choose/current replica, promote it, fence old leader, redirect clients, handle uncertain writes, and rebuild topology.

### 6. What is split brain?

Expected answer: Multiple nodes accept authoritative writes simultaneously because leadership is ambiguous, causing divergent state. Prevent with consensus, quorum, leases, and fencing.

### 7. What is a fencing token?

Expected answer: A monotonically increasing leadership generation rejected when stale, preventing an old leader from writing after a new one takes over.

### 8. How do you provide read-your-writes with replicas?

Expected answer: Read from leader, keep session on leader briefly, or pass a commit position/version and select/wait for a caught-up replica.

### 9. Physical vs logical replication?

Expected answer: Physical copies engine-level log/storage changes and is tightly coupled; logical emits data-level changes and is more selective/flexible but needs schema and apply handling.

### 10. What is multi-leader replication?

Expected answer: Several nodes accept writes and exchange changes, improving local writes but creating conflicts, uniqueness, ordering, and schema challenges.

### 11. What is leaderless replication?

Expected answer: Operations contact several peer replicas using read/write acknowledgement sets, with conflict versions, read repair, and anti-entropy.

### 12. Can synchronous replication still lose data?

Expected answer: Depending on acknowledgement semantics, failure domains, bugs, corruption, or operator actions. Define what is durable and keep backups.

### 13. How do schema changes affect replicas?

Expected answer: They can block apply or break logical decoding. Use backward-compatible expand/backfill/contract changes and monitor lag.

### 14. How do you bootstrap a new replica?

Expected answer: Take a consistent snapshot, retain changes after its position, restore it, replay logs, catch up, and then mark ready.

### 15. Which replication metrics matter?

Expected answer: Send/write/flush/apply positions, time/byte lag, retained logs, conflicts, saturation, replica query impact, and tested failover/RPO/RTO.
