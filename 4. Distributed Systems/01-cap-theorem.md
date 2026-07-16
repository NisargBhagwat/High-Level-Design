# CAP Theorem

## 1. Why CAP Exists

A distributed data system keeps state on multiple nodes. Nodes communicate over a network, and that network can delay or lose messages.

Before distribution, one database process can decide the order of operations locally. After distribution, two healthy nodes may be unable to determine whether the other node is down or merely unreachable.

CAP gives a precise way to reason about one important question:

> When a network partition prevents nodes from communicating, should the system reject some operations to preserve one-copy correctness, or continue serving operations that may temporarily disagree?

CAP does not say that distributed systems can have only two desirable properties at all times. It describes the forced choice **during a network partition**.

## 2. The Three Properties

CAP stands for:

- **Consistency (C):** every successful read observes the latest successful write, or an error. In CAP, consistency is normally interpreted as linearizability.
- **Availability (A):** every request received by a non-failing node eventually receives a non-error response, although the response may not contain the newest data.
- **Partition tolerance (P):** the system continues operating according to its chosen guarantees even when messages between groups of nodes are lost or delayed indefinitely.

These are formal meanings. They are stricter than everyday uses of words such as consistent and available.

## 3. What Is a Network Partition?

A partition occurs when some nodes cannot communicate reliably with other nodes.

```mermaid
flowchart LR
    C1["Clients in region A"] --> N1[("Replica A")]
    C2["Clients in region B"] --> N2[("Replica B")]
    N1 -. "Network partition: messages blocked" .-> N2
```

Possible causes include:

- Network switch or router failure
- Firewall or routing misconfiguration
- Broken cross-region link
- Severe packet loss
- Long network pauses that exceed timeouts
- A node pause that looks like communication failure

A node cannot perfectly distinguish a crashed peer from a slow or unreachable peer. This uncertainty is central to distributed systems.

## 4. Why the Choice Is Unavoidable

Assume replicas `A` and `B` cannot communicate.

1. A client writes `balance = 500` to `A`.
2. Another client reads the balance from `B`.
3. `B` cannot learn whether `A` accepted a newer write.

Replica `B` has two broad choices:

- Refuse or delay the read until it can establish the current value. This favors **consistency** but sacrifices CAP availability.
- Return its local value. This favors **availability** but may sacrifice consistency.

No algorithm can make `B` know information that the partition prevents it from receiving.

## 5. CP Systems During a Partition

A **CP** design preserves linearizable behavior and tolerates partitions by making some operations unavailable.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Minority partition
    participant Q as Quorum partition

    C->>M: Write X=2
    M-->>C: Reject or timeout: no quorum
    C->>Q: Write X=2
    Q-->>C: Success after quorum
```

Common behavior:

- Only the side containing a leader or majority quorum accepts writes.
- A minority partition rejects writes.
- Reads requiring the newest value may also be rejected on the minority side.
- The system may remain available from the majority side.

Good use cases include:

- Account balances
- Unique username allocation
- Lease ownership
- Inventory reservation where overselling is unacceptable
- Configuration and metadata requiring a single authoritative order

### Benefits

- No successful operation violates the selected linearizable contract.
- Conflicting writes are prevented rather than repaired later.
- Invariants are easier to enforce centrally.

### Costs and New Problems

- Some users receive errors or timeouts during a partition.
- Cross-region quorum coordination increases latency.
- Losing a majority can stop writes even when some nodes remain healthy.
- Leader election and quorum management add operational complexity.

## 6. AP Systems During a Partition

An **AP** design keeps non-failing nodes responsive during a partition, allowing replicas to diverge temporarily.

```mermaid
sequenceDiagram
    participant C1 as Client A
    participant A as Replica A
    participant B as Replica B
    participant C2 as Client B

    C1->>A: Set profile_name="Nia"
    A-->>C1: Success
    C2->>B: Set profile_name="Neha"
    B-->>C2: Success
    Note over A,B: Partition heals
    A-->>B: Send missing versions
    B-->>A: Send missing versions
    Note over A,B: Resolve or merge conflict
```

Good use cases may include:

- Social reactions and counters
- Shopping-cart additions with merge semantics
- Telemetry ingestion
- Some user preferences
- Feeds that tolerate temporary staleness

### Benefits

- Requests can continue in multiple partitions.
- Local-region latency can remain low.
- The design tolerates disconnected or intermittently connected clients.

### Costs and New Problems

- Reads may be stale.
- Concurrent writes can conflict.
- Conflict resolution may discard, merge, or duplicate data.
- The application must define convergence semantics.
- Acknowledged writes are not automatically globally ordered.

## 7. What About CA?

A system can provide consistency and availability while communication is reliable. A single-node database is a simple example because no inter-node partition exists inside that system.

For a genuinely distributed system, a partition can occur. At that moment it cannot guarantee both CAP consistency and CAP availability for every affected operation.

Therefore, calling a distributed production system permanently "CA" hides the failure case CAP asks us to analyze.

## 8. CAP Is About Behavior, Not Product Labels

It is common to label an entire database CP or AP, but real systems are more nuanced:

- Strong writes may require quorum while stale reads remain available.
- One table may use strict consistency while another uses eventual consistency.
- The same database may expose tunable consistency per request.
- A leader region may be CP for writes but replicas may provide AP-style stale reads.
- Timeouts and configuration determine observed behavior.

State the behavior of the **specific operation** under failure instead of relying on a product label.

## 9. CAP Consistency Is Linearizability

CAP consistency does not mean:

- Database constraints are valid
- Data is normalized
- A multi-row transaction is isolated
- All replicas eventually converge

It generally means operations appear to occur atomically in a single real-time-respecting order.

If write `W` completes before read `R` begins, `R` must observe `W` or a later write.

```text
W completes -----> R starts -----> R must not return an older value
```

This is a replication-level visibility guarantee. Transaction isolation is related but separate.

## 10. Availability Has a Strict Meaning

CAP availability means every request to a non-failing node eventually gets a successful response.

The following violate strict CAP availability:

- Returning an error because quorum is unavailable
- Waiting forever for another partition
- Refusing a write on a healthy minority replica

Operational availability metrics such as 99.99% uptime are useful, but they are not the formal CAP definition.

## 11. Partition Tolerance Is Usually Mandatory

Architects sometimes say, "We choose CA because partitions are rare." This is unsafe for a multi-node system.

Partition tolerance is not a feature that removes partitions. It means the design has defined behavior when partitions occur.

The real choice is usually:

```text
During P: preserve C or preserve A for this operation?
```

## 12. Real-World Example: Inventory Reservation

Assume only one unit is left and two regions become disconnected.

### CP Choice

- Only the region with quorum can reserve the item.
- The other region rejects or delays checkout.
- Overselling is prevented.
- Some customers cannot complete the order.

### AP Choice

- Both regions accept the order locally.
- The service remains available.
- When replication catches up, two orders exist for one unit.
- The business needs compensation: back-order, cancellation, or alternative fulfillment.

Neither choice is universally correct. The business cost of unavailability must be compared with the cost of conflict.

## 13. Real-World Example: Social Feed Likes

For a like counter:

- Temporary count differences are often acceptable.
- Each region can accept an increment.
- A mergeable counter or event log can converge later.
- Exact display order is less important than accepting the interaction.

An AP-oriented choice may be reasonable here, while account ownership in the same application may remain CP.

## 14. Hybrid Designs

Many systems separate operations by invariant:

| Operation | Likely priority during partition | Reason |
|---|---|---|
| Reserve the last seat | Consistency | Duplicate reservation violates an invariant |
| Display product description | Availability | Slightly stale text is acceptable |
| Change account email | Consistency | Security-sensitive identity state |
| Record analytics event | Availability | Events can reconcile later |
| Show approximate reaction count | Availability | Temporary staleness is tolerable |

The most mature answer is rarely "the whole application is CP." It is a consistency decision per workflow.

## 15. Failure Detection and Timeouts

A timeout does not prove that an operation failed.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant R as Replica quorum

    C->>L: Write order
    L->>R: Replicate
    R-->>L: Acknowledge
    L--xC: Success response lost
    Note over C: Client sees timeout; write may be committed
```

This creates an **indeterminate outcome**. Retrying without idempotency can duplicate the operation. CAP analysis therefore connects directly to retry safety and deduplication.

## 16. Common Misconceptions

### "CAP says pick any two"

Misleading. When there is no partition, systems can often provide both consistency and availability. During a partition, the forced choice is C versus A.

### "NoSQL is AP and SQL is CP"

False. Behavior depends on replication, quorum, transaction, and request configuration, not the query language.

### "Eventual consistency means data will always be wrong"

False. It means replicas converge when updates stop and communication succeeds, subject to the system's model.

### "CP means the whole system goes down"

Not necessarily. The majority side can remain available; only operations without sufficient authority are rejected.

### "AP means no consistency"

False. AP systems still use versioning, causal rules, merge functions, CRDTs, or deterministic conflict resolution.

### "Replication automatically improves CAP availability"

Replication provides choices. Synchronous quorum may reduce write availability, while local asynchronous writes may increase availability but allow divergence.

## 17. How to Apply CAP in an Interview

Use this sequence:

1. Identify data copied across failure domains.
2. Name the network-partition scenario.
3. Identify business invariants for each critical operation.
4. Decide whether stale or conflicting results are acceptable.
5. State what the losing side does: reject, wait, serve stale data, or accept divergent writes.
6. Explain reconciliation or recovery after the partition heals.
7. Add idempotency for indeterminate outcomes and retries.
8. Discuss normal-operation latency separately using PACELC.

## 18. Design Checklist

- Which operations require linearizability?
- Which operations can tolerate stale reads?
- Can concurrent writes be merged automatically?
- What happens in the minority partition?
- How does the client distinguish rejected, timed-out, and accepted work?
- What data could be lost during failover?
- How are conflicts detected and resolved?
- What is the quorum size and failure tolerance?
- Are consistency requirements different by endpoint?
- How will partitions and replication lag be tested?

## 19. AWS Example Without Product Dependence

A multi-region application might use a globally replicated database. Account ownership writes may be routed through one authoritative region or quorum, while catalog reads use local replicas that may be stale. AWS managed databases provide implementations of these patterns, but the design must still state write authority, acknowledgement rules, failure behavior, and conflict handling.

The architectural guarantee matters more than the service name.

## 20. Interview Summary

- CAP applies when a distributed system experiences a network partition.
- Under partition, a system cannot guarantee both linearizability and a successful response from every non-failing node.
- CP rejects or delays some operations to preserve consistency.
- AP serves operations but may return stale data or accept conflicts.
- Partition tolerance is normally unavoidable in multi-node systems.
- Decisions should be made per operation and invariant, not only per database product.
- CAP does not describe normal-operation latency; PACELC extends that discussion.
- Timeouts create uncertain outcomes, so idempotency and retry design remain essential.

## 21. Popular Interview Questions

### 1. Explain the CAP theorem.

Expected answer points:

- Define C as linearizability, A as successful response from every non-failing node, and P as operation despite lost communication.
- Explain that the C-versus-A choice is forced during a partition.
- Give a concrete two-replica example.

### 2. Why is "pick any two" misleading?

Expected answer points:

- The theorem focuses on partitioned execution.
- Without a partition, consistency and availability may coexist.
- Partition tolerance cannot simply be ignored in a real distributed deployment.

### 3. What does a CP system do during a partition?

Expected answer points:

- Preserves a single authoritative order.
- Usually allows only a leader or quorum side to proceed.
- Rejects or delays operations on the side lacking authority.

### 4. What does an AP system do during a partition?

Expected answer points:

- Continues serving non-failing partitions.
- May expose stale data or accept concurrent writes.
- Requires convergence and conflict-resolution behavior.

### 5. Is a relational database always CP?

Expected answer points:

- No; SQL does not determine distributed failure semantics.
- Replication topology, acknowledgement policy, reads, and failover configuration determine behavior.

### 6. Can a system be both CP and AP?

Expected answer points:

- Different operations or data sets can choose different behavior.
- One endpoint may require quorum while another serves stale local reads.
- A single operation cannot guarantee both formal properties in the same partition scenario.

### 7. Is eventual consistency the same as AP?

Expected answer points:

- No; eventual consistency is a convergence model.
- AP describes response behavior during partition.
- The concepts often appear together but are not equivalent.

### 8. How would you apply CAP to inventory?

Expected answer points:

- Define whether overselling is allowed.
- Choose quorum/leader rejection for strict stock or accept locally with compensation.
- Explain latency, availability, and recovery trade-offs.

### 9. Does replication guarantee high availability?

Expected answer points:

- No; quorum rules and failover can still reject operations.
- Replication adds copies but also consistency and promotion decisions.
- Placement and independent failure domains matter.

### 10. What happens after an AP partition heals?

Expected answer points:

- Replicas exchange missing updates.
- Conflicts are detected using versions or causal metadata.
- Values are merged, selected, or compensated according to domain rules.

### 11. How is CAP consistency different from ACID consistency?

Expected answer points:

- CAP C is normally linearizable visibility across replicas.
- ACID consistency means transactions preserve application/database invariants.
- They solve related but different correctness problems.

### 12. What does a timeout mean in a distributed write?

Expected answer points:

- Outcome may be unknown; the write could have committed.
- Blind retry can duplicate effects.
- Use idempotency keys, status lookup, and safe retry policy.
