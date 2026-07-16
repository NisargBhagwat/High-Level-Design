# Consistency Models

## 1. What a Consistency Model Is

A consistency model is a contract between a distributed data system and its clients. It defines which values a read may return and which operation orders are legal when data is copied or accessed concurrently.

Without an explicit model, statements such as "the data is consistent" are ambiguous.

A model answers questions such as:

- Must every user see the newest completed write?
- Can different users temporarily see different orders?
- Must causally related operations appear in order?
- Can a user read an older value after seeing a newer one?
- How stale may a replica be?
- Will replicas converge if writes stop?

## 2. The Problem Before Multiple Copies

With one storage process, operations have one local execution order. Replication and caching create multiple observable copies:

```mermaid
flowchart LR
    W["Writer"] --> L[("Leader")]
    L -. "Replication" .-> R1[("Replica 1")]
    L -. "Replication" .-> R2[("Replica 2")]
    A["Reader A"] --> R1
    B["Reader B"] --> R2
```

If propagation takes time, `Reader A` and `Reader B` can observe different states. A consistency model specifies whether that is allowed.

## 3. Consistency Versus Transaction Isolation

These concepts are related but not interchangeable.

- **Replica consistency model:** what ordering and visibility clients observe across copies and operations.
- **Transaction isolation:** how concurrent transactions interact and which anomalies they may observe.
- **ACID consistency:** whether a transaction moves data from one invariant-valid state to another.

Examples:

- A database may offer serializable transactions on one leader, while remote replicas are stale.
- A linearizable key-value store may atomically update one key but not provide multi-key serializable transactions.
- Snapshot isolation can give a transaction a stable past snapshot without guaranteeing the newest real-time value.

Always state both the replication/visibility guarantee and the transaction guarantee when both matter.

## 4. A Useful Strength Spectrum

Consistency models are not perfectly arranged in one universal line, but this simplified view helps:

```text
Stronger coordination                                      Weaker coordination

Linearizable -> Sequential -> Causal -> Session guarantees -> Eventual
      |              |           |              |                |
 latest in       one global   cause before   per-client       convergence
 real time       order        effect         guarantees       eventually
```

Some models are incomparable, and implementations vary. Treat the diagram as orientation, not a formal complete ordering.

## 5. Linearizability

Linearizability makes each operation appear to take effect atomically at some point between invocation and response, while respecting real-time order.

If write `W1` finishes before read `R1` starts, `R1` must see `W1` or a later write.

```mermaid
sequenceDiagram
    participant A as Client A
    participant S as Store
    participant B as Client B

    A->>S: Write X=5
    S-->>A: Success
    B->>S: Read X
    S-->>B: 5 or later, never older
```

### Solves

- Single authoritative latest value
- Compare-and-set and ownership decisions
- Unique allocation
- Strict inventory or balance reads

### Costs

- Leader or quorum coordination
- Higher latency
- Reduced availability when authority cannot be established
- Hot-key contention

Linearizability concerns individual operations. It does not automatically make a group of operations a serializable transaction.

## 6. Sequential Consistency

Sequential consistency requires all operations to appear in one total order that preserves each client's program order, but that total order need not respect real-time order across clients.

Example:

1. Client A writes `X=1` and then `X=2`.
2. Everyone must observe A's writes in that order.
3. Another client may temporarily observe an ordering that does not match wall-clock completion across independent clients.

Sequential consistency can be weaker than linearizability because a completed write need not immediately constrain a later operation from another client by real time.

## 7. Causal Consistency

Causal consistency preserves cause-and-effect relationships while allowing unrelated concurrent operations to appear in different orders.

```mermaid
sequenceDiagram
    participant A as User A
    participant S as Distributed store
    participant B as User B

    A->>S: Post: "Deployment complete"
    B->>S: Read post
    B->>S: Reply: "Congratulations"
    Note over S: Anyone seeing the reply must also be able to see the post
```

Causality can come from:

- A client reading a value before writing another
- Program order within one session
- Explicit dependencies
- Message/event ancestry

### Benefits

- Natural behavior for conversations and collaborative activity
- Less global coordination than linearizability
- Concurrent independent writes can proceed locally

### New Problems

- Dependency metadata must be tracked.
- Metadata can grow or require compression.
- Causality is not enough for uniqueness or strict global invariants.

## 8. Eventual Consistency

If no new updates occur and communication continues, all replicas eventually converge to an equivalent state.

Eventual consistency does not specify:

- How quickly convergence occurs
- Which intermediate values are visible
- Whether a user's own write is immediately visible
- How concurrent conflicts are resolved

Those require additional guarantees and implementation details.

Good fits include:

- Search indexes
- Feeds
- Analytics views
- DNS and cache propagation
- Some profile and catalog replicas

## 9. Strong Eventual Consistency

Strong eventual consistency generally adds the property that replicas which have received the same set of updates reach the same state, regardless of update arrival order.

CRDTs are a common mechanism:

- Operations or states are designed to merge deterministically.
- Duplicate and reordered delivery does not prevent convergence.
- Coordination can be reduced for mergeable domains.

This is not the same as strong consistency. "Strong eventual" still permits temporary divergence.

## 10. Read-Your-Writes Consistency

After a client successfully writes a value, that client will not read a version older than its write.

```text
Client writes version 42 -> later client reads must return version >= 42
```

Other clients may still see old data.

Implementation options:

- Route the client to the leader
- Keep the client on the same replica
- Carry a minimum-version/session token
- Wait until a chosen replica reaches the required version
- Temporarily read from the primary after writes

This often provides the user experience people expect without global linearizability.

## 11. Monotonic Read Consistency

Once a client has observed version `V`, later reads by that client do not return a version older than `V`.

Problem it solves:

```text
Page refresh 1: order is SHIPPED
Page refresh 2: order appears PROCESSING again
```

The second read may have reached a lagging replica. Version-aware routing or session state prevents the backwards movement.

Read-your-writes and monotonic reads are different:

- RYW protects the client's own writes.
- Monotonic reads protect all values already observed by the client.

## 12. Monotonic Write Consistency

Writes from one client are applied in the order that client issued them.

Example:

```text
W1: set status=PROCESSING
W2: set status=SHIPPED
```

The system must not apply `W2` and later overwrite it with `W1` because of path or delivery reordering.

Sequence numbers, ordered partitions, or one session coordinator can enforce this.

## 13. Writes-Follow-Reads Consistency

If a client reads version `V` and then writes based on it, the write is ordered after `V`.

This preserves the client's dependency:

```text
Read post P -> create reply R
R must not become visible where P is absent
```

Combined with other session guarantees, it can approximate causal consistency.

## 14. Consistent Prefix Reads

A reader sees a prefix of the valid operation sequence, not a state with causally later events but missing earlier ones.

Valid:

```text
Created -> Paid
```

Invalid:

```text
Shipped visible while Created and Paid are missing
```

The reader may be stale, but the history is not internally reordered or full of holes.

## 15. Bounded Staleness

Bounded staleness limits how old a read may be.

Bounds may be expressed as:

- Time: no more than 5 seconds behind
- Versions: no more than 100 updates behind
- Log position: replica must be at least LSN `X`

When a replica exceeds the bound, the system can:

- Wait for catch-up
- Route to a fresher replica
- Read from the leader
- Return an explicit unavailable response
- Serve stale data only if the endpoint permits it

This model is useful when the business can state an actual freshness budget.

## 16. Timeline Consistency

Some systems expose per-partition or per-key ordered histories rather than one global history.

For example:

- All updates for one order are ordered.
- Updates for different orders may be processed independently.

This scales better than imposing a global order and is often sufficient when business invariants are local to an aggregate.

## 17. Fork and Conflict-Aware Models

Disconnected or multi-writer systems may expose concurrent versions instead of silently selecting one.

Example:

```text
Version A: cart contains book
Version B: cart contains headphones
Merge: cart contains both
```

Version vectors or similar metadata can distinguish:

- One version causally follows another
- Two versions are concurrent and need merge/resolution

Exposing conflict is often safer than pretending there was one obvious latest value.

## 18. Client-Centric Versus Data-Centric Guarantees

### Data-Centric

Describe the global state observed by all clients:

- Linearizability
- Sequential consistency
- Causal consistency
- Eventual convergence

### Client-Centric

Describe one session's experience:

- Read-your-writes
- Monotonic reads
- Monotonic writes
- Writes-follow-reads

Client-centric guarantees can provide intuitive UX while avoiding the cost of global ordering.

## 19. Consistency Scope Matters

A guarantee may apply to:

- One key
- One partition
- One aggregate such as an order
- One database transaction
- One region
- The whole system

"Strongly consistent" is incomplete unless scope is named.

Example:

- Atomic compare-and-set per inventory item does not guarantee atomic reservation across 20 items.
- Ordered messages per customer do not create a global order across all customers.

## 20. Staleness, Conflicts, and Anomalies

Different weak models allow different surprises:

| Observation | Cause | Potential guarantee |
|---|---|---|
| Own update disappears on refresh | Replica lag | Read-your-writes |
| State moves backward | Replica switching | Monotonic reads |
| Reply appears before post | Missing causal ordering | Causal or consistent-prefix reads |
| Concurrent profile update is lost | Last-write-wins conflict resolution | Version checks or merge |
| Two clients acquire same logical resource | No linearizable conditional write | Strong consistency/consensus |
| Dashboard is 20 seconds old | Async projection lag | Bounded staleness and lag monitoring |

## 21. Mechanisms Used to Implement Guarantees

Common mechanisms include:

- Single leader and ordered log
- Majority quorums
- Consensus protocols
- Synchronous replication
- Logical/version clocks
- Session tokens
- Sticky routing
- Compare-and-set
- Conflict-free replicated data types
- Deterministic merge functions
- Read repair and anti-entropy
- Fencing terms or epochs

Mechanisms do not guarantee correctness by name alone. Their acknowledgement, failure, and recovery behavior must be specified.

## 22. Choosing a Consistency Model

Ask these questions:

1. What business invariant could be violated?
2. Is the invariant local to one key or spans multiple records?
3. Can concurrent updates be merged?
4. How stale may reads be?
5. Must the writer immediately see its update?
6. Must every user see one global order?
7. What should happen during a partition?
8. What latency budget is available?
9. Can the API expose pending or asynchronous state?
10. How will conflicts be detected and repaired?

## 23. Example: E-Commerce Consistency by Workflow

| Workflow | Suitable guarantee | Reason |
|---|---|---|
| Reserve last item | Linearizable conditional write | Prevent oversell |
| Show catalog description | Eventual or bounded staleness | Temporary stale text is acceptable |
| User sees edited address | Read-your-writes | Avoid confusing refresh behavior |
| Order status sequence | Per-order ordered/consistent prefix | Prevent impossible state order |
| Search for products | Eventual consistency | Search index updates asynchronously |
| Financial ledger transaction | Serializable transaction plus durable replication | Preserve money invariants |

## 24. Example: Social Application

- Post ownership change: strong consistency.
- Timeline fan-out: eventual consistency.
- User sees newly created post: read-your-writes.
- Reply appears after parent post: causal consistency.
- Like counter: strong eventual consistency or approximate aggregation.
- Unique handle claim: linearizable conditional write.

One application normally needs several models.

## 25. Failure and Recovery Questions

A useful consistency contract also explains:

- Whether acknowledged writes can be lost on failover
- Whether stale replicas can be promoted
- How split-brain writes are detected
- What a timeout means
- Whether clients receive versions
- How long tombstones/conflict metadata are retained
- How repair handles a node offline longer than retention

Normal-path terminology without recovery semantics is not enough.

## 26. Common Misconceptions

### "Strong consistency means ACID"

No. Strong replica visibility and multi-operation transactional guarantees are separate dimensions.

### "Eventual consistency means no guarantees"

No. It guarantees eventual convergence under stated conditions; additional session, causal, or merge guarantees may also apply.

### "Read-your-writes means everyone sees the write"

No. It is normally a per-client/session guarantee.

### "Last-write-wins finds the true latest write"

Not necessarily. Clock skew and concurrent writes make "latest" ambiguous; it is a deterministic selection policy, not intent preservation.

### "A quorum always gives strong consistency"

No. Overlap, versioning, membership, sloppy quorum, and read/write protocol details determine the guarantee.

### "Serializability implies linearizability"

Not automatically. Serializability constrains transaction order; strict serializability additionally respects real-time order.

## 27. Design Guidelines

- Use the weakest model that still protects business invariants and user expectations.
- State guarantees per workflow, key, partition, and region.
- Do not use stale replicas for authorization or irreversible decisions unless explicitly safe.
- Return versions or ETags when clients update shared data.
- Make asynchronous state visible as pending rather than pretending it is complete.
- Monitor replication and projection lag against business freshness budgets.
- Test replica switching, failover, duplicate delivery, reordering, and partitions.
- Document how conflicts converge and who handles cases that cannot merge automatically.

## 28. AWS Example Without Product Dependence

An application may use an authoritative relational database for order transitions, asynchronous read replicas for reports, a search service for eventually consistent discovery, and session tokens so a customer sees their own profile update. AWS services can implement these roles, but the consistency contracts come from architecture and configuration.

## 29. Interview Summary

- A consistency model defines legal observations and operation orders in a concurrent distributed system.
- Linearizability respects real-time completion and provides a latest-value abstraction.
- Sequential consistency provides one order but need not respect cross-client real time.
- Causal consistency preserves cause before effect.
- Eventual consistency guarantees convergence when updates stop and communication succeeds.
- Session guarantees improve one client's experience without global coordination.
- Bounded staleness makes freshness measurable.
- Consistency scope and transaction isolation must be stated separately.
- Different workflows in one system should use different guarantees when appropriate.

## 30. Popular Interview Questions

### 1. What is a consistency model?

Expected answer points:

- A contract defining legal read results and operation order.
- Necessary because replicas and concurrent clients can observe different states.
- Name scope and failure assumptions.

### 2. Compare linearizability and sequential consistency.

Expected answer points:

- Both provide a single operation order.
- Linearizability respects real-time precedence.
- Sequential consistency preserves per-client order but can violate cross-client real-time expectations.

### 3. What is causal consistency?

Expected answer points:

- Cause is observed before effect.
- Concurrent unrelated operations may appear in different orders.
- Useful for conversations, collaboration, and dependency chains.

### 4. What does eventual consistency guarantee?

Expected answer points:

- Replicas converge if updates stop and communication/repair succeeds.
- It does not define convergence time or intermediate reads.
- Conflict-resolution semantics must be specified.

### 5. What are session guarantees?

Expected answer points:

- Read-your-writes, monotonic reads/writes, and writes-follow-reads.
- Apply to one client/session.
- Can be implemented with routing or version tokens.

### 6. What is bounded staleness?

Expected answer points:

- Read may be old only within a time/version/log-position limit.
- System must wait, reroute, fail, or explicitly relax behavior when bound is exceeded.

### 7. Is strong consistency the same as serializability?

Expected answer points:

- No; linearizability concerns real-time visibility of operations.
- Serializability concerns equivalence to serial transaction execution.
- Strict serializability combines both aspects.

### 8. How do you provide read-your-writes with replicas?

Expected answer points:

- Route to leader, use sticky replica, or carry minimum-version token.
- Wait/reroute if selected replica has not caught up.

### 9. What is monotonic read consistency?

Expected answer points:

- A client never moves backward to a version older than one already observed.
- Prevents regression when requests switch between lagging replicas.

### 10. How would you choose consistency for an e-commerce system?

Expected answer points:

- Strict conditional updates for stock/payment invariants.
- eventual or bounded-stale catalog/search views.
- RYW for user updates and ordered status per order.

### 11. What is strong eventual consistency?

Expected answer points:

- Replicas with the same updates converge to the same state regardless of delivery order.
- Often implemented with CRDT properties.
- Still allows temporary divergence and is not linearizability.

### 12. Why is last-write-wins risky?

Expected answer points:

- Concurrent intent may be discarded.
- Physical clocks can be skewed.
- Prefer version checks, domain merge, or explicit conflict handling when data matters.

