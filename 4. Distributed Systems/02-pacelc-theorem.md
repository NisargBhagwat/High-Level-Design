# PACELC Theorem

## 1. Why CAP Is Not Enough

CAP explains the forced choice during a network partition, but production systems spend most of their time without a major partition.

Even when every node can communicate, synchronous coordination has a cost:

- Extra network round trips
- Cross-region speed-of-light delay
- Queueing behind slow replicas
- Lower throughput
- Greater sensitivity to tail latency

PACELC extends CAP by asking about both failure-time behavior and normal-time behavior.

## 2. Definition

PACELC means:

```text
If there is a Partition (P), choose between Availability (A) and Consistency (C);
Else (E), choose between Latency (L) and Consistency (C).
```

It is commonly written:

```text
P -> A or C
E -> L or C
```

The first choice is the CAP decision. The second captures the everyday trade-off between waiting for coordination and answering quickly.

## 3. The Normal-Operation Problem

Assume a user in India writes to a leader in one region, and replicas exist in Europe and North America.

To guarantee that a subsequent read anywhere sees the latest write, the system may need to:

- Route all reads to the leader
- Wait for synchronous replication
- Contact a quorum
- Verify replica freshness

Each option adds latency or reduces locality.

If the system returns from the nearest replica immediately, latency improves, but the value may be stale.

```mermaid
flowchart TD
    R["Read request"] --> D{"Required freshness?"}
    D -->|"Latest globally committed value"| Q["Coordinate with leader or quorum"]
    D -->|"Stale value acceptable"| L["Read nearest local replica"]
    Q --> C["Higher consistency, higher latency"]
    L --> F["Lower latency, weaker freshness"]
```

## 4. PACELC Categories

Systems are sometimes described with two choices:

- **PC/EC:** consistency during partitions and consistency otherwise
- **PC/EL:** consistency during partitions, latency otherwise
- **PA/EC:** availability during partitions, consistency otherwise
- **PA/EL:** availability during partitions and latency otherwise

These labels are conceptual summaries, not permanent product identities.

### PC/EC

- Rejects operations that cannot maintain strict order during partition.
- Coordinates in normal operation for stronger consistency.
- Suitable for strict metadata, ownership, and financial invariants.
- Pays availability and latency costs.

### PC/EL

- Preserves consistency when partitioned.
- May use faster local or stale paths during normal operation where allowed.
- Often represents mixed operation modes rather than one universal behavior.

### PA/EC

- Continues in partitioned regions.
- When connected, coordinates for stronger consistency.
- Possible when temporary partition conflicts are acceptable but connected behavior should be strict.

### PA/EL

- Favors serving requests during partitions.
- Favors local, low-latency access normally.
- Requires staleness tolerance and robust merge/reconciliation rules.

## 5. PACELC Is a Spectrum, Not Four Boxes

Real systems expose many intermediate choices:

- Wait for one replica, a majority, or all replicas.
- Read locally unless lag exceeds a threshold.
- Require strong consistency only for selected endpoints.
- Use bounded staleness instead of latest-value consistency.
- Keep writes authoritative in one region and serve local stale reads elsewhere.
- Use session guarantees for an individual user without global linearizability.

The useful interview question is not "Which box is this database?" It is:

> Which coordination path does this operation use, what guarantee does it produce, and what latency does it add?

## 6. Latency Is More Than Average Network Time

Distributed coordination often waits for the slowest required participant.

For quorum size `W`, write latency is approximately determined by the `W`-th fastest required acknowledgement, plus processing and queueing.

Tail latency matters because:

- One slow zone can delay a quorum.
- Retries add more load.
- Cross-region paths vary.
- Garbage collection or noisy neighbors cause pauses.

Therefore, an EC decision can affect p95 and p99 latency much more than median latency.

## 7. Consistency Has Multiple Strengths

The C in PACELC should be made explicit. It may refer to:

- Linearizability
- Serializability
- Causal consistency
- Read-your-writes consistency
- Bounded staleness
- Quorum-based freshness with stated assumptions

Saying only "we choose consistency" is incomplete. Name the observable guarantee.

## 8. Example: Multi-Region Product Catalog

Requirements:

- Product pages should load quickly worldwide.
- A price update should propagate within seconds.
- Temporary stale descriptions are acceptable.
- Checkout must use an authoritative price.

Design:

```mermaid
flowchart LR
    U["User"] --> LR["Local catalog replica"]
    U --> CO["Checkout service"]
    CO --> A[("Authoritative pricing store")]
    A -. "Asynchronous replication" .-> LR
```

- Browse requests choose low latency and may read stale local data.
- Checkout verifies the authoritative price before creating the order.
- The same data domain uses different guarantees for different operations.

## 9. Example: User Profile Update

Suppose a user changes their display name.

Possible designs:

### Global Strong Read

- Write is acknowledged by quorum.
- Every subsequent read coordinates with leader/quorum.
- Strongest visibility.
- Highest cross-region latency.

### Session Guarantee

- Write goes to the authoritative region.
- The response carries a version or session token.
- The user's later reads wait for at least that version.
- Other users may briefly see an older value.

This is often a better user experience than paying for global linearizability on every read.

## 10. Example: Payment Ledger

For a payment ledger:

- Duplicate debit or conflicting account state is expensive.
- Writes typically require authoritative ordering and durable acknowledgement.
- Read paths for balance decisions require fresh state.
- Analytics dashboards may use asynchronous replicas.

The operational path is PC/EC-like for money-moving operations, while reporting can choose lower latency and weaker freshness.

## 11. Geographic Placement Changes the Trade-off

Within one availability zone, coordination can be fast but shares failure risk.

Across zones:

- Latency increases moderately.
- Fault isolation improves.

Across regions:

- Round trips may take tens or hundreds of milliseconds.
- Data-sovereignty constraints apply.
- Partitions and independent regional failures are more relevant.

Replica placement is therefore part of the consistency decision, not only an infrastructure detail.

## 12. Techniques That Reduce the Trade-off

The trade-off cannot be eliminated, but its impact can be reduced.

### Data Locality

Keep a user's authoritative data near that user or assign ownership by home region.

New issue: cross-user operations may span regions.

### Leader Leases

A valid leader lease may allow local reads without contacting a quorum each time.

New issue: clock assumptions and lease expiration must be safe.

### Session Tokens

Track the minimum version a user has observed.

New issue: tokens must propagate across requests and replicas may need to wait.

### Bounded Staleness

Serve local reads only when lag is below a defined threshold.

New issue: reads may fail or route remotely when the threshold is exceeded.

### Commutative Operations and CRDTs

Design updates that merge without global ordering.

New issue: not every business invariant can be expressed as a mergeable operation.

### Split Strict and Relaxed Workflows

Use strict coordination only for operations with hard invariants.

New issue: application behavior and data flows become more complex.

## 13. PACELC and Quorums

Quorums expose the trade-off directly.

For replication factor `N`:

- Larger `W` can improve write durability/freshness but increases write latency.
- Larger `R` can improve read freshness but increases read latency.
- Smaller local `R` and `W` improve latency/availability but may permit stale or conflicting values.

`R + W > N` creates overlap under assumptions, but it does not automatically provide linearizability. Sloppy quorums, asynchronous propagation, failures, and conflict resolution still matter.

## 14. PACELC and Caching

A cache deliberately chooses lower read latency by serving a copy that may be older than the source.

The design must define:

- Maximum acceptable staleness
- Invalidation/update strategy
- Behavior after a write
- Fallback if the source is unavailable
- Whether critical decisions may use cached data

PACELC reasoning applies beyond databases to caches, search indexes, materialized views, and event-driven read models.

## 15. PACELC and Asynchronous Messaging

Publishing a command or event asynchronously improves decoupling and request latency, but downstream views are updated later.

Example:

```text
Order committed -> event published -> search/read model updates later
```

The write path can be strongly consistent within the order store while the query model is eventually consistent. The API should not imply that every downstream view changes immediately.

## 16. Common Misconceptions

### "PACELC replaces CAP"

No. It includes CAP's partition choice and adds the normal-operation latency choice.

### "Low latency always means eventual consistency"

No. A local single leader can provide low-latency strong operations to nearby clients. Geography and topology determine the cost.

### "Consistency and latency are binary"

No. Bounded staleness, causal consistency, session guarantees, and tunable quorums offer intermediate points.

### "A database has one permanent PACELC label"

No. Configuration, operation type, region, read mode, and failure state can change behavior.

### "More replicas always make reads faster"

Only if reads can use them without additional coordination. Strict freshness may still require leader or quorum contact.

## 17. How to Apply PACELC in an Interview

1. State which data spans nodes or regions.
2. Define the partition behavior using CAP.
3. Then analyze the healthy network path.
4. Name the exact consistency model needed by each operation.
5. Describe required network round trips.
6. Estimate cross-zone or cross-region latency impact.
7. Identify operations that can use local stale or session-consistent reads.
8. Explain how lag, versions, and user-visible inconsistency are handled.

## 18. Decision Table

| Requirement | Possible choice | Trade-off |
|---|---|---|
| Never allocate one resource twice | Leader/quorum strong write | Higher latency and reduced partition availability |
| User must see own update | Read-your-writes session guarantee | Version routing/waiting complexity |
| Global feed loads quickly | Local eventual read | Temporary staleness |
| Dashboard within 30 seconds | Bounded-staleness replica | Must monitor and enforce lag bound |
| Offline cart additions | AP mergeable writes | Conflict/merge logic |
| Financial reporting | Asynchronous derived view | Not suitable for authorization decisions |

## 19. Design Checklist

- What happens during a partition?
- What happens when the network is healthy?
- Which operations require global order?
- Which reads can use local replicas?
- What is the maximum acceptable staleness?
- Is read-your-writes enough instead of global linearizability?
- How many round trips are on the critical path?
- What is expected p99 latency, not only average latency?
- What happens when a replica exceeds its lag bound?
- Can the data model avoid coordination through commutative updates?

## 20. AWS Example Without Product Dependence

A globally deployed service may keep an authoritative write region and asynchronous replicas in other AWS regions. Local replicas serve low-latency catalog reads; money-moving requests route to the authoritative region. This is a PACELC decision regardless of which managed database implements it.

AWS changes operational responsibility, not the speed of light or the need to define consistency.

## 21. Interview Summary

- PACELC extends CAP to normal operation.
- During partition: availability versus consistency.
- Else: latency versus consistency.
- Stronger coordination usually means more network round trips and higher tail latency.
- The trade-off depends on operation, geography, configuration, and consistency model.
- Session guarantees and bounded staleness often provide useful middle ground.
- Good designs reserve expensive coordination for workflows with real invariants.

## 22. Popular Interview Questions

### 1. What is PACELC?

Expected answer points:

- If partitioned, choose availability or consistency.
- Else, choose latency or consistency.
- It extends CAP to normal healthy operation.

### 2. Why was PACELC introduced?

Expected answer points:

- CAP discusses partition behavior only.
- Most requests happen without a partition.
- Normal coordination still creates a consistency-versus-latency cost.

### 3. Explain PA/EL and PC/EC.

Expected answer points:

- PA/EL favors response availability during partitions and low latency otherwise.
- PC/EC favors consistency under partition and coordinated consistency otherwise.
- Treat labels as behavior summaries, not universal product identities.

### 4. Can a system choose differently per operation?

Expected answer points:

- Yes; checkout can be strict while browsing uses stale local reads.
- State guarantee, route, and failure behavior for each path.

### 5. How does geography affect PACELC?

Expected answer points:

- Cross-region coordination adds propagation and queueing latency.
- Local reads are faster but may be stale.
- Placement determines both fault tolerance and critical-path delay.

### 6. How do session guarantees help?

Expected answer points:

- Provide guarantees such as read-your-writes to one client.
- Avoid requiring every user to see the same newest value immediately.
- Use version tokens, routing, or replica catch-up.

### 7. Does `R + W > N` remove the latency-consistency trade-off?

Expected answer points:

- No; larger quorums themselves add latency.
- Overlap alone does not guarantee linearizability in every implementation.
- Failure and conflict semantics must be specified.

### 8. Give a PACELC example using caching.

Expected answer points:

- Cache serves a potentially stale copy for lower latency.
- Critical writes/read decisions may bypass or synchronously invalidate it.
- Define staleness and failure behavior.

### 9. How can a design reduce coordination latency?

Expected answer points:

- Improve locality, use leader leases, session tokens, bounded staleness, or mergeable updates.
- Each technique introduces assumptions or complexity.

### 10. Is linearizability always worth the cost?

Expected answer points:

- No; use it for hard invariants and ownership decisions.
- Feeds, analytics, and derived views often tolerate weaker guarantees.
- Choose based on business correctness, not habit.

