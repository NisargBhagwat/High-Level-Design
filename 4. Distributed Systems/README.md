# Distributed Systems

A distributed system contains independent processes that communicate over a network and cooperate to provide one service. Distribution improves capacity, availability, fault isolation, and geographic reach, but it removes assumptions that are easy to make inside one process:

- Messages can be delayed, duplicated, reordered, or lost.
- A node can pause or fail midway through an operation.
- A timeout cannot prove whether work succeeded.
- Replicas can temporarily disagree.
- Physical clocks do not provide a perfect global order.
- Multiple nodes may believe they hold authority.

This module builds a practical model for handling those uncertainties. It starts with consistency choices, then covers coordination and consensus, and finishes with safe duplicate and retry handling.

The documents are cloud-neutral. AWS appears only as an implementation example where useful.

## Learning Path

### 1. Consistency and Partition Trade-offs

1. [CAP Theorem](./01-cap-theorem.md)
2. [PACELC Theorem](./02-pacelc-theorem.md)
3. [Consistency Models](./03-consistency-models.md)
4. [Strong Consistency](./04-strong-consistency.md)
5. [Eventual Consistency](./05-eventual-consistency.md)
6. [Read-Your-Writes Consistency](./06-read-your-writes-consistency.md)

Start here to understand what clients are allowed to observe, what happens during a partition, and why normal-operation latency also depends on consistency.

### 2. Replica Coordination

1. [Quorum Reads and Writes](./07-quorum-reads-writes.md)
2. [Leader Election](./08-leader-election.md)
3. [Consensus Basics: Raft and Paxos](./09-consensus-raft-paxos.md)
4. [Distributed Locks](./10-distributed-locks.md)
5. [Clock Skew](./11-clock-skew.md)

These topics explain how nodes establish authority, agree on ordered state, coordinate exclusive work, and avoid incorrect assumptions about time.

### 3. Safe Delivery and Recovery

1. [Idempotency](./12-idempotency.md)
2. [Deduplication](./13-deduplication.md)
3. [Retry Safety](./14-retry-safety.md)

Finish with these because every real distributed workflow must handle lost responses, repeated delivery, uncertain outcomes, and overload during recovery.

## How the Problems Evolve

```mermaid
flowchart TD
    A["One process and one state copy"] --> B["Add replicas or services"]
    B --> C["Messages can fail and replicas can disagree"]
    C --> D{"Network partition occurs"}
    D -->|"Protect one authoritative order"| E["CP behavior: quorum and consensus"]
    D -->|"Keep accepting local work"| F["AP behavior: versions, merge, eventual convergence"]
    E --> G["Leader election and fencing"]
    F --> H["Conflict detection and repair"]
    G --> I["Clock skew makes leases and timestamps uncertain"]
    H --> I
    I --> J["Request times out with unknown outcome"]
    J --> K["Stable idempotency identity"]
    K --> L["Deduplicate repeated attempts"]
    L --> M["Retry with deadline, backoff, jitter, and budget"]
```

Each solution introduces another responsibility:

| Technique | Problem solved | New problem introduced |
|---|---|---|
| Replication | Capacity and failure tolerance | Staleness, conflict, failover |
| Strong consistency | One latest authoritative order | Coordination latency and reduced partition availability |
| Eventual consistency | Locality and write availability | Conflict resolution and convergence monitoring |
| Quorum | Progress without every replica | Quorum latency, membership, and protocol assumptions |
| Consensus | One committed history across failures | Majority dependency, leader/log operations |
| Leader election | Automated authority transfer | Stale leaders and election pauses |
| Distributed lock | Exclusive work across processes | Lease expiry, stale owners, deadlock |
| Logical versions/clocks | Order without trusting wall time | Metadata and protocol complexity |
| Idempotency | One business effect across retries | Durable key state and retention |
| Deduplication | Recognize repeated identities | Storage window and atomic check/effect |
| Retry | Recover from transient failure | Duplicate effects and retry storms |

## One End-to-End Example

Consider an order placement request:

1. The client creates an idempotency key before the first attempt.
2. The order service atomically reserves the key and commits the order.
3. The order database uses a leader/consensus group for authoritative state.
4. Inventory uses a strong conditional reservation because overselling violates an invariant.
5. Search, analytics, and notification views update asynchronously and are eventually consistent.
6. An outbox publishes a stable event ID.
7. Consumers deduplicate that ID in the same transaction as their local updates.
8. If a response or acknowledgement is lost, the caller retries the same identity with bounded jittered backoff.
9. If leadership changes, terms and fencing prevent the old leader from applying stale work.
10. Per-order versions, not application-server timestamps, protect transition order.

No single concept solves the whole workflow. Correctness comes from composing guarantees at each boundary.

## How to Choose a Consistency Model

Ask in this order:

1. What business invariant must never be violated?
2. Is that invariant scoped to one key, one aggregate, or several services?
3. Can concurrent operations be merged without losing intent?
4. How stale may each read path be?
5. Does only the writer need immediate visibility, or everyone?
6. What should happen in the minority side of a network partition?
7. How much coordination latency can the workflow afford?

Typical choices:

| Requirement | Useful starting point |
|---|---|
| Unique ownership or last-item reservation | Linearizable conditional write |
| User sees own profile update | Read-your-writes session guarantee |
| Reply must not appear before parent | Causal/consistent-prefix behavior |
| Search and analytics projection | Eventual consistency with lag SLO |
| Global low-latency disconnected writes | Mergeable operations and conflict resolution |
| Strong ordered metadata | Consensus-backed leader/quorum |

## How to Analyze a Distributed Failure

For every important request, walk through these boundaries:

1. Before the server receives it.
2. After receipt but before durable commit.
3. After commit but before response.
4. During replication.
5. During leader failover.
6. During event publication.
7. After consumer effect but before acknowledgement.
8. During retry or replay.

At each boundary, state:

- What durable state exists?
- What does the caller know?
- Can the operation repeat?
- Which identity/version protects it?
- How does the system recover or reconcile?

This method turns vague "high availability" claims into concrete behavior.

## Interview Answer Framework

When a distributed-systems question appears inside a larger design:

1. State assumptions and business invariants.
2. Identify nodes, data copies, and failure domains.
3. Describe the partition/failover scenario explicitly.
4. Name the exact consistency model and its scope.
5. Explain the authority mechanism: leader, quorum, consensus, or merge.
6. Explain what the minority/stale side does.
7. Cover timeout ambiguity, idempotency, and retry policy.
8. Explain conflict repair, replay, and observability.
9. State latency, availability, and operational trade-offs.

Avoid solving every feature with global strong consistency. Use expensive coordination only where an invariant requires it.

## Essential Distinctions

Be able to explain these without mixing them:

- CAP consistency versus ACID consistency
- Consistency model versus transaction isolation
- Strong consistency versus strong eventual consistency
- Quorum overlap versus a complete consensus protocol
- Leader election versus replicated-log consensus
- Lease expiry versus fencing
- Wall clock versus monotonic/logical clock
- Idempotency versus deduplication
- At-least-once delivery versus one business effect
- Retry after known failure versus retry after unknown outcome

## Production Readiness Checklist

- Consistency guarantee is documented per endpoint/workflow.
- Replica lag and convergence have measurable SLOs.
- Quorum membership and safe reconfiguration are defined.
- Stale leaders/lock owners are fenced.
- Business ordering uses versions or logs, not raw wall timestamps.
- Write APIs accept stable idempotency keys where needed.
- Consumers atomically deduplicate and update local state.
- Retries have error classification, deadlines, backoff, jitter, and budgets.
- Poison work has DLQ/quarantine and controlled redrive.
- Partitions, pauses, lost responses, duplicate delivery, and failover are tested.
- Operators can inspect operation status and reconcile uncertain outcomes.

## How to Study This Module

For each topic, practice answering:

1. What uncertainty or failure creates the problem?
2. What guarantee does the solution provide?
3. What assumptions are required for that guarantee?
4. What latency, availability, or operational cost is introduced?
5. What happens when the solution itself fails?
6. Which business workflows need it, and which do not?

The individual documents end with popular interview questions and expected answer points. Study the explanation first, then answer those questions aloud using a concrete system example.

