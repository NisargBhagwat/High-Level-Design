# Consensus Basics: Raft and Paxos

## 1. What Consensus Means

Consensus allows distributed nodes to agree on one value or one ordered history despite node failures, message delay, duplication, reordering, and temporary partitions.

Typical questions requiring consensus:

- Who is the current leader?
- Which log entry is next?
- Was this write committed?
- What is the current cluster membership?
- Who owns this lease?

Consensus is the foundation of many strongly consistent metadata stores, replicated databases, and coordination services.

## 2. The Problem Before Consensus

Replicating a write to several nodes is not enough.

Consider two nodes during a partition:

- Node A accepts `X=1`.
- Node B accepts `X=2`.
- Both tell clients success.
- After recovery, there is no single obviously correct history.

Consensus establishes rules for choosing one committed history and preventing conflicting majorities from committing different values at the same log position.

## 3. Safety and Liveness

### Safety

Nothing bad happens:

- Two different values are not chosen for the same consensus instance/log index.
- Committed log history is preserved across leader changes.
- State machines apply committed operations in the same order.

Safety should hold even during partitions and extreme delay, assuming protocol and storage do not violate their guarantees.

### Liveness

Something good eventually happens:

- When a sufficient set of nodes can communicate and timing stabilizes, a leader is elected and new entries commit.

During severe asynchrony, a correct protocol may preserve safety while making no progress.

## 4. The Impossibility Intuition

In a fully asynchronous system, an algorithm cannot place a fixed upper bound on message or process delay. A slow node is indistinguishable from a failed node.

The FLP result shows that deterministic consensus cannot guarantee termination in every possible asynchronous execution with even one crash failure.

Production protocols work by:

- Always prioritizing safety
- Using timeouts and randomized/backoff behavior
- Assuming the network eventually becomes stable enough for progress

This is why election timeouts affect liveness but must not be the sole basis of safety.

## 5. Replicated State Machine

Consensus commonly replicates a deterministic state machine.

```mermaid
flowchart LR
    C["Client commands"] --> L["Consensus log"]
    L --> N1["Node 1 state machine"]
    L --> N2["Node 2 state machine"]
    L --> N3["Node 3 state machine"]
    N1 --> S1[("Same state")]
    N2 --> S2[("Same state")]
    N3 --> S3[("Same state")]
```

If every node applies the same commands in the same order, deterministic execution produces the same state.

Non-deterministic inputs such as current time or random values must be included in the agreed command rather than independently generated during apply.

## 6. Majority Quorums

For `N` voters, a majority is `floor(N/2) + 1`.

| Voters | Majority | Node failures tolerated while progressing |
|---:|---:|---:|
| 1 | 1 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

Any two majorities overlap in at least one member. Protocol rules ensure the overlap carries knowledge of committed history.

More voters increase failure tolerance but also replication traffic and usually commit latency. Three or five voters are common conceptual choices.

## 7. Raft Overview

Raft organizes consensus into understandable components:

- Leader election
- Log replication
- Safety rules
- Membership changes
- Snapshot/log compaction

Nodes have roles:

- **Follower:** responds to leader/candidate requests.
- **Candidate:** requests votes after election timeout.
- **Leader:** accepts commands and replicates log entries.

Time is divided into monotonically increasing **terms**.

## 8. Raft Leader Election

```mermaid
sequenceDiagram
    participant A as Node A
    participant B as Node B
    participant C as Node C

    Note over A: Election timeout
    A->>A: Increment term, vote for self
    A->>B: RequestVote(term, lastLog)
    A->>C: RequestVote(term, lastLog)
    B-->>A: Vote granted
    C-->>A: Vote granted
    Note over A: Majority -> leader
    A->>B: Heartbeat/AppendEntries
    A->>C: Heartbeat/AppendEntries
```

A voter grants at most one vote per term and checks candidate log freshness. Seeing a higher term causes a node to update its term and step down if needed.

## 9. Raft Log Replication

1. Client sends command to leader.
2. Leader appends entry to local log.
3. Leader sends `AppendEntries` to followers.
4. Followers append if the preceding log position/term matches.
5. Leader receives majority acknowledgement.
6. Entry becomes committed under Raft's commit rules.
7. Leader applies it and eventually tells followers the commit index.
8. State machines apply entries in order.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2

    C->>L: Command set X=9
    L->>L: Append index 18, term 6
    par Replicate
        L->>F1: AppendEntries
        L->>F2: AppendEntries
    end
    F1-->>L: Stored
    Note over L: Leader + F1 = majority
    L->>L: Commit and apply
    L-->>C: Success
```

## 10. Log Matching and Repair

Each entry includes log index and term. `AppendEntries` references the preceding entry.

If a follower's preceding entry does not match:

- Follower rejects.
- Leader backs up to find the last matching prefix.
- Conflicting uncommitted suffix is replaced by leader history.

Committed entries remain protected by election and commit safety rules.

## 11. Commit Is Not Merely "Stored on Two Nodes"

In Raft, safe commitment depends on term and log rules, not only replica count. A leader commonly advances commit for entries from its current term after majority replication; earlier entries become committed indirectly with that history.

The interview-level lesson:

> Do not reinvent consensus as "write to two servers and call it committed." Use the protocol's actual commit rule.

## 12. Client Retries and Consensus

A client can time out after an entry commits but before receiving the response.

Consensus prevents conflicting committed log order, but a retry may submit the same command again as a new entry.

Use:

- Client/session ID
- Monotonic request sequence
- Idempotency key
- Cached result for duplicate command

Consensus gives at-most-one chosen history position, not automatically exactly-once business intent.

## 13. Linearizable Reads in Raft-Like Systems

Follower state may lag. Options include:

- Read from leader after confirming current authority with quorum/read-index.
- Use a valid leader lease under safe timing assumptions.
- Serve follower reads with explicit staleness or minimum applied index.

A leader that has not established authority in the current term may need a no-op/confirmation step before serving linearizable reads, depending on protocol implementation.

## 14. Snapshot and Log Compaction

The consensus log grows indefinitely unless compacted.

A snapshot contains:

- State machine state up to index `I`
- Last included index and term
- Necessary metadata

Lagging/new followers can install a snapshot and then replay later entries.

New problems:

- Snapshot creation consumes I/O.
- Transfer can be large.
- Snapshot and log truncation must be crash-safe.
- Application state and consensus metadata must align.

## 15. Membership Changes

Changing voters changes quorum. Replacing the whole set at once could create disjoint majorities.

Raft-style joint consensus uses a transition where decisions satisfy both old and new configuration rules before finalizing the new set.

Operationally, add a learner, catch it up, and then promote through the supported protocol.

## 16. Paxos Overview

Paxos is a family of consensus protocols. Basic Paxos chooses one value for one consensus instance.

Roles are often described as:

- **Proposer:** suggests a value.
- **Acceptor:** participates in choosing a value.
- **Learner:** learns the chosen value.

One physical node can perform multiple roles.

## 17. Basic Paxos Concept

Paxos uses uniquely ordered proposal numbers and two conceptual phases.

### Phase 1: Prepare/Promise

1. Proposer sends `Prepare(n)` to acceptors.
2. Acceptor promises not to accept proposals numbered below `n`.
3. Acceptor reports any previously accepted proposal/value.

### Phase 2: Accept

1. After majority promises, proposer selects the highest-numbered previously accepted value, or its own value if none exists.
2. Proposer sends `Accept(n, value)`.
3. Majority acceptance chooses the value.

```mermaid
sequenceDiagram
    participant P as Proposer
    participant A1 as Acceptor 1
    participant A2 as Acceptor 2
    participant A3 as Acceptor 3

    P->>A1: Prepare(10)
    P->>A2: Prepare(10)
    A1-->>P: Promise(10), prior value if any
    A2-->>P: Promise(10), prior value if any
    P->>A1: Accept(10, V)
    P->>A2: Accept(10, V)
    A1-->>P: Accepted
    A2-->>P: Accepted
    Note over P,A3: Majority has chosen V
```

The rule to carry forward previously accepted values preserves safety across competing proposals.

## 18. Multi-Paxos

Running full Basic Paxos for every log entry is expensive. Multi-Paxos establishes a stable distinguished proposer/leader and reuses it for many instances.

In the steady state:

- Leader orders values for successive log positions.
- The expensive prepare phase is reduced/amortized.
- Failover requires a new leadership/ballot round.

Conceptually, Multi-Paxos and Raft both replicate an ordered log using majority quorums, though terminology, proof structure, and protocol details differ.

## 19. Raft Versus Paxos Conceptually

| Aspect | Raft | Paxos family |
|---|---|---|
| Main presentation | Leader, terms, replicated log | Proposals/ballots, acceptors, chosen values |
| Goal | Understandable replicated-log consensus | General consensus foundation |
| Stable leader optimization | Core normal mode | Multi-Paxos |
| Safety basis | Terms, voting, log matching, commit rules | Proposal ordering and majority intersection |
| Production reality | Many variants/optimizations | Many variants/optimizations |

Both require exact implementation. Neither should be reduced to an informal majority write.

## 20. Consensus Versus Two-Phase Commit

They solve different problems.

- **Consensus:** replicas agree on one ordered decision/history despite failures.
- **Two-phase commit (2PC):** coordinates an atomic transaction across participants; a basic coordinator failure can block uncertain participants.

A replicated 2PC coordinator may use consensus to improve availability, but consensus does not by itself create a multi-resource transaction.

## 21. Consensus Versus Leader Election

Leader election is one part/use of consensus.

Election alone chooses authority. Replicated-log consensus also ensures:

- Which operations are committed
- Their order
- Preservation across leader change
- Safe membership transitions

## 22. Consensus Versus Eventual Convergence

Consensus decides one authoritative result before confirming it. Eventual systems may accept divergent results and merge later.

Use consensus when conflicts cannot be safely repaired after the fact. Use mergeable eventual techniques when availability and locality matter more and domain operations can converge.

## 23. Costs and Limits

- Majority availability required for progress
- Network round trip to quorum on writes
- Leader bottleneck for one group
- Disk durability cost
- Election pauses
- Operationally careful membership changes
- Log/snapshot management
- Hot partition limits
- Geographic latency

Scale by using many independent consensus groups/shards, each protecting a smaller key range or aggregate. Cross-group transactions remain a separate challenge.

## 24. Failure Scenarios

### Leader Fails Before Replication

Uncommitted entry may disappear. Client did not receive a safe committed response.

### Leader Fails After Commit Before Response

Entry remains committed, but client sees timeout. Retry must deduplicate.

### Minority Partition Has Old Leader

It cannot commit without majority. Fencing prevents external stale effects.

### Follower Has Conflicting Suffix

New leader repairs uncommitted suffix to match authoritative log.

### Majority Lost

Safety remains, but progress stops until enough members recover or safe reconfiguration occurs.

## 25. Where Consensus Is Used

- Database replication metadata/logs
- Distributed configuration
- Cluster membership
- Leader election
- Lock/lease coordination
- Unique ownership
- Service control planes
- Ordered metadata operations

It is usually inappropriate to send every high-volume analytics event through one global consensus group.

## 26. Common Misconceptions

### "Consensus means every node agrees before success"

No. Majority agreement is commonly sufficient; lagging nodes catch up later.

### "Paxos has no leader"

Basic Paxos permits competing proposers, while practical Multi-Paxos usually uses a stable leader for efficiency.

### "Raft prevents duplicate client commands"

No. Client retries need session/request deduplication.

### "Consensus solves Byzantine failures"

Standard Raft/Paxos assume crash/non-Byzantine failures. Byzantine consensus requires different protocols and larger quorum assumptions.

### "Five nodes tolerate any two failures"

They tolerate two voter failures for progress if the remaining three can communicate and failure domains are independent. Correlated/storage failures can violate assumptions.

### "Adding more voters always improves the system"

It increases tolerated failures only at quorum thresholds and adds coordination cost.

## 27. Design Guidelines

- Use a proven implementation or managed coordination system.
- Keep consensus groups small and replicas in independent failure domains.
- Define durable commit acknowledgement.
- Separate voters from non-voting read replicas/learners.
- Make commands deterministic and idempotent by request identity.
- Fence stale leaders at external resources.
- Use supported safe membership changes.
- Monitor term changes, commit latency, quorum health, log lag, and snapshot performance.
- Chaos-test leader failure, partitions, pauses, and disk faults.
- Do not place global coordination on high-volume paths without a hard invariant.

## 28. AWS Example Without Product Dependence

A control-plane metadata service can run a three- or five-voter consensus group across AWS availability zones. The leader orders updates, majority replication commits them, and non-voting replicas can serve explicit stale reads. The important properties are quorum placement, commit semantics, safe reconfiguration, and client deduplication.

## 29. Interview Summary

- Consensus lets nodes choose one value or ordered history despite crash failures and partitions.
- Safety holds even when progress is impossible; liveness resumes when a majority can communicate stably.
- Majority intersection is foundational, but protocol rules carry committed history across terms.
- Raft uses leader election, terms, log replication, and commit rules.
- Paxos uses ordered proposals, promises, and majority acceptance; Multi-Paxos amortizes leadership.
- Replicated state machines apply the same deterministic commands in the same order.
- Consensus is not 2PC and does not automatically deduplicate client retries.
- Use multiple groups for scale and proven implementations for correctness.

## 30. Popular Interview Questions

### 1. What problem does consensus solve?

Expected answer points:

- Agree on one value/order despite failures and delay.
- Preserve one committed history across leader changes.
- Support replicated state machines and coordination metadata.

### 2. What are safety and liveness?

Expected answer points:

- Safety: no conflicting values/histories are committed.
- Liveness: system eventually makes progress under stable sufficient connectivity.
- During partition, safety may be preserved while progress stops.

### 3. Why are majority quorums used?

Expected answer points:

- Any two majorities overlap.
- Protocol rules use overlap to preserve knowledge of committed entries.
- `2f+1` voters tolerate `f` crash failures for progress.

### 4. Explain Raft at a high level.

Expected answer points:

- Followers, candidate, leader; terms and randomized election.
- Leader appends and replicates ordered log entries.
- Majority commit and deterministic state-machine apply.

### 5. Explain Paxos at a high level.

Expected answer points:

- Proposer, acceptors, learners.
- Prepare/promise and accept phases with ordered proposal numbers.
- Carry forward highest prior accepted value to preserve safety.

### 6. What is Multi-Paxos?

Expected answer points:

- Stable leader proposes many log entries.
- Amortizes repeated prepare work.
- New ballot/leadership needed after failure.

### 7. How is Raft different from Paxos?

Expected answer points:

- Different presentation/protocol structure, same broad consensus objective.
- Raft explicitly organizes leader and log behavior for understandability.
- Practical variants of both use stable leaders and majority quorums.

### 8. Is a majority write enough to implement consensus?

Expected answer points:

- No.
- Terms/proposals, voting, log freshness, commit rules, recovery, and membership are required.

### 9. Does consensus provide exactly-once execution?

Expected answer points:

- No; response can be lost after commit.
- Retry may append duplicate command.
- Use client ID, request sequence/idempotency key, and cached result.

### 10. What happens when a majority is unavailable?

Expected answer points:

- New authoritative operations cannot commit.
- Safety remains.
- Restore connectivity/members or perform protocol-safe reconfiguration.

### 11. Consensus versus 2PC?

Expected answer points:

- Consensus replicates one decision/history.
- 2PC coordinates atomic commit among resource participants and may block.
- A reliable transaction coordinator may itself use consensus.

### 12. How do consensus systems scale?

Expected answer points:

- Partition data into many independent consensus groups.
- Each group has its own leader/quorum.
- Cross-group operations require extra transaction/workflow design.

