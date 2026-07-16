# Quorum Reads and Writes

## 1. What a Quorum Is

A quorum is the minimum subset of replicas whose responses are required for an operation.

For a replicated item, define:

- `N`: number of replicas
- `W`: replicas that must acknowledge a write
- `R`: replicas consulted for a read

Example:

```text
N = 3 replicas
W = 2 write acknowledgements
R = 2 read responses
```

The client need not wait for every replica, so the system can tolerate some slow or unavailable nodes.

## 2. The Problem Before Quorums

Two extremes are unattractive:

### Wait for One Replica

- Low latency and high apparent availability
- Acknowledged data may exist on only one node
- Reads from another node may be stale
- Single failure may lose the write

### Wait for Every Replica

- Every reachable copy is current at acknowledgement time
- One slow or unavailable node blocks the operation
- Tail latency is poor

Quorums provide a configurable middle point between these extremes.

## 3. Quorum Intersection

The common overlap rule is:

```text
R + W > N
```

If each write reaches `W` replicas and each read contacts `R` replicas, the read set and most recent write set must overlap in at least one replica.

For `N=3, W=2, R=2`:

```mermaid
flowchart LR
    W["Latest write"] --> A[("Replica A: v8")]
    W --> B[("Replica B: v8")]
    C[("Replica C: v7")]
    R["Quorum read"] --> B
    R --> C
```

The read sees versions `v8` and `v7`, selects `v8`, and may repair `C`.

## 4. Write-Write Quorum

Another useful condition is:

```text
W > N / 2
```

Then any two write quorums overlap. This helps prevent independent non-overlapping write sets from both claiming majority authority.

Consensus protocols use majority overlap plus additional term/log rules to select one history.

Quorum size alone is not the whole protocol.

## 5. Common Configurations

For `N=3`:

| R | W | Behavior |
|---:|---:|---|
| 1 | 1 | Lowest latency, weak durability/freshness |
| 1 | 3 | Fast reads, every replica needed for writes |
| 3 | 1 | Fast writes, every replica needed for reads |
| 2 | 2 | Balanced majority quorums |
| 1 | 2 | Durable majority writes; single read may be stale |

For `N=5`:

- Majority is `3`.
- `R=3, W=3` gives overlap and tolerates two unavailable replicas if the remaining three are reachable.
- `R=1, W=5` favors reads but writes fail if any replica is unavailable.

## 6. Quorum Read Algorithm

A coordinator typically:

1. Sends read to multiple replicas.
2. Waits for `R` responses.
3. Compares version metadata.
4. Selects or merges the newest valid version.
5. Returns the value.
6. Repairs stale replicas synchronously or asynchronously.

```mermaid
sequenceDiagram
    participant C as Client
    participant Q as Coordinator
    participant A as Replica A v12
    participant B as Replica B v11
    participant D as Replica C v12

    C->>Q: Read K
    par Request replicas
        Q->>A: Read K
        Q->>B: Read K
        Q->>D: Read K
    end
    A-->>Q: v12
    B-->>Q: v11
    Q-->>C: v12 after R=2 replies
    Q-->>B: Repair v12
```

The coordinator needs reliable version comparison. A plain value without version metadata cannot identify the newest copy safely.

## 7. Quorum Write Algorithm

A coordinator typically:

1. Assigns a version or sends the write through an ordering protocol.
2. Sends to `N` replicas.
3. Waits for `W` acknowledgements.
4. Returns success.
5. Continues propagation/repair for missing replicas.

The acknowledgement must be defined:

- Accepted in memory
- Appended to log
- Flushed durably
- Applied to state
- Committed in consensus

These produce different durability and visibility guarantees.

## 8. Why `R + W > N` Is Not Automatically Linearizable

The overlap formula is useful, but a strong guarantee also depends on protocol details.

Potential gaps include:

- Concurrent writes produce sibling versions.
- A read returns before coordinating concurrent writes.
- Sloppy quorum uses temporary nodes outside the intended replica set.
- Clock timestamps misorder versions.
- Membership changes while the formula assumes fixed `N`.
- A failed coordinator leaves a partially propagated write.
- Read repair and conflict resolution are asynchronous.
- The system accepts writes in multiple partitions.

For linearizability, use a proven protocol with well-defined ordering, commit, membership, and read semantics.

## 9. Strict Versus Sloppy Quorum

### Strict Quorum

Responses must come from the key's designated replica set.

Benefits:

- The intersection math maps to the intended replicas.
- Freshness reasoning is clearer.

Cost:

- An unavailable designated replica can reduce operation availability.

### Sloppy Quorum

If a designated replica is unavailable, another reachable node temporarily accepts the write.

Benefits:

- Higher write availability during partial failure.

Costs:

- Read/write sets may not overlap as expected.
- Hinted handoff is needed later.
- Stale reads or conflicts are more likely.
- Strict linearizability should not be inferred from `R + W > N`.

## 10. Hinted Handoff

A substitute replica stores a hint for the unavailable intended replica.

```text
key K belongs on A, B, C
C unavailable
D temporarily stores K with destination=C
C returns
D forwards hint to C
```

Hinted handoff handles short failures. Long outages still require anti-entropy repair.

The design must state whether a hint counts toward `W` and what happens if the hint holder fails.

## 11. Read Repair and Anti-Entropy

Quorum reads do not update every replica automatically.

- **Read repair:** fixes replicas encountered during reads.
- **Anti-entropy:** scans/compares ranges in the background to repair cold keys.

Without repair, stale copies can survive indefinitely and later participate in failover or reads.

## 12. Conflict Handling

When two writes are concurrent, version comparison may reveal neither is a descendant of the other.

Options:

- Last-write-wins
- Return siblings to application
- Deterministic domain merge
- CRDT
- Reject and require compare-and-set retry

The quorum configuration does not decide business merge semantics.

## 13. Read and Write Latency

Quorum latency is determined by the slowest response among the required fastest responses.

For `W=2` out of 3, the coordinator waits for the second-fastest write acknowledgement.

Trade-offs:

- Higher `W` increases write durability/freshness but usually write latency.
- Higher `R` improves chance of freshness but usually read latency and load.
- Sending to more replicas can reduce waiting for one slow node but increases network work.
- Cross-region members increase tail latency.

## 14. Availability Math

With fixed strict quorums:

- Writes can proceed if at least `W` designated replicas are reachable.
- Reads can proceed if at least `R` designated replicas are reachable.

For `N=3, R=2, W=2`:

- One unavailable replica is tolerated.
- Two unavailable replicas stop both reads and writes.

For `N=3, R=1, W=3`:

- Reads tolerate two failures.
- Writes tolerate none.

Choose based on real read/write requirements, not symmetric defaults alone.

## 15. Failure Domains

Replica count is meaningful only when replicas fail independently enough.

Three replicas on one host do not tolerate host failure. Consider:

- Process
- Host
- Rack
- Availability zone
- Region
- Cloud/account control plane

Placing a quorum across regions improves disaster tolerance but adds latency to operations requiring that quorum.

## 16. Quorum During Network Partition

For five voting replicas split `3 + 2`:

- The group of three can form a majority.
- The group of two cannot.
- A majority-based consensus system preserves one write history.

For an AP leaderless system with sloppy or local quorums, both sides may accept writes and reconcile later.

Therefore, saying "we use quorum" is incomplete. State strictness, membership, and conflict behavior.

## 17. Dynamic Membership

Changing `N` naively can break overlap.

Example:

- Old configuration: `{A, B, C}`
- New configuration: `{D, E, F}`

An old majority and new majority can be disjoint.

Consensus systems use joint consensus or another safe reconfiguration procedure so quorums overlap during transition.

Do not treat adding/removing replicas as a simple configuration-file update for authoritative consensus membership.

## 18. Quorum and Multi-Data-Center Design

Example with five voters:

```text
Region A: 2
Region B: 2
Region C: 1
majority: 3
```

This can survive one full two-node region loss, but every commit may need cross-region acknowledgement depending on leader location and response timing.

Alternative designs keep a local majority across zones and use asynchronous disaster-recovery replication to a remote region. This improves write latency but changes regional-loss durability/RPO.

## 19. Example: Product Review Store

Requirements:

- Reviews should remain writable during one-node failure.
- A brief stale read is acceptable.
- Duplicate review IDs are not acceptable.

Possible design:

- `N=3, W=2` for durability.
- Local `R=1` for fast listing, with bounded staleness.
- Review creation uses unique ID/idempotency key.
- User's own immediate read carries a minimum version.
- Background repair converges replicas.

This is not globally linearizable for all list reads, but it protects the required user behavior.

## 20. Example: Configuration Store

Requirements:

- One authoritative value and ordered updates.
- Stale configuration can cause unsafe behavior.

Use a consensus-backed majority quorum:

- Leader orders writes.
- Majority commit.
- Reads use leader/read-index semantics.
- Minority rejects operations.
- Version/epoch included in configuration.

Here, majority quorum is part of a full consensus protocol, not only a tunable replica count.

## 21. Common Misconceptions

### "Quorum means majority"

A quorum is a required subset. Majority is a common quorum system, but custom intersecting quorums exist.

### "R + W > N guarantees strong consistency"

Only under additional assumptions about fixed replica sets, versioning, write completion, and read protocol.

### "W=1 means the write is unsafe"

It depends on what one acknowledgement represents and the failure model, but it generally has weaker replicated durability.

### "More replicas increase write availability"

Only if quorum requirements and placement allow it. Requiring all replicas can reduce availability.

### "Read repair is enough"

Cold data may never be read; anti-entropy is still needed.

## 22. Design Checklist

- What are `N`, `R`, and `W`?
- Are quorums strict or sloppy?
- What does an acknowledgement mean?
- How are versions ordered?
- How are concurrent versions handled?
- Can reads return siblings?
- What happens during a `majority/minority` split?
- How are missing replicas repaired?
- How long are hints retained?
- Which failure domains contain replicas?
- How is membership changed safely?
- What latency does the required quorum introduce?

## 23. AWS Example Without Product Dependence

A replicated store across three AWS availability zones may require two durable acknowledgements before confirming a write. This tolerates one zone/node failure if placement and service semantics match. The architecture must still define strong versus stale reads, repair, failover, and whether the service uses strict consensus or Dynamo-style tunable quorums.

## 24. Interview Summary

- `N` is replica count, `W` write acknowledgements, and `R` read responses.
- `R + W > N` forces read/write-set overlap under a fixed strict replica set.
- `W > N/2` makes write quorums overlap.
- Overlap is necessary in many designs but not sufficient by itself for linearizability.
- Strict quorums favor predictable intersection; sloppy quorums favor availability.
- Versioning, conflict resolution, hinted handoff, read repair, and anti-entropy complete the design.
- Higher quorum sizes usually increase latency and reduce failure availability.
- Consensus uses quorum overlap with additional ordering and membership rules.

## 25. Popular Interview Questions

### 1. Explain `N`, `R`, and `W`.

Expected answer points:

- `N` replicas, `W` required write acknowledgements, `R` required read responses.
- Show a concrete `N=3, R=2, W=2` example.

### 2. Why is `R + W > N` important?

Expected answer points:

- Read and latest write sets must overlap in at least one replica under assumptions.
- Reader needs version comparison to select the newest value.

### 3. Does quorum guarantee strong consistency?

Expected answer points:

- Not by count alone.
- Discuss concurrent writes, sloppy quorum, membership, versions, and read protocol.
- Consensus may be required for linearizability.

### 4. What is a sloppy quorum?

Expected answer points:

- Temporary non-owner replicas satisfy availability when owners are down.
- Uses hinted handoff.
- Weakens straightforward intersection/freshness reasoning.

### 5. What is hinted handoff?

Expected answer points:

- Substitute node stores an update for an unavailable intended replica.
- Forwards it after recovery.
- Long outages still need repair.

### 6. Compare `R=1,W=N` and `R=N,W=1`.

Expected answer points:

- First favors fast reads but writes require all replicas.
- Second favors fast writes but reads require all.
- Failure availability and latency move to opposite paths.

### 7. What happens during a 3-2 partition with five voters?

Expected answer points:

- Majority side can proceed in a consensus design.
- Minority rejects/waits.
- AP multi-writer design may accept both and later reconcile.

### 8. How do quorums affect tail latency?

Expected answer points:

- Operation waits for the required `R`-th/`W`-th response.
- Larger and geographically distant quorums increase p95/p99 latency.

### 9. Why is dynamic membership difficult?

Expected answer points:

- Old and new quorums could be disjoint.
- Use joint consensus or safe overlapping reconfiguration.

### 10. What repairs stale replicas?

Expected answer points:

- Read repair for accessed keys.
- Anti-entropy for cold/range data.
- Hinted handoff for short unavailability.

