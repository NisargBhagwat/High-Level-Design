# Leader-Follower Pattern

## 1. What Leader-Follower Is

Leader-follower is a replication/coordination pattern in which one node is authoritative for ordered state changes and one or more followers copy its log/state. Followers may serve reads, stand by for failover, or relay replication.

~~~mermaid
flowchart LR
    W["Writes / authoritative reads"] --> L[("Leader")]
    L -. "ordered replication log" .-> F1[("Follower 1")]
    L -. "ordered replication log" .-> F2[("Follower 2")]
    R["Eligible stale reads"] --> F1
    R --> F2
~~~

The pattern simplifies write ordering at the cost of leader bottleneck/failover and follower lag.

## 2. The Problem Before Leader-Follower

With one node:

- Failure causes unavailability.
- Maintenance requires downtime.
- All reads and writes share capacity.
- Disaster recovery requires restore.

Allowing every replica to accept writes creates conflict/order/coordination complexity.

Leader-follower keeps one ordered write authority while maintaining live copies.

### Benefits

- One authority provides an ordered write history within its scope.
- Followers improve redundancy and may serve eligible reads.
- Failover can restore service without restoring a backup first.

### Costs and New Problems

- The leader remains a write bottleneck and failure transition point.
- Followers can lag and return stale data.
- Election, quorum, terms, fencing, and promotion policy are needed to avoid split brain or data loss.

## 3. Core Roles

- **Leader/primary:** accepts or coordinates writes.
- **Follower/replica/standby:** receives ordered changes and applies them.
- **Replication log:** durable sequence of changes.
- **Position/term/epoch:** progress and leadership generation.
- **Promotion:** follower becomes leader.
- **Failover:** traffic changes after failure.
- **Switchover:** planned role change.

Product terms differ. Define behavior and guarantees.

## 4. Write Flow

~~~mermaid
sequenceDiagram
    participant A as Application
    participant L as Leader
    participant F as Follower
    A->>L: Write command
    L->>L: Validate and append/commit
    L-->>F: Replicate ordered log
    F->>F: Persist/apply
    L-->>A: Success according to acknowledgement policy
~~~

The acknowledgement policy determines durability/latency.

## 5. Synchronous Replication

Leader waits for one or more followers to acknowledge before confirming.

Possible acknowledgement means:

- Received in memory
- Written to log
- Flushed to durable storage
- Applied and visible

Advantages:

- Lower acknowledged-write loss after leader failure
- Current follower available for promotion

Costs:

- Higher write latency
- Slow/unavailable required follower can block writes
- Cross-region round trip can be expensive

Synchronous does not necessarily mean every follower.

## 6. Asynchronous Replication

Leader acknowledges after local commit; followers catch up later.

Advantages:

- Lower write latency
- Leader remains available during follower/network interruption
- Practical for distant replicas

Costs:

- Stale follower reads
- Recent acknowledged writes may be absent from promoted follower
- Lag can grow silently

It trades failover durability/read freshness for latency and availability.

## 7. Semi-Synchronous or Quorum Acknowledgement

Example:

~~~text
leader zone A
synchronous follower zone B
asynchronous DR follower region C
~~~

Leader waits for nearby durable copy, not remote region.

This can survive a local node/zone failure with low data-loss risk while avoiding cross-region write latency. Exact guarantee depends on acknowledgement and promotion policy.

## 8. Replication Lag

Lag stages:

~~~text
leader generated
-> sent
-> follower received
-> follower persisted
-> follower applied
-> visible to query snapshot
~~~

Measure:

- Log position difference
- Time lag
- Receive/apply rate
- Replay conflicts/errors
- Oldest unapplied transaction
- Source retention remaining

"Seconds behind" can hide whether network, storage, CPU, locks, or a long query is responsible.

## 9. Read Scaling

Eligible reads can go to followers:

- Browse/catalog
- Reports
- Historical views
- Analytics extracts

Unsafe/staleness-sensitive examples:

- Confirm just-created order
- Final account balance
- Authorization revocation
- Locking read for a write decision

Leader-follower increases read capacity, not normal single-leader write capacity. Writes also generate replication work.

## 10. Read-After-Write

Sequence:

~~~text
write commits on leader at position 500
read hits follower at position 498
-> old/not-found result
~~~

Solutions:

- Read leader after write for bounded session.
- Return commit position and choose/wait for follower at least 500.
- Pin session to a sufficiently current replica.
- Show optimistic command result for soft UI.
- Use synchronous apply/read policy for critical subset.

Time-based sleep is fragile under variable lag.

## 11. Monotonic Reads

A user can see version 20 from follower A and later version 18 from follower B.

Mitigate:

- Track highest observed version/position.
- Route to follower at least that current.
- Session affinity.
- Fall back to leader.

Affinity alone fails when pinned replica is lost unless minimum-version state follows the session.

## 12. Follower Read Consistency

Follower may be:

- Crash-consistent log receiver
- Readable only after apply
- Transactionally consistent snapshot behind leader
- Configured with delayed apply for recovery

Know whether a read can observe partial transaction. Mature database replication typically preserves transaction boundaries, but application-level replication must implement atomic apply.

## 13. Leader Failure

Failover flow:

1. Detect/confirm leader unavailable.
2. Stop/fence old leader from accepting writes.
3. Select eligible sufficiently current follower.
4. Promote in a new term/epoch.
5. Route writes to new leader.
6. Rejoin/rebuild old node as follower.
7. Reconcile possible data loss/duplicate client outcomes.

Fast failure detection risks false failover during network partitions.

## 14. Split Brain and Fencing

Split brain: two nodes believe they are leader and accept conflicting writes.

Prevent with:

- Consensus/quorum leadership
- Majority leases with careful time assumptions
- Fencing token/term on every write to shared resources
- Network/storage-level fencing
- Single writer endpoint plus stale-leader rejection

A load balancer changing DNS is not sufficient if old leader can still write.

## 15. Fencing Token

Each leadership term has increasing token:

~~~text
leader A token 41
leader B token 42
storage accepts only token >= current
late write from A token 41 -> rejected
~~~

The protected resource must enforce the token. A token merely logged by the old leader provides no safety.

## 16. Leader Election

Election requires agreement on one leader, often using a consensus system or database-specific quorum.

Election design considers:

- Term/epoch
- Candidate freshness
- Majority availability
- Network partitions
- Timeout/jitter
- Membership change
- Fencing

Do not hand-roll leader election with a cache key and TTL for critical data without understanding lease expiry, clock pause, partition, and stale owner.

## 17. Failover Data Loss

With async replication:

~~~text
leader acknowledged versions 101..105
best follower has through 102
leader lost
promotion loses 103..105
~~~

Application clients may retry and create duplicates or conflicting state.

Define:

- RPO
- Promotion freshness threshold
- Whether to wait for old leader/data
- Idempotency after failover
- Lost-write reconciliation

## 18. Cascading Replication

~~~text
leader -> regional follower -> downstream followers
~~~

Benefits:

- Reduces leader replication connections/bandwidth
- Regional distribution

Costs:

- Additional lag
- Upstream follower becomes dependency
- More complex failover topology

Monitor each hop and ensure logs are retained long enough for disconnected followers.

## 19. Log Retention and Replica Recovery

Follower needs every log segment after its position.

If it falls beyond retention:

- Incremental catch-up fails.
- Follower requires new snapshot/base backup.

Replication slots/retention guarantees can protect follower but may fill leader storage if follower is dead. Bound and alert retained bytes/age.

## 20. Write Bottleneck

One leader serializes/coordinates writes.

Scale options:

- Vertical capacity
- Optimize transactions/indexes
- Batch/partition work
- Shard by key, each shard with own leader
- Multi-leader/leaderless only with conflict/consistency design

Adding followers does not remove hot leader write lock or global invariant.

## 21. Schema Changes

Followers and old/new application versions coexist.

Use compatible schema migration:

- Add before use.
- Replication/applier understands new records.
- Backfill carefully.
- Stop old use.
- Remove later.

Logical replication may require explicit handling of DDL. Physical replication may copy it automatically, but application compatibility still matters.

## 22. Multi-Region

Common:

~~~text
writes -> home/primary region leader
local region followers -> low-latency stale reads
remote follower -> DR promotion
~~~

Trade-offs:

- Remote users pay write latency to leader.
- Cross-region async replication has RPO.
- Sync cross-region raises write latency/reduces availability.
- Data residency and failover routing.

Follower in another region is useful only if dependencies, identity, capacity, and promotion are ready.

## 23. Replication Is Not Backup

Replication copies:

- Accidental deletion
- Bad update
- Corruption at application level
- Malicious authorized write

Backup/PITR preserves historical recovery. Use both and test restore.

A deliberately delayed follower can help some errors but is not a complete immutable backup policy.

## 24. Leader-Follower Beyond Databases

The pattern appears in:

- Broker partition leader and replicas
- Search index primary/replica shards
- Distributed scheduler/controller leader
- Cache replication

For stateless controller leadership, followers may be standby rather than serve reads. Core concerns remain election, log/state, failover, fencing, and lag.

## 25. Observability

- Leader identity/term
- Write rate/latency/error
- Replication send/receive/persist/apply positions
- Time/byte lag
- Follower replay error/conflict
- Log retention/storage
- Read routing/freshness fallback
- Election/failover duration
- Split-brain/fencing rejection
- Lost/reconciled writes
- Backup/restore health

Alert before lag exceeds RPO or log-retention window.

## 26. Testing

- Leader process/node/zone failure
- Network partition and false suspicion
- Old leader returns late
- Follower behind promotion threshold
- Synchronous follower loss
- Log retention exhaustion/reinitialize
- Read-after-write/monotonic routing
- Heavy follower query causing apply lag
- Schema rollout/version skew
- Cross-region failover
- Idempotent client retry after unknown commit
- Backup restore independent of replicas

## 27. AWS Example

Examples:

- Amazon RDS/Aurora primary plus read replicas/standby according to product
- DynamoDB global table architecture uses different multi-region semantics, not simple single leader in all modes
- Amazon MSK/Kinesis partitions/shards have ordered replication/leadership concepts
- Route 53/load balancers/proxies route endpoints

For RDS/Aurora, distinguish Multi-AZ availability standby from read replica features for the specific engine/product. Do not assume every replica is readable/promotable with the same guarantee.

## 28. Common Mistakes

- Reads routed to follower solely because SQL is `SELECT`
- Lag measured only as one seconds value
- Sleep used for read-after-write
- Followers assumed to scale writes
- Failover without fencing old leader
- Async acknowledged writes assumed zero RPO
- Stalest follower promoted automatically
- Replication slot fills leader disk
- Heavy reports stop apply
- Schema change breaks followers/old app
- Replica treated as backup
- Cross-region follower called DR without tests/dependencies

## 29. Leader-Follower Checklist

- Leader write authority and follower roles are explicit.
- Acknowledgement means received/persisted/applied and sync subset is known.
- Lag stages/positions and source log retention are monitored.
- Read routing is based on consistency requirement.
- Read-after-write and monotonic-read behavior is defined.
- Election uses quorum/term and stale leader is fenced.
- Promotion eligibility and async RPO/lost-write policy are explicit.
- Client writes are idempotent across failover uncertainty.
- Write bottleneck/sharding trigger is known.
- Schema changes support replication and version coexistence.
- Multi-zone/region dependencies and capacity are ready.
- Backup/PITR and failover/restore are independently tested.

## 30. Popular Interview Questions

1. **What is leader-follower replication?**  
   Expected answer points: one ordered write authority; followers copy log/state for reads, availability, failover or locality.
2. **Synchronous versus asynchronous replication?**  
   Expected answer points: wait for follower acknowledgement improves failover durability but adds latency/availability coupling versus lag/RPO risk.
3. **Do followers scale writes?**  
   Expected answer points: no in standard single-leader model; leader remains write bottleneck and replication adds work.
4. **What is replication lag?**  
   Expected answer points: source-to-follower send/receive/persist/apply/visibility position/time difference.
5. **How do you provide read-after-write?**  
   Expected answer points: leader pin, commit-position-aware follower wait/selection, session state or authoritative command response.
6. **What are monotonic reads?**  
   Expected answer points: never observe older version after newer; track minimum version, affinity/current replica, fallback leader.
7. **What is split brain?**  
   Expected answer points: multiple leaders accept writes; prevent with quorum election, terms/leases and enforceable fencing.
8. **What is a fencing token?**  
   Expected answer points: increasing leadership epoch enforced by resource so stale leader's later writes are rejected.
9. **Can failover lose acknowledged writes?**  
   Expected answer points: yes with async replication if promoted follower lacks them; define RPO/eligibility/reconciliation.
10. **Why can a follower need full rebuild?**  
    Expected answer points: falls behind beyond retained log; restore snapshot/base backup then catch up.
11. **Why is a replica not a backup?**  
    Expected answer points: copies live deletion/corruption/malicious writes; backup preserves historical point-in-time recovery.
12. **How does multi-region leader-follower trade off?**  
    Expected answer points: leader write locality/remote latency, sync latency/availability versus async stale/RPO, tested promotion/dependencies.
