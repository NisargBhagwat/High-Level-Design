# Eventual Consistency

## 1. Definition

Eventual consistency allows replicas to differ temporarily. If updates stop and communication/repair continues, all replicas eventually converge to an equivalent state.

```mermaid
sequenceDiagram
    participant W as Writer
    participant A as Replica A
    participant B as Replica B
    participant R as Reader

    W->>A: Write profile_name="Asha"
    A-->>W: Success
    R->>B: Read profile
    B-->>R: Older value
    A-->>B: Replicate update later
    R->>B: Read again
    B-->>R: "Asha"
```

It trades immediate global agreement for lower coordination, better locality, or greater write availability.

## 2. The Problem Before It

Strong coordination across every replica can cause:

- High cross-region latency
- Rejected writes when quorum is unavailable
- Lower throughput
- Large tail-latency spikes
- Poor support for disconnected clients

Many domains do not require every copy to change at the same instant. Eventual consistency lets updates propagate asynchronously.

## 3. What It Guarantees and What It Does Not

Basic eventual consistency guarantees convergence under assumptions:

- New writes eventually stop for long enough.
- Nodes can communicate again.
- Repair/replication keeps running.
- Conflicts have deterministic resolution.
- Required metadata has not been lost or expired incorrectly.

It does not automatically guarantee:

- A convergence deadline
- Read-your-writes
- Monotonic reads
- Causal order
- No lost updates
- Preservation of every user's intent
- Exactly-once update application

These must be added or designed separately.

## 4. Typical Architecture

```mermaid
flowchart LR
    C1["Client in region A"] --> A[("Replica A")]
    C2["Client in region B"] --> B[("Replica B")]
    A -. "Async replication" .-> B
    B -. "Async replication" .-> A
    A <--> AE["Anti-entropy / repair"]
    B <--> AE
```

Architectures include:

- One leader with asynchronous followers
- Multi-leader replication
- Leaderless replicas accepting local writes
- Event-driven materialized views
- Cache and search-index propagation
- Offline-first client synchronization

Each has different conflict and durability semantics.

## 5. Staleness Window

The period between accepting a write and all relevant readers seeing it is the inconsistency or staleness window.

It depends on:

- Replication queue depth
- Network latency and outages
- Consumer processing rate
- Retry/backoff policy
- Index refresh interval
- Failed-node repair
- Hot partitions

Do not describe a system as "eventually consistent within two seconds" unless it is an enforced, monitored service objective. Basic eventual consistency has no deadline.

## 6. Why Replicas Diverge

### Propagation Delay

One replica has not received an update yet.

### Reordering

Updates arrive in a different order than they were sent.

### Duplicate Delivery

Retries deliver the same update more than once.

### Concurrent Writes

Two replicas accept changes without observing each other.

### Partial Failure

One replica is offline longer than the normal replication window.

### Clock Skew

Physical timestamps used for conflict selection do not reflect causal order.

## 7. Detecting Versions and Concurrency

Systems attach metadata to values or events.

### Monotonic Sequence or Log Position

Works well when one leader orders writes.

### Lamport Timestamp

Provides a logical order consistent with causality, but cannot by itself identify all concurrent updates.

### Version Vector

Tracks progress by writer/replica and can distinguish:

- Version `B` descends from `A`
- `A` and `B` are concurrent siblings

Cost: metadata grows with participants or requires compacting/scoping.

### Hybrid Logical Clock

Combines approximate physical time with logical counters to preserve event ordering despite moderate clock issues.

## 8. Conflict Resolution: Last-Write-Wins

Last-write-wins (LWW) chooses the value with the greatest timestamp or deterministic version order.

Benefits:

- Simple
- Deterministic convergence
- Low application effort

Problems:

- One valid concurrent update is discarded.
- Clock skew can select the wrong winner.
- "Last" may mean arrival order, not user intent.
- Deletes and updates can race.

Suitable for replaceable state such as a preferred theme. Risky for shopping carts, balances, or collaborative edits.

## 9. Conflict Resolution: Application Merge

Return concurrent versions to domain logic.

Example cart merge:

```text
Replica A: {book}
Replica B: {headphones}
Merged:    {book, headphones}
```

Advantages:

- Preserves domain intent better than LWW.
- Business-specific rules can reject impossible combinations.

Disadvantages:

- More application complexity
- Some conflicts require user/manual decision
- Merge must be deterministic and retry-safe

## 10. Conflict-Free Replicated Data Types

CRDTs are data types designed so concurrently updated replicas converge through mathematically safe merge rules.

Examples:

- Grow-only set
- Observed-remove set
- Grow-only counter
- Positive-negative counter
- Last-writer register with explicit semantics
- Map composed of CRDT values

Useful properties may include commutativity, associativity, and idempotence of merge.

New problems:

- Metadata and tombstone growth
- Domain semantics may not map naturally
- Some invariants still require coordination
- Removal behavior can be surprising

A CRDT can merge counters; it cannot independently guarantee that an account never goes below zero without an appropriate invariant-preserving design.

## 11. Read Repair

During a read, the coordinator compares replica versions and sends the newest/merged value to stale replicas.

```mermaid
sequenceDiagram
    participant C as Client
    participant Q as Coordinator
    participant A as Replica A v5
    participant B as Replica B v3

    C->>Q: Read key K
    Q->>A: Read K
    Q->>B: Read K
    A-->>Q: v5
    B-->>Q: v3
    Q-->>C: v5
    Q-->>B: Repair to v5
```

Benefits:

- Repairs popular keys naturally.
- Can improve returned freshness.

Limitations:

- Cold keys may never be read and remain stale.
- Reads become more expensive.
- Conflict resolution must be deterministic.

## 12. Anti-Entropy Repair

Background processes compare replicas and synchronize differences.

Merkle trees or range hashes can locate divergent key ranges without transferring all data.

Benefits:

- Repairs cold data.
- Handles nodes returning after long outages.

New problems:

- Consumes network, disk, and CPU.
- Repair can compete with foreground traffic.
- Large divergence may take a long time to heal.

## 13. Hinted Handoff

When a target replica is unavailable, another node temporarily stores a hint and forwards the update later.

Benefits:

- Keeps writes available.
- Speeds recovery for short failures.

Problems:

- Temporary holder can also fail.
- Hints consume storage.
- Long outages require full repair.
- Acknowledgement semantics must say whether hinted storage counts toward durability.

## 14. Deletes and Tombstones

Simply deleting a value locally is unsafe because an offline replica may later return the old value and resurrect it.

A **tombstone** is a versioned delete marker replicated like an update.

```text
v7: value exists
v8: tombstone/delete
```

Tombstones must be retained long enough for all replicas and repair paths to learn the deletion.

New problems:

- Storage grows until compaction.
- Removing tombstones too early can resurrect deleted data.
- Nodes offline longer than retention may require rebuild.

## 15. Strong Eventual Consistency

Strong eventual consistency means replicas that have received the same set of updates produce the same state, regardless of arrival order.

This strengthens convergence behavior but still allows replicas to differ before they have the same updates.

It should not be confused with linearizable strong consistency.

## 16. Eventual Consistency Through Messaging

Many microservice read models are eventually consistent:

```mermaid
flowchart LR
    O["Order service"] --> DB[("Order source of truth")]
    DB --> OB["Transactional outbox"]
    OB --> Q["Event broker"]
    Q --> S[("Search index")]
    Q --> A[("Analytics view")]
    Q --> N["Notification service"]
```

The outbox prevents a committed order from being silently disconnected from event publication. Consumers remain idempotent because delivery can repeat.

The API should expose whether derived views are pending rather than promising immediate update everywhere.

## 17. Example: Search Index

1. Product is updated in the primary database.
2. Change event is published.
3. Search consumer updates the inverted index.
4. Search may show the old product for a short period.
5. Direct product lookup uses the primary source and is current.

This is usually acceptable if:

- Lag is monitored.
- Product detail validates critical price/availability.
- Reindex and replay procedures exist.
- Search is not the source of truth.

## 18. Example: Social Reaction Counter

An exact global increment on one key can become a bottleneck.

Alternative:

- Maintain per-partition counters.
- Accept increments locally.
- Aggregate asynchronously.
- Display an approximate or slightly stale total.

For billing or quotas, use an authoritative exact path instead. The data's business use determines whether eventual aggregation is safe.

## 19. Example: Shopping Cart

A cart supports disconnected or multi-device additions.

Possible merge semantics:

- Item additions form a set/map keyed by product.
- Quantity updates carry operation IDs or causal versions.
- Removal uses explicit tombstone semantics.
- Checkout revalidates price and inventory authoritatively.

The cart can remain highly available while the irreversible purchase remains strongly validated.

## 20. User Experience Strategies

Eventual consistency should be designed into the UX/API:

- Return the accepted resource representation after a write.
- Show `PENDING`, `PROCESSING`, or `SYNCING` when work continues.
- Use read-your-writes for the initiating user.
- Avoid claims such as "deleted everywhere" before propagation completes.
- Provide operation-status endpoints.
- Reconcile optimistic UI with server versions.

Hiding asynchronous state creates confusing behavior and support incidents.

## 21. Monitoring and SLOs

Track:

- Replication lag in time and log positions
- Oldest unprocessed event
- Consumer backlog and retry rate
- Conflict count and resolution type
- Read-repair activity
- Anti-entropy backlog
- Tombstone count/age
- Replica divergence checks
- Percentage of reads violating freshness targets
- Time to converge after injected failures

"Eventually" must become measurable operationally.

## 22. Failure Scenarios

### Consumer Down for Hours

Backlog grows; recovery may overload the downstream database.

Mitigation: retention, controlled catch-up, backpressure, batching, and capacity planning.

### Duplicate Event

Consumer applies an increment twice.

Mitigation: idempotent operation, event ID deduplication, or state-based upsert.

### Reordered Event

Older profile update overwrites newer state.

Mitigation: per-key ordering, versions, or reject stale sequence numbers.

### Poison Event

One event repeatedly fails and blocks progress.

Mitigation: bounded retry, dead-letter workflow, alerting, and replay tools.

### Partition Heals With Conflicts

Silent LWW discards important intent.

Mitigation: domain merge, concurrent-version detection, or compensation.

## 23. When to Use It

Good fit when:

- Temporary staleness is acceptable.
- Operations commute or can merge.
- Local low latency is important.
- Writes should continue during disconnection.
- Data is a derived view of an authoritative source.
- The business can compensate for rare conflicts.

## 24. When Not to Use It Alone

Avoid relying only on eventual consistency for:

- Unique ownership
- Last-unit reservation
- Financial authorization
- Security revocation
- Non-negative balance invariant
- Workflow transitions that must not go backward

Use a strong authority for the decision and eventual copies for display or analysis.

## 25. Common Misconceptions

### "Eventually consistent systems are always available"

No. Eventual consistency is a convergence model, not a guarantee that every request succeeds.

### "Eventually means after a known short delay"

No. A bound must be separately designed and enforced.

### "LWW safely merges conflicts"

It selects one value and can lose another user's intent.

### "Retries will eventually fix replication"

Only with durable retention, idempotent handling, correct ordering, and enough capacity.

### "A message broker gives exactly-once business effects"

Delivery and business effect are separate; consumers still need idempotent state transitions.

## 26. Design Checklist

- What is the authoritative source?
- What is the expected and maximum tolerated staleness?
- Can concurrent writes happen?
- How are causal and concurrent versions represented?
- What is the conflict-resolution rule?
- Can updates be duplicated or reordered?
- How are deletes propagated?
- How are cold keys repaired?
- How long can a replica/consumer be offline?
- Is retention long enough for recovery?
- How does the user see pending state?
- Which decisions must revalidate against current authoritative data?

## 27. AWS Example Without Product Dependence

An order can be committed to an authoritative database, published through an outbox to a managed queue or stream, and projected into an AWS search service and analytics store. These projections are eventually consistent. The design still needs lag metrics, replay, idempotent consumers, and source-of-truth validation.

## 28. Interview Summary

- Eventual consistency permits temporary divergence and guarantees convergence under stated conditions.
- It lowers coordination cost and supports local/offline writes.
- Basic eventual consistency does not provide a convergence time or session guarantees.
- Version metadata detects stale and concurrent values.
- LWW is simple but can lose intent; domain merge and CRDTs are alternatives.
- Read repair and anti-entropy restore replicas.
- Tombstones prevent deleted data from reappearing.
- Messaging-based read models require outbox, idempotency, replay, and lag monitoring.
- Critical irreversible decisions should revalidate against an authoritative source.

## 29. Popular Interview Questions

### 1. What is eventual consistency?

Expected answer points:

- Replicas may differ temporarily.
- If writes stop and communication/repair proceeds, replicas converge.
- It does not promise a convergence deadline by itself.

### 2. What causes replica divergence?

Expected answer points:

- Propagation delay, partitions, concurrent writes, reordering, duplicates, and offline nodes.
- Clock-based resolution can also be affected by skew.

### 3. How are conflicts resolved?

Expected answer points:

- LWW, deterministic application merge, user resolution, or CRDTs.
- Describe risk of lost intent and domain suitability.

### 4. What is read repair?

Expected answer points:

- Compare versions during a read.
- Return/merge the correct value and repair stale replicas.
- Cold keys still need background anti-entropy.

### 5. What is anti-entropy?

Expected answer points:

- Background comparison and repair of replica ranges.
- Hash trees can locate differences efficiently.
- It consumes resources and must be scheduled/monitored.

### 6. Why are tombstones needed?

Expected answer points:

- A delete must be versioned and replicated.
- Otherwise an offline replica can resurrect old data.
- Retention and compaction must account for maximum offline time.

### 7. What is strong eventual consistency?

Expected answer points:

- Same set of updates produces the same state independent of arrival order.
- Often associated with CRDTs.
- Temporary divergence still exists.

### 8. How would you design an eventually consistent search index?

Expected answer points:

- Source database plus outbox/change stream.
- Idempotent indexing consumer with retries and replay.
- Monitor lag and validate critical fields against source.

### 9. Is eventual consistency safe for inventory?

Expected answer points:

- Not alone for strict last-unit reservation.
- It can serve catalog display or aggregate stock estimates.
- Authoritative reservation requires atomic coordination or carefully allocated quotas.

### 10. How do you make eventual consistency user-friendly?

Expected answer points:

- RYW/session version, optimistic response, pending status, operation lookup.
- Do not imply global completion before propagation.

### 11. What happens if an event is delivered twice?

Expected answer points:

- Duplicate business effect is possible.
- Use idempotent state transitions, event IDs, or upsert by version.

### 12. What should be monitored?

Expected answer points:

- Lag, backlog age, conflicts, retries, divergence, repair, tombstones, and convergence time.
- Tie metrics to a business freshness SLO.

