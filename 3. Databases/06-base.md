# BASE and Eventual Consistency

## 1. What BASE Means

BASE is a descriptive model associated with some highly available distributed data systems:

- **Basically Available**
- **Soft State**
- **Eventual Consistency**

BASE emphasizes continued operation and asynchronous convergence when maintaining one immediately consistent view across distributed replicas would require blocking or rejecting work.

BASE is not a formal guarantee as precise as a specific isolation or consistency model. Use it as a starting vocabulary, then state actual behavior.

## 2. The Problem BASE-Style Systems Address

Suppose data is replicated across distant regions.

Synchronous coordination for every write can cause:

- High latency from network round trips
- Unavailability when a region or link is unreachable
- Lower throughput
- Large coordination overhead

Allowing local acceptance and later propagation improves availability and latency, but replicas temporarily diverge.

```mermaid
flowchart LR
    C1["Client in region A"] --> R1[("Replica A")]
    C2["Client in region B"] --> R2[("Replica B")]
    R1 <-. "Asynchronous replication" .-> R2
```

BASE-style design accepts that divergence and provides rules for convergence.

## 3. Basically Available

The system aims to return an acceptable response for most requests, even during some component or network failures.

"Basically" is important. A system may:

- Serve stale data
- Reject only operations requiring strong coordination
- Degrade optional fields
- Accept writes locally and reconcile later
- Return partial results

Basically available does not mean every request always succeeds or every result is current.

## 4. Soft State

State may change over time even without a new user request because of:

- Asynchronous replication
- Expiration/TTL
- Background conflict resolution
- Read repair
- Anti-entropy synchronization
- Derived view updates
- Delayed event processing

Example: a profile update reaches one replica now and another seconds later.

Soft state does not mean data is random. Transitions should be explainable by defined background processes.

## 5. Eventual Consistency

If no new updates occur and communication/repair continue, all replicas eventually converge to a compatible state.

Eventual consistency does not specify:

- How long convergence takes
- What a read returns before convergence
- Which conflicting value wins
- Whether a client reads its own write
- Whether updates are lost under conflict

Those guarantees must be defined separately.

## 6. Example: Social Like Count

Users in different regions like a post.

Each region increments a local component and updates are merged asynchronously.

```text
Region A displays 1,004 likes
Region B displays 1,006 likes
After convergence both display 1,007
```

Temporary count difference is usually acceptable. Losing a financial debit would not be.

Use BASE-style behavior for data whose business meaning tolerates temporary divergence and has a correct merge strategy.

## 7. Eventual Consistency Is Not Random Staleness

A professional design defines:

- Expected lag, such as p99 under 5 seconds
- Read consistency options
- Session guarantees
- Conflict resolution
- Repair mechanism
- Monitoring and alert thresholds
- Behavior when convergence stops

"Eventually" without a measured objective can hide a broken replication pipeline.

## 8. Convergence Requirements

For replicas to converge, the system needs:

- Updates that are retained or replayable
- A way to detect missing/divergent state
- A deterministic merge or winner rule
- Idempotent application of repeated updates
- Repair after temporary failure

If two replicas simply overwrite each other unpredictably, the system is not well designed merely because it is called eventually consistent.

## 9. Last-Write-Wins (LWW)

Choose the value with the greatest timestamp or version ordering.

Advantages:

- Simple
- Compact metadata
- Deterministic if ordering is well defined

Problems:

- Clock skew can choose the wrong writer.
- Concurrent valid updates can be silently lost.
- "Last" by processing time may not match business intent.

Good use:

- Replaceable preference where only the final selected value matters.

Poor use:

- Account balances or independent cart additions.

Use logical/server-assigned versions where possible rather than trusting arbitrary client clocks.

## 10. Version Vectors and Causal Metadata

Version metadata can distinguish:

- One version descended from another
- Two versions updated concurrently

If one version dominates, use it. If updates are concurrent, merge or expose conflict.

Benefits:

- Detects concurrent updates more accurately than one timestamp

Costs:

- More metadata
- More complex merge and storage
- Metadata may grow with participants unless bounded

Use when preserving concurrent intent is worth the complexity.

## 11. Conflict-Free Replicated Data Types (CRDTs)

CRDTs are data structures whose updates can merge deterministically and converge despite reordering or duplication, under defined rules.

Examples:

- Grow-only set
- Observed-remove set
- Distributed counters
- Last-writer register variants

Benefits:

- Local updates with mathematically defined convergence
- Useful for collaborative and multi-region state

Costs:

- Specialized semantics
- Metadata and tombstone growth
- Not every business rule maps to a CRDT
- Product expectations may differ from merge mathematics

Use proven CRDT implementations rather than inventing an ad hoc merge algorithm.

## 12. Read Repair

During a read, the coordinator obtains several replica versions, returns the appropriate result, and updates stale replicas.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant R1 as Replica 1 v5
    participant R2 as Replica 2 v4
    participant R3 as Replica 3 v5

    C->>R1: Read
    C->>R2: Read
    C->>R3: Read
    R1-->>C: v5
    R2-->>C: v4
    R3-->>C: v5
    C-->>R2: Repair to v5
```

Read repair helps frequently read data. Cold data may remain divergent unless background repair also runs.

## 13. Anti-Entropy Repair

Background processes compare replica ranges or summaries and synchronize missing data.

Benefits:

- Repairs cold data
- Recovers after long outages

Costs:

- Network, disk, and CPU
- Competes with production traffic
- Slow repair increases risk window

Monitor repair completion and backlog. Replication is not self-healing unless repair actually runs successfully.

## 14. Hinted Handoff Concept

If a target replica is temporarily unavailable, another node can retain a hint or pending update and deliver it when the target returns.

Benefits:

- Maintains write availability during brief failures

Problems:

- Hints consume storage.
- Extended outages exceed retention.
- Recovery creates traffic bursts.
- It does not replace full anti-entropy repair.

## 15. Quorum-Style Reads and Writes

With `N` replicas:

- `W` replicas acknowledge a write.
- `R` replicas participate in a read.

If `R + W > N`, read and write sets overlap, which can improve the chance of seeing the latest acknowledged version under assumptions.

However:

- Sloppy quorums may contact different nodes.
- Concurrent writes need version resolution.
- Network timing and failed writes create complexity.
- Overlap alone does not guarantee full linearizability.

State the database's actual semantics rather than relying only on the formula.

## 16. Session Guarantees

Eventual systems can provide user-friendly guarantees:

### Read-your-writes

A user sees their own successful update.

Implementation options:

- Route session reads to the write region/leader.
- Track a version and wait until replica catches up.
- Return recent state from session/cache.

### Monotonic reads

A session does not move backward to an older version.

### Monotonic writes

A client's writes are applied in order.

### Causal consistency

Effects are not observed before known causes.

These are often sufficient without making every global read strongly consistent.

## 17. BASE Across Microservices

Even if each service uses an ACID database, asynchronous events create eventual consistency across services.

```mermaid
flowchart LR
    O[("Order DB")] --> E["OrderCreated event"]
    E --> I[("Inventory view")]
    E --> N[("Notification view")]
    E --> A[("Analytics view")]
```

The order commits first. Consumers update later.

Required design:

- Transactional outbox
- At-least-once publication handling
- Idempotent consumers
- Retry and dead-letter policy
- Replay and backfill
- Lag monitoring
- Reconciliation

## 18. Soft State in Caches and Derived Views

Examples:

- Cache expires by TTL.
- Search index updates asynchronously.
- Materialized view refreshes every minute.
- Recommendation scores recompute nightly.

These are soft/derived states. Their source of truth, staleness limit, rebuild process, and failure behavior must be explicit.

## 19. Business Invariants Under BASE

Not every invariant can wait for convergence.

Separate:

### Hard invariants

- Do not debit below allowed balance.
- Do not reserve the same unique seat twice.
- Do not process one idempotency key twice.

Use strongly coordinated local ownership or conditional writes.

### Soft/repairable invariants

- Like count is temporarily stale.
- Feed order differs briefly.
- Analytics dashboard lags.
- Search result misses a recent update.

Use asynchronous propagation and convergence.

A system can mix both by operation.

## 20. Escrow and Bounded Local Rights

Some distributed invariants can be partitioned into local rights.

Example inventory of 100 units:

```text
Region A allocated 60 sellable rights
Region B allocated 40 sellable rights
```

Each region sells only within its allocation without global coordination. Rebalancing transfers rights through a coordinated process.

Benefits:

- Local availability and low latency

Trade-offs:

- Capacity can be stranded in another region.
- Allocation and transfer are complex.
- Does not fit indivisible globally unique items.

## 21. Tombstones and Deletion

In replicated systems, immediate physical deletion can reappear from an offline replica.

A tombstone records that a value was deleted:

```text
key X -> deleted at version 17
```

The tombstone must remain long enough to reach replicas and repair.

Problems:

- Tombstones consume storage.
- Removing them too early can resurrect data.
- Keeping too many harms reads and compaction.
- Privacy deletion needs verified propagation.

Deletion is a distributed update, not simply absence.

## 22. Idempotency and Deduplication

Asynchronous and repair processes may deliver the same update repeatedly.

An idempotent consumer ensures:

```text
apply(event-847) once or many times -> same final intended effect
```

Techniques:

- Unique event ID table
- Upsert by version
- Conditional write
- Set-to-value instead of increment when possible
- Commutative operation
- Inbox/deduplication record

Deduplication retention must cover the retry/replay window.

## 23. Compensation and Reconciliation

Asynchronous workflows can partially succeed.

Compensation performs a new business action:

- Release inventory
- Refund payment
- Cancel shipment request

Reconciliation compares systems to detect drift:

```text
Paid orders without payment record
Reservations for cancelled orders
Search documents with old version
```

Repair should be idempotent, auditable, bounded, and safe to rerun.

## 24. Monitoring Eventual Consistency

Measure:

- Replication lag percentiles
- Oldest unprocessed event
- Queue depth
- Version difference among replicas
- Conflict rate
- Repair backlog and completion
- Tombstone/compaction pressure
- Read-your-writes failures
- Reconciliation mismatches
- Dead-letter count

Alert on business staleness, not only infrastructure health.

## 25. Failure Scenarios

### Network partition

Regions accept local writes; conflicts emerge on reconnection. Apply deterministic resolution and audit important conflict loss.

### Consumer outage

Derived view lags. Preserve replayable events, monitor age, and scale recovery without overloading the source.

### Poison event

One malformed event blocks processing. Isolate failure, dead-letter with context, fix and replay safely.

### Clock skew

Timestamp winner chooses the wrong value. Prefer server/logical versions for critical ordering.

### Repair never completes

Cold replicas diverge silently. Monitor repair coverage and test node replacement.

## 26. Real-World Example: Product Catalog and Search

1. Product service commits update in an ACID transaction.
2. The same transaction writes an outbox event.
3. Publisher sends event at least once.
4. Search consumer upserts product by product ID and version.
5. Search becomes consistent seconds later.
6. Reconciliation compares source versions with indexed versions.

During lag, product detail is current but search can show old text. Checkout always reads authoritative price and availability, never trusts the search document.

## 27. Advantages

- Better availability during some partitions/failures
- Lower local write/read latency
- High horizontal throughput
- Asynchronous decoupling
- Independent scaling of derived views
- Graceful degradation for noncritical data

## 28. Disadvantages and New Problems

- Stale reads
- Concurrent conflicts
- Complex merge semantics
- More application idempotency and repair logic
- Difficult testing and debugging
- Tombstone and metadata growth
- Users can observe temporary contradictions
- "Eventually" may become indefinitely behind without monitoring

## 29. When BASE-Style Behavior Fits

Good fit:

- Social counters and feeds
- Product search indexing
- Analytics dashboards
- Recommendation views
- DNS and cache propagation
- Multi-region preferences with merge rules
- Telemetry aggregation

Poor fit without stronger local coordination:

- Unique seat reservation
- Final payment ledger
- Password reset token consumption
- Strict inventory decrement
- Legal uniqueness constraint

Use strong operations for hard invariants and eventual propagation for derived or repairable state.

## 30. Design Guidelines

- Define actual consistency and staleness, not only say "BASE."
- Separate hard invariants from repairable views.
- Choose deterministic conflict semantics.
- Use idempotent events and consumers.
- Retain replayable history for recovery.
- Provide session guarantees where user experience needs them.
- Monitor lag and oldest unprocessed data.
- Build reconciliation and backfill tools.
- Treat deletion as a replicated versioned event.
- Avoid client-clock ordering for critical data.
- Test partitions, duplicate events, reordering, and long outages.
- Document when clients may observe stale state.

## 31. Common Misconceptions

### "BASE means no consistency"

It allows temporary divergence but requires defined convergence and business correctness.

### "Eventual consistency means a fixed delay"

It does not specify time. Production systems should define and monitor a staleness objective.

### "Last-write-wins preserves every update"

It can discard concurrent valid updates silently.

### "Availability means every operation succeeds"

Basically available systems may degrade or reject operations that need stronger coordination.

### "ACID and BASE cannot coexist"

ACID local transactions and BASE-style asynchronous propagation commonly coexist.

### "A message queue automatically creates convergence"

Consumers still need idempotency, ordering assumptions, retries, repair, and source-of-truth rules.

## 32. Interview-Ready Summary

BASE describes systems that remain broadly available, allow state to change through asynchronous background work, and converge eventually. Eventual consistency is incomplete without a lag target, session semantics, conflict resolution, idempotency, replay, repair, and monitoring. Techniques include last-write-wins, causal metadata, CRDTs, read repair, anti-entropy, tombstones, and reconciliation. Strong invariants should remain in coordinated transactions or conditional writes; BASE-style propagation is best for derived, mergeable, or repairable state.

## 33. Popular Interview Questions

### 1. What does BASE stand for?

Expected answer: Basically Available, Soft State, and Eventual Consistency.

### 2. What is eventual consistency?

Expected answer: Replicas may temporarily differ, but if updates stop and communication/repair succeeds, they converge according to defined rules.

### 3. What does eventual consistency not guarantee?

Expected answer: A convergence deadline, read-your-writes, no conflicts, or which value wins; each must be specified separately.

### 4. ACID vs BASE?

Expected answer: ACID emphasizes transactional guarantees within a boundary; BASE emphasizes availability and asynchronous convergence. They often coexist across system layers.

### 5. What is soft state?

Expected answer: State can change because of replication, expiry, repair, or background derivation even without a new direct user write.

### 6. How do replicas resolve concurrent writes?

Expected answer: Depending on semantics, timestamps/LWW, version vectors, application merge, CRDTs, or surfaced conflicts. Explain data-loss trade-offs.

### 7. What is read repair?

Expected answer: A read compares replica versions and updates stale copies while returning the selected current/merged value.

### 8. What is anti-entropy?

Expected answer: Background comparison and synchronization of replica ranges to repair divergence, including cold data.

### 9. What is a tombstone?

Expected answer: A replicated deletion marker retained long enough to prevent an old replica from resurrecting removed data.

### 10. How do you provide read-your-writes in an eventual system?

Expected answer: Route session reads to the writer/leader, use version tokens and wait, or retain recent session state until replicas catch up.

### 11. What is a CRDT?

Expected answer: A data type with operations/merge rules designed to converge deterministically despite duplicate, reordered, or concurrent updates.

### 12. How do you measure eventual consistency?

Expected answer: Replication/consumer lag, oldest event age, version divergence, conflict rate, repair backlog, and business reconciliation mismatches.

### 13. Can inventory use eventual consistency?

Expected answer: Product display count can be approximate, but final reservation needs a strong conditional operation or bounded rights such as escrow.

### 14. Why are idempotent consumers required?

Expected answer: At-least-once delivery, retries, and replay can repeat events. Idempotency prevents duplicate business effects.

### 15. How do you recover a stale search index?

Expected answer: Replay change events or rebuild from authoritative data, upsert by version, monitor lag, and reconcile missing/mismatched documents.
