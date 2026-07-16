# Strong Consistency

## 1. Meaning in System Design

"Strong consistency" is used loosely. In a high-level design discussion, clarify that you mean **linearizable access** unless another model is named.

Linearizable access makes a distributed data item behave like one correct copy:

- Each operation appears to take effect at one instant.
- Operations respect real-time order.
- After a successful write completes, a later read returns that write or a newer value.

```mermaid
sequenceDiagram
    participant C1 as Client A
    participant S as Distributed store
    participant C2 as Client B

    C1->>S: Write stock=4
    S-->>C1: Success
    C2->>S: Read stock
    S-->>C2: 4 or a newer value
```

## 2. The Problem It Solves

With asynchronously replicated copies:

1. A write succeeds on one node.
2. Propagation to another node takes time.
3. A later read reaches the stale node.
4. The system appears to move backward.

For some workflows this is merely confusing. For others it violates a business invariant:

- Two customers reserve the last seat.
- Two workers believe they own the same lease.
- A revoked permission remains usable.
- A unique username is allocated twice.
- A debit decision uses an old balance.

Strong consistency creates one authoritative operation order for the protected scope.

## 3. What Strong Consistency Does Not Automatically Mean

It does not by itself guarantee:

- Multi-row atomic transactions
- Serializable execution across many keys
- Valid business constraints
- Durability after every disaster
- Exactly-once side effects
- Zero downtime
- Low latency worldwide

A store can be linearizable per key but not atomic across keys. State the scope explicitly.

## 4. Common Implementation: Single Leader

All writes pass through one leader, which orders them.

```mermaid
flowchart LR
    C1["Client A"] --> L[("Leader")]
    C2["Client B"] --> L
    L -. "Replicate log" .-> F1[("Follower 1")]
    L -. "Replicate log" .-> F2[("Follower 2")]
```

Strong reads can:

- Go to the leader
- Go to a follower only after confirming it has applied a required position
- Use a lease or read-index protocol proving the reader is current

### Benefit

One node provides a straightforward write order.

### New Problem

The leader is a write bottleneck and failure requires safe election. A stale former leader must not continue accepting writes.

## 5. Synchronous Replication

The leader waits for required replicas before acknowledging.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F as Required follower

    C->>L: Write X=10
    L->>F: Replicate log entry
    F-->>L: Durable acknowledgement
    L-->>C: Success
```

Waiting can improve failover durability, but the exact guarantee depends on what acknowledgement means:

- Received in memory
- Written to local log
- Flushed to durable storage
- Committed by quorum
- Applied to queryable state

Do not call replication synchronous without defining the acknowledgement point.

## 6. Majority Quorum and Consensus

In a consensus-backed leader system, an update is committed after acceptance by a majority of the current voting configuration.

For `N = 5`, a majority is `3`.

Advantages:

- Any two majorities overlap.
- A minority cannot independently commit conflicting history.
- The system can tolerate some node failures.

New problems:

- Losing a majority stops progress.
- Membership changes require protocol support.
- Slow quorum members affect tail latency.
- Leader election and log repair are operationally significant.

## 7. Linearizable Reads Are Not Free

Even after writes use consensus, an arbitrary follower may be stale. A strong read needs evidence that no newer committed value exists.

Common techniques:

### Leader Reads

Route reads to the current leader.

Risk: a deposed leader may not yet know it lost authority.

### Read Index or Quorum Confirmation

The leader confirms it still has authority with a quorum before serving the read.

Cost: an additional coordination round.

### Leader Lease

The leader serves reads locally while a time-bounded lease is valid.

Risk: correctness depends on carefully bounded clock/lease assumptions.

### Follower Read at Required Version

The client carries a minimum log position; follower serves only after reaching it.

This can provide read-your-writes, but not necessarily a globally latest read unless the required position represents current global state.

## 8. Conditional Writes

Strong consistency becomes especially useful with atomic conditions:

```text
update stock
set quantity = quantity - 1
where product_id = 42 and quantity > 0
```

Only one operation can consume the final unit.

Equivalent primitives include:

- Compare-and-set (CAS)
- Compare-and-swap
- Conditional put
- Check-and-set version
- Unique constraints

The read and write must be one atomic server-side operation. A separate client read followed by write creates a race.

## 9. Example: Unique Username

Weak approach:

1. Check whether `@dev` is free.
2. Two regions both see no record.
3. Both create the username.

Strong approach:

- Store username as a unique key.
- Use a linearizable create-if-absent operation.
- One request succeeds; the other receives conflict.

The invariant is scoped to one username key, so global serialization of all registrations is unnecessary.

## 10. Example: Inventory Reservation

Requirements:

- Never reduce available stock below zero.
- Reservation expires after a timeout.
- Requests may retry.

Design:

```mermaid
flowchart LR
    API["Inventory API"] --> P[("Authoritative stock partition")]
    P --> R["Atomic conditional reservation"]
    R --> O["Reservation record with expiry"]
```

- Route one SKU to one authoritative partition.
- Atomically create reservation and decrement available quantity.
- Use an idempotency key so retry does not reserve twice.
- Expiry/release is another state transition, not a clock-only assumption on the client.

Strong consistency solves the stock race; idempotency solves duplicate requests.

## 11. Example: Authorization Revocation

If a user's access is revoked, a stale authorization cache may still permit an action.

Possible design:

- Critical write APIs check an authoritative policy version.
- Tokens contain a version or short expiry.
- Revocation increments the account's policy epoch.
- Cached permission data is rejected if its epoch is old.

Strong consistency should protect the revocation/epoch decision. Not every profile read needs the same cost.

## 12. Latency and Geography

Strong global consistency requires coordination across the replicas whose failures the system promises to survive.

Approximate critical path:

```text
client -> leader + leader -> quorum + durable processing -> response
```

Across regions, speed-of-light delay becomes unavoidable. Strategies include:

- One authoritative home region per data item
- Place leaders near the majority of writes
- Keep hard invariants local to one partition
- Separate strict command paths from stale read models
- Use asynchronous replicas for reports and search

No architecture can provide instant global communication.

## 13. Availability Trade-off

During a partition, a strongly consistent system must reject operations that cannot establish authority.

```text
majority side -> may continue
minority side -> reject or wait
```

This is not necessarily full downtime. It is intentional refusal of operations that could create split-brain state.

## 14. Throughput and Contention

Strong ordering can serialize hot operations.

Hot examples:

- One global counter
- One event seat map
- One popular inventory SKU
- One global sequence

Mitigations:

- Partition by independent ownership boundary
- Allocate ranges instead of one ID at a time
- Use escrow/reservation quotas per region when business rules allow
- Batch updates
- Replace exact global counters with mergeable approximations

Do not weaken correctness before checking whether the invariant can be decomposed.

## 15. Strong Consistency and Caching

A cache can violate latest-value reads if it contains old data.

Choices:

- Bypass cache for critical decisions.
- Update or invalidate cache after source commit.
- Version cache entries and validate against an authority.
- Use cache only for immutable or non-critical fields.
- Accept bounded staleness on display paths while commands use source of truth.

Deleting a cache entry after a write reduces stale time but does not create a formal linearizable read across all races by itself.

## 16. Strong Consistency and External Side Effects

A strongly committed database row does not atomically commit an email, payment-provider call, or message unless a larger protocol exists.

Use patterns such as:

- Transactional outbox for reliable event publication
- Idempotency key for payment provider
- Saga/compensation for multi-service workflows
- State machine recording pending, succeeded, and failed states

Do not claim end-to-end strong consistency merely because one database is strongly consistent.

## 17. Failover Risks

### Stale Promotion

A follower missing acknowledged writes is promoted.

Mitigation: quorum commit and promotion only from sufficiently current members.

### Split Brain

Old and new leaders both accept work.

Mitigation: majority election, epochs/terms, fencing tokens, and clients that reject stale authority.

### Ambiguous Timeout

Client times out after commit.

Mitigation: idempotency key and status lookup.

### Clock-Dependent Lease Error

Two owners believe a lease is valid.

Mitigation: conservative leases plus monotonic time and fencing tokens; avoid depending only on wall clocks.

## 18. When to Use It

Strong consistency is a good fit when stale or conflicting decisions can create:

- Financial loss
- Security violation
- Duplicate ownership
- Irreversible resource allocation
- Broken workflow invariant
- Hard-to-repair legal/audit inconsistency

## 19. When Not to Use It Everywhere

Global strong consistency may be unnecessary for:

- Product descriptions
- Social feeds
- Search results
- Analytics dashboards
- Approximate counts
- Derived recommendations

For these, bounded staleness, read-your-writes, or eventual consistency may deliver better availability and latency.

## 20. Common Misconceptions

### "Strong consistency means every replica is always identical"

No. Followers may lag; the system restricts which nodes can serve strong operations.

### "Synchronous replication to one node guarantees no data loss"

Not under every correlated failure or acknowledgement semantics. Define durability domain and commit rule.

### "A leader alone guarantees linearizability"

Not if stale leaders can continue serving after failover. Authority must be established and fenced.

### "Strong reads make writes exactly once"

No. Network timeouts still produce retries and duplicate requests.

### "Every financial read must hit the primary"

Authorization decisions need current state; reports can often use replicas with explicit lag.

## 21. Design Checklist

- Which invariant requires a single order?
- What is the scope: key, aggregate, partition, or transaction?
- Who is authorized to accept writes?
- What makes a write committed?
- Can an acknowledged write be lost during failover?
- How is stale leadership fenced?
- How are strong reads served?
- What happens without quorum?
- What is the cross-region latency budget?
- How are retries made idempotent?
- Do caches or derived views participate in critical decisions?
- How is the system tested under partitions and leader changes?

## 22. AWS Example Without Product Dependence

A reservation service could use a managed database operation that conditionally decrements one inventory record and stores an idempotency key. Multi-zone replication protects the committed state, while catalog pages use a cache. The AWS product is secondary; correctness comes from the atomic condition, commit policy, authoritative route, and retry behavior.

## 23. Interview Summary

- Strong consistency should be defined precisely, normally as linearizability.
- A completed write constrains later reads in real time.
- Leaders, quorums, consensus, conditional writes, and fencing commonly implement it.
- Strong reads require an authoritative path, not an arbitrary follower.
- The cost is coordination latency, contention, and reduced availability during partitions.
- Scope matters: per-key strength is not a multi-key transaction.
- Use it for hard invariants, while allowing weaker read models elsewhere.
- Idempotency remains required because timeouts make write outcomes uncertain.

## 24. Popular Interview Questions

### 1. What is strong consistency?

Expected answer points:

- Clarify linearizability.
- Operations appear atomic and respect real-time order.
- A later read cannot return a value older than a completed write.

### 2. How can a replicated system provide strong consistency?

Expected answer points:

- Use one authoritative leader or consensus group.
- Commit through a quorum and serve reads through a verified current authority.
- Fence stale leaders.

### 3. Can a follower serve strongly consistent reads?

Expected answer points:

- Yes only with a protocol proving sufficient freshness/current authority.
- Examples: required version, read index, lease, or synchronous applied position.
- An arbitrary asynchronous follower cannot.

### 4. What is the difference between strong consistency and serializability?

Expected answer points:

- Linearizability concerns real-time operation visibility.
- Serializability concerns concurrent transaction equivalence to serial order.
- Strict serializability combines them.

### 5. Why does strong consistency reduce availability?

Expected answer points:

- A partitioned node without leader/quorum authority must reject or wait.
- Accepting independently could create conflicting committed histories.

### 6. How would you reserve the last inventory item?

Expected answer points:

- One authoritative partition for the SKU.
- Atomic conditional decrement/reservation.
- Idempotency key and explicit reservation expiry.

### 7. Does synchronous replication guarantee linearizable reads?

Expected answer points:

- Not by itself.
- Read routing and stale-leader protection still matter.
- Define whether changes are received, durable, committed, or applied.

### 8. How do you handle a hot key that needs strong consistency?

Expected answer points:

- Partition independent ownership, allocate ranges/quotas, batch, or redesign invariant.
- One indivisible global invariant has a fundamental serialization limit.

### 9. Can a cache be used with strong consistency?

Expected answer points:

- Avoid stale cache for critical decisions.
- Use invalidation/version validation or bypass.
- Display paths may intentionally use weaker guarantees.

### 10. What happens when a strongly consistent write times out?

Expected answer points:

- Commit outcome may be unknown.
- Retry with same idempotency key or query operation status.
- Never assume timeout means rollback.

