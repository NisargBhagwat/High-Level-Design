# Distributed Locks

## 1. What a Distributed Lock Is

A distributed lock coordinates processes on different machines so that only one valid owner at a time performs a protected operation for a resource.

Examples:

- Only one worker generates a monthly statement for an account.
- Only one instance rebuilds a tenant's search index.
- One scheduler runs a singleton maintenance task.
- One coordinator modifies shared infrastructure metadata.

A distributed lock is not merely a shared boolean. It needs ownership, atomic acquisition, failure recovery, expiry/lease rules, and protection from stale owners.

## 2. The Problem Before a Lock

This pattern is unsafe:

```text
if lock does not exist:
    create lock
    perform work
```

Two workers can both read "does not exist" before either creates it.

```mermaid
sequenceDiagram
    participant A as Worker A
    participant S as Lock store
    participant B as Worker B

    A->>S: Does lock exist?
    B->>S: Does lock exist?
    S-->>A: No
    S-->>B: No
    A->>S: Create lock
    B->>S: Create lock
    Note over A,B: Both believe they own it
```

Acquisition must be one atomic operation such as create-if-absent or compare-and-set.

## 3. Local Mutex Versus Distributed Lock

- **Local mutex:** coordinates threads/processes sharing one runtime or host.
- **Distributed lock:** coordinates independent processes through a remote authority.

A local mutex cannot prevent another application instance from performing the same work.

Distributed locks are slower and fail in more ways because they depend on network communication and external state.

## 4. Core Lock Properties

### Mutual Exclusion

At most one valid owner performs the protected operation at a time.

### Liveness / Deadlock Freedom

If the owner fails, another owner can eventually acquire.

### Ownership-Safe Release

Only the process that owns the current lock can release it.

### Bounded Ownership

Leases expire so crashed owners do not block forever.

### Fencing

Protected resources reject operations from stale owners after authority changes.

Many simple implementations provide only some of these properties.

## 5. Atomic Acquisition

A lock record often contains:

```json
{
  "resource": "statement:account-42",
  "owner": "worker-7/request-a8c",
  "fencingToken": 1842,
  "expiresAt": "..."
}
```

Acquisition must atomically mean:

```text
create only if no unexpired/current lock exists
```

The lock store must offer a sufficiently strong conditional-write guarantee.

## 6. Safe Release With Ownership Token

This is unsafe:

```text
DELETE lock_key
```

Scenario:

1. Worker A acquires lock with short TTL.
2. A pauses.
3. Lock expires; B acquires it.
4. A resumes and deletes the key.
5. B's valid lock is removed.

Safe release atomically checks owner identity:

```text
delete lock only if current owner_token == my owner_token
```

In Redis-like systems this check-and-delete is performed atomically through a server-side script/transaction primitive, not separate `GET` and `DELETE` calls.

## 7. Lease and TTL

A lease is a lock valid for a limited duration.

Benefits:

- Crashed owners do not block forever.
- Lock store can reclaim abandoned state.

New problems:

- Work may outlast the TTL.
- Long process pauses can expire ownership silently.
- Renewal response can be lost.
- Clocks and network delays affect timing assumptions.

Lease duration should exceed expected operation time with margin, or the owner must renew while it remains healthy.

## 8. Lease Renewal

The owner periodically renews before expiry using an atomic owner check.

```mermaid
sequenceDiagram
    participant W as Worker
    participant L as Lock service

    W->>L: Acquire(resource, owner=A)
    L-->>W: token=51, lease=30s
    loop Before expiry
        W->>L: Renew if owner=A and token=51
        L-->>W: Extended
    end
    Note over W: Renewal fails or times out
    W->>W: Stop protected work safely
```

If renewal is uncertain, the worker must assume it may have lost ownership. It should not continue issuing unprotected side effects.

## 9. Why TTL Alone Is Insufficient

Suppose A acquires a 10-second lock, then pauses for 20 seconds. B acquires after expiry. A resumes and writes to shared storage.

Both workers can execute even though the lock service correctly expired A.

The lock controls permission belief; it cannot physically stop a paused process.

This is the stale-owner problem.

## 10. Fencing Tokens

Each successful acquisition returns a monotonically increasing token.

```mermaid
sequenceDiagram
    participant A as Worker A
    participant L as Lock service
    participant B as Worker B
    participant S as Protected storage

    A->>L: Acquire
    L-->>A: token 71
    Note over A: Long pause; lease expires
    B->>L: Acquire
    L-->>B: token 72
    B->>S: Write with token 72
    S-->>B: Accept; highest=72
    A->>S: Late write with token 71
    S-->>A: Reject stale token
```

The protected resource stores the highest token observed and rejects lower tokens.

Fencing is stronger than relying on the old owner to notice expiry.

## 11. Requirements for Fencing

- Tokens are monotonically increasing for the lock/resource.
- The protected resource receives the token with each operation.
- Token comparison/update is atomic with the protected write.
- Every relevant write path enforces it.
- Token wraparound/reset is impossible or handled safely.

If the external API cannot validate fencing, make the operation idempotent and minimize the consequences of overlap. The lock alone cannot guarantee strict exclusion of stale work.

## 12. Lock Using a Relational Database

Possible mechanisms:

- Unique row insertion for ownership
- Conditional `UPDATE` with owner/version/expiry
- Row lock inside a short transaction
- Database advisory lock

Example conceptual acquisition:

```sql
INSERT INTO distributed_locks(resource_id, owner_id, expires_at)
VALUES ('tenant:42', 'worker:a8c', CURRENT_TIMESTAMP + INTERVAL '30 seconds')
ON CONFLICT DO NOTHING;
```

Real lease takeover requires an atomic conditional update that confirms expiry and increments fencing version.

### Advantages

- Reuses authoritative transaction engine.
- Constraints and conditional updates are well understood.
- Lock can sometimes be atomic with protected database data.

### Disadvantages

- Long transactions hold connections/locks.
- Database becomes coordination bottleneck.
- Lease timestamps and failover need careful semantics.
- Advisory lock may be connection-scoped and lost on reconnect.

## 13. Lock Using a Consensus-Backed Coordinator

A coordination service can provide:

- Atomic create-if-absent
- Ephemeral nodes or leases
- Ordered revisions/fencing tokens
- Watch notifications
- Strong consistency

Advantages:

- Designed for coordination and failover.
- Clear authority and version ordering.

Disadvantages:

- Additional critical dependency.
- Majority loss stops lock progress.
- Session expiration and watches require careful client behavior.
- It should hold metadata, not large application data.

## 14. Lock Using Redis-Like Storage

A common single-instance pattern is:

```text
SET resource unique_owner_token NX PX lease_ms
```

Release atomically checks the token before deletion.

This can be appropriate for best-effort coordination where occasional overlap is tolerable or downstream operations are idempotent.

Important caveats:

- Asynchronous failover can promote a replica that never received the lock.
- Process pauses can outlive TTL.
- Release must verify ownership.
- Strong correctness requires fencing at the resource.
- The chosen deployment's replication/failover semantics matter more than the command syntax.

Do not claim a Redis lock gives absolute mutual exclusion for irreversible effects without explaining these failure modes.

## 15. Multi-Node Lock Algorithms

Some algorithms acquire time-bounded locks from a majority of independent lock nodes and account for elapsed acquisition time.

Their safety depends on assumptions about:

- Node independence
- Bounded clock drift
- Timing and lease duration
- Network behavior
- Client pauses

For high-stakes invariants, prefer a consensus-backed authority and fencing or enforce the invariant directly in the authoritative datastore.

The correct interview answer focuses on required guarantees rather than defending a lock brand or algorithm by name.

## 16. Lock Granularity

Examples:

```text
global
tenant:42
account:88
order:123
product:9
```

Coarse locks:

- Simpler
- More contention
- Lower throughput

Fine-grained locks:

- Better concurrency
- More lock records
- More complex multi-resource ordering
- Greater deadlock risk

Choose the smallest independent business aggregate that preserves the invariant.

## 17. Deadlock

Two workflows acquire locks in different order:

```text
Worker A: locks account 1, waits for account 2
Worker B: locks account 2, waits for account 1
```

Mitigations:

- Acquire resources in a global deterministic order.
- Use timeouts and bounded retries.
- Avoid holding locks across network calls.
- Lock one aggregate at a time.
- Use transactional or optimistic alternatives.

Lease expiry eventually breaks waiting but does not make the operation semantically safe.

## 18. Fairness and Starvation

A basic lock usually does not guarantee first-come-first-served acquisition. Fast retrying workers may repeatedly win.

Fair lock approaches use:

- Ordered wait queue
- Sequence/revision numbers
- Notification to next waiter
- Randomized backoff

Fairness increases state and coordination cost. Require it only if starvation is a real business problem.

## 19. The Lock Convoy and Herd Problem

When a lock releases, many waiting clients retry simultaneously.

Effects:

- Spike on lock service
- Spike on protected database
- Repeated failed acquisitions
- Increased tail latency

Mitigate with:

- Jittered backoff
- Queueing one successor
- Request coalescing
- Per-resource rate limits
- Avoiding hot global locks

## 20. Optimistic Concurrency Instead of Locking

Often a version check is simpler:

```sql
UPDATE documents
SET body = :new_body, version = version + 1
WHERE id = :id AND version = :expected_version;
```

If zero rows update, reload and retry/merge.

Advantages:

- No abandoned lock
- High concurrency when conflicts are rare
- Database enforces atomic compare-and-set

Disadvantages:

- Work may be repeated.
- High contention causes retries.
- External side effects must wait until successful commit.

Use optimistic concurrency for data updates; use locks when exclusive access to a non-transactional operation is truly needed.

## 21. Queue or Partition Ownership Instead of Locking

Route all commands for a key to one ordered queue partition or actor:

```text
hash(account_id) -> one consumer/owner at a time
```

Advantages:

- Natural per-key serialization
- Backpressure and ordering
- Less acquisition contention

New problems:

- Consumer rebalancing can duplicate in-flight work.
- Hot keys still bottleneck.
- Idempotency remains required.

## 22. Database Invariant Instead of Locking

If the goal is "stock must not go below zero," enforce it with an atomic conditional database write. A distributed lock around a separate read and write is often weaker and slower.

Prefer direct invariant enforcement:

- Unique constraint
- Conditional update
- Serializable transaction
- Compare-and-set
- Escrow/quota allocation

Locks coordinate actors; constraints protect state.

## 23. Example: Monthly Invoice Generation

Requirements:

- One invoice per account and billing period.
- Workers may crash and retry.

Robust design:

1. Use unique key `(account_id, billing_period)` in invoice table.
2. Worker performs idempotent create-or-load.
3. Lock may reduce duplicate expensive calculation but is not the correctness boundary.
4. External email uses idempotency key based on invoice ID.

The uniqueness constraint handles correctness even if two workers overlap.

## 24. Example: Search Reindex

Requirements:

- Avoid two expensive full reindexes for one tenant.
- If a worker dies, another resumes.

Design:

- Acquire tenant-scoped lease with fencing token.
- Build into versioned target index.
- Periodically checkpoint progress and renew.
- Abort if authority is lost.
- Final alias swap uses compare-and-set/fencing token.
- Old worker cannot swap alias after new worker finishes.

## 25. Failure Scenarios

### Owner Crashes

Lease expires; another worker retries. Work must be restartable/idempotent.

### Owner Pauses Beyond TTL

New owner starts. Fencing rejects old owner's late writes.

### Release Response Is Lost

Owner does not know whether lock was released. It should stop work and avoid unsafe reacquisition assumptions.

### Lock Store Fails Over

New primary may not contain asynchronously replicated lock state. Define whether this risk is acceptable or use stronger coordinator semantics.

### Protected Resource Ignores Token

Fencing provides no safety. Every side-effecting path must enforce token/version or be idempotent.

## 26. Observability

Track:

- Acquisition success/failure/latency
- Wait duration and retry count
- Lease renewals and failures
- Expired locks
- Ownership duration
- Fencing rejections
- Lock contention by resource
- Number of waiters
- Election/lock-service availability
- Duplicate business effects despite locking

Alert on long-held locks, renewal uncertainty, and hot lock keys.

## 27. Common Misconceptions

### "SET NX is the complete distributed lock"

It is atomic acquisition, but safe release, lease expiry, failover, stale owners, and fencing still matter.

### "TTL prevents two workers from running"

TTL allows recovery but can cause overlap when old work continues.

### "A distributed lock gives exactly-once processing"

No. Crashes during handoff can repeat work; idempotency is still required.

### "Longer TTL is always safer"

It reduces premature expiry but increases recovery time after crash.

### "Locks are the best way to enforce data constraints"

Direct atomic constraints/conditional updates are usually stronger when the invariant lives in one database.

## 28. Design Checklist

- Can the invariant be enforced without a lock?
- What is the lock scope/granularity?
- Is acquisition atomic?
- Is the owner token unique?
- Can only the owner release/renew?
- What is lease duration and renewal policy?
- What happens after a long process pause?
- Is there a monotonically increasing fencing token?
- Does the protected resource enforce fencing?
- Is the operation idempotent after retry/handoff?
- How are deadlock, starvation, and contention handled?
- What are the lock store's failover guarantees?

## 29. AWS Example Without Product Dependence

A singleton worker may acquire a conditional lease record in a strongly consistent managed store and increment a fencing version. Updates to the protected database include that version. For invoice generation, a database unique constraint remains the final correctness boundary. AWS provides possible components, but the lock protocol must still handle stale owners and duplicate work.

## 30. Interview Summary

- Distributed locks coordinate exclusive work across processes.
- Acquisition and owner-checked release must be atomic.
- Leases recover from crashed owners but create stale-owner overlap risk.
- Fencing tokens let protected resources reject late writes from former owners.
- TTL or leader belief alone cannot stop paused processes.
- Direct constraints, compare-and-set, queues, or optimistic concurrency are often better.
- Locks do not guarantee exactly-once effects; work must remain idempotent.
- Granularity, contention, deadlock, fairness, and failover semantics must be designed.

## 31. Popular Interview Questions

### 1. What is a distributed lock?

Expected answer points:

- Coordinates exclusive ownership across machines.
- Requires atomic acquire, ownership-safe release, failure recovery, and stale-owner handling.

### 2. Why is check-then-set unsafe?

Expected answer points:

- Two clients can observe absence concurrently.
- Use one atomic create-if-absent/compare-and-set operation.

### 3. Why must release check the owner token?

Expected answer points:

- Old owner's TTL may expire and a new owner may acquire.
- Blind delete could remove the new owner's lock.

### 4. Why do locks use TTL or leases?

Expected answer points:

- Recover after owner crash.
- TTL introduces premature-expiry/overlap risk.
- Renewal and bounded work are needed.

### 5. What is a fencing token?

Expected answer points:

- Monotonically increasing token per acquisition.
- Protected resource remembers highest and rejects stale lower tokens.
- Solves late work from paused former owners.

### 6. Is a Redis lock always safe?

Expected answer points:

- Depends on deployment, replication/failover, lease and failure assumptions.
- Need unique owner, atomic release, and fencing/idempotent effects.
- Use stronger coordination for hard invariants.

### 7. Distributed lock versus optimistic concurrency?

Expected answer points:

- Lock prevents/limits concurrent attempts.
- Optimistic version check allows attempts and rejects conflicts at commit.
- Optimistic is simpler when contention is low and work can retry.

### 8. How do you prevent deadlock?

Expected answer points:

- Global lock ordering, short hold times, timeouts, fewer multi-lock operations.
- Prefer one aggregate transaction when possible.

### 9. Does a distributed lock provide exactly-once job execution?

Expected answer points:

- No; crash/handoff can repeat or overlap.
- Make business operation idempotent and enforce unique execution ID.

### 10. When should you avoid a distributed lock?

Expected answer points:

- When a unique constraint, conditional update, queue partition, or commutative operation solves the invariant.
- Locks add latency and failure modes.

