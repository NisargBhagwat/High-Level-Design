# Leader Election

## 1. What Leader Election Is

Leader election is the process by which distributed nodes agree that one eligible node currently holds a special coordinating role.

The leader may:

- Order writes
- Assign work
- Schedule jobs
- Manage membership
- Coordinate locks or leases
- Publish authoritative metadata
- Run one active instance of a singleton task

The difficult part is not choosing a node once. It is maintaining **one valid authority across failures, delays, partitions, restarts, and stale messages**.

## 2. The Problem Before Election

If every replica acts as leader independently:

- Two primaries can accept conflicting writes.
- A scheduled payment job can run twice.
- Multiple controllers can assign the same resource.
- Metadata histories can diverge.

If leadership is configured manually:

- Failure recovery is slow.
- Human intervention increases RTO.
- Static configuration becomes stale.

Election automates authority transfer while preserving safety.

## 3. Safety and Liveness Goals

### Safety

At most one node is recognized as valid leader for the same term/epoch and protected resource.

More precisely, even if two nodes temporarily believe they are leaders, downstream systems must not accept commands from stale authority.

### Liveness

When enough healthy nodes can communicate, the system eventually elects a leader and resumes progress.

Safety prevents conflicting histories. Liveness prevents permanent unavailability.

## 4. Why Failure Detection Is Imperfect

Nodes use heartbeats and timeouts because a process cannot know whether another process has crashed or is merely slow/unreachable.

```mermaid
sequenceDiagram
    participant F as Follower
    participant L as Leader

    L-->>F: Heartbeat
    Note over L,F: Network delay or leader pause
    F->>F: Election timeout expires
    Note over F: Suspect leader failure
```

A timeout is suspicion, not proof. The old leader may still be running in another partition.

Therefore, election requires terms/epochs and quorum rules, not only "if heartbeat missing, become leader."

## 5. Terms, Epochs, and Generations

Each leadership period receives a monotonically increasing identifier:

```text
term 41: node A leader
term 42: node C leader
```

Nodes reject commands from lower terms.

Terms help:

- Distinguish old and new leaders
- Reject delayed stale messages
- Fence work started before failover
- Order election rounds

The term must come from a protocol or authority that prevents two conflicting leaders from both obtaining accepted current terms.

## 6. Majority-Based Election

In a three-node group, a candidate usually needs two votes.

```mermaid
flowchart TD
    A["Node A candidate, term 8"] --> B["Vote from A"]
    A --> C["Vote from B"]
    A --> D["No response from C"]
    B --> E["2 of 3: majority"]
    C --> E
    E --> L["A becomes leader for term 8"]
```

Any two majorities overlap. With one-vote-per-term rules, two candidates cannot both receive a majority in the same fixed configuration.

## 7. Basic Election Flow

1. Followers expect periodic leader heartbeats.
2. A follower's randomized election timeout expires.
3. It increments its term and becomes candidate.
4. It votes for itself and requests votes.
5. Voters grant at most one vote per term, subject to log/eligibility rules.
6. Candidate with majority becomes leader.
7. Leader sends heartbeats to establish authority.
8. A node seeing a higher term steps down.

This resembles Raft, but exact rules depend on the consensus protocol.

## 8. Why Randomized Timeouts Matter

If every follower starts election at exactly the same time, votes can split repeatedly.

Randomized timeouts reduce synchronized candidacy:

```text
node A timeout: 170 ms
node B timeout: 241 ms
node C timeout: 205 ms
```

Usually one candidate starts early enough to collect votes and send heartbeats before others time out.

New issue: timeout range must be comfortably above normal heartbeat/network delay, or unstable networks cause election churn.

## 9. Log Freshness and Eligibility

For a replicated log, not every healthy node is safe to lead. A stale node could overwrite or omit committed entries.

Election protocols include a freshness rule, such as comparing:

- Last log term
- Last log index
- Applied/committed position

Only a sufficiently up-to-date candidate receives votes.

This connects leader election to data safety, not merely process health.

## 10. Network Partition Scenario

Three nodes split `2 + 1`:

```mermaid
flowchart LR
    subgraph M["Majority partition"]
        B["B"] <--> C["C"]
    end
    subgraph m["Minority partition"]
        A["Old leader A"]
    end
    A -. "No communication" .-> B
```

- `B` and `C` can elect a new leader with majority.
- `A` may still believe it is leader.
- Consensus members reject `A`'s lower-term writes.
- External resources also need fencing if `A` can still reach them.

The minority cannot safely make progress, which is the CP choice.

## 11. Split Brain

Split brain means multiple nodes act as leader for the same resource.

Causes:

- Election without quorum
- Stale lease assumptions
- Incorrect failover automation
- Independent orchestration systems
- Network partition
- Restored snapshot with stale membership

Mitigations:

- Majority voting
- Monotonic terms
- Fencing tokens at the protected resource
- Single authoritative membership configuration
- Quorum-based promotion
- Testing partitions and delayed messages

## 12. Fencing the Old Leader

Stopping heartbeats does not instantly stop the old process. It might resume after a long pause and continue work.

Attach a monotonically increasing fencing token to every leader action:

```text
leader A token=71
leader B token=72
storage remembers highest token=72
late write from A token=71 -> rejected
```

Fencing converts stale leadership from a belief problem into an enforceable resource check.

## 13. Leader Lease

A lease grants leadership for a bounded time.

The leader must renew before expiry. Leases can reduce coordination for reads or singleton work.

Risks:

- Wall-clock skew
- Long process pauses
- Delayed renewal messages
- Old owner continuing after lease expiry

Use conservative timing, monotonic clocks for elapsed duration, and fencing tokens. TTL alone cannot prevent stale work already in progress.

## 14. Election Versus Service Discovery

Service discovery answers:

```text
Which instances exist and where are they?
```

Leader election answers:

```text
Which instance currently has authority for this role?
```

A registry can support election, but registering first is not safe without atomic compare-and-set/lease and fencing semantics.

## 15. Election Algorithms Conceptually

### Consensus-Based Election

- Majority vote
- Terms/epochs
- Log freshness rules
- Strong safety under the protocol assumptions
- Common for replicated state machines

### Bully Algorithm

- Highest-ID reachable process wins.
- Simple educational model.
- Assumes reliable knowledge/reachability patterns that are often awkward in real dynamic systems.

### Ring Election

- Election message circulates through a logical ring.
- Can choose highest ID.
- Ring maintenance and failures complicate real deployment.

### External Coordinator

- Nodes compete for a lease or ephemeral record in a consensus-backed service.
- Easier for application-level singleton tasks.
- Availability depends on coordinator.
- Protected resources still benefit from fencing.

For production, use a proven coordination service or database primitive rather than implementing a homegrown election protocol.

## 16. Example: Database Primary Failover

1. Followers stop receiving leader heartbeats.
2. Election timeout expires.
3. Up-to-date follower requests votes for a higher term.
4. Majority elects it.
5. New leader establishes log state.
6. Routing/discovery updates.
7. Clients retry ambiguous writes using idempotency keys.
8. Old leader rejoins as follower and repairs its log.

Important questions:

- Can acknowledged writes be missing from the new leader?
- How quickly do clients discover the new leader?
- Are stale connections rejected?
- What happens to in-flight transactions?

## 17. Example: Singleton Scheduled Job

Suppose one instance should run settlement every minute.

Unsafe:

```text
if no "running" flag:
    set flag
    run settlement
```

Two workers can race, and a crashed worker can leave the flag forever.

Safer design:

- Acquire time-bounded lease atomically.
- Receive fencing token.
- Settlement writes include token or use idempotent batch ID.
- Renew lease during long work.
- Stop if renewal/authority is lost.
- Make settlement itself idempotent because failover can repeat work.

Leader election reduces concurrency; idempotency handles uncertain handoff.

## 18. Leader Churn

Frequent elections cause:

- Write unavailability
- Connection resets
- Cache invalidation
- Retry storms
- Delayed replication
- Increased tail latency

Causes include:

- Election timeout too low
- CPU/GC pauses
- Network jitter
- Overloaded disk
- Unstable membership
- Bad health checks

Monitor election frequency and reason, not only whether a leader exists.

## 19. Failover Time

Approximate failover includes:

```text
detection timeout
+ election round
+ leader initialization/log repair
+ routing propagation
+ client reconnect/retry
```

Reducing timeout accelerates detection but increases false suspicions. Tune from measured p99 network and process pauses, with margin.

## 20. Membership Changes

Adding/removing voters changes majority definitions. Unsafe instantaneous replacement can create two disjoint majorities.

Use the protocol's safe reconfiguration mechanism, often an overlapping joint phase.

Operationally:

- Add learner/non-voter first.
- Let it catch up.
- Enter safe joint configuration.
- Promote/remove according to protocol.
- Avoid changing many voters at once.

## 21. Common Misconceptions

### "A heartbeat timeout means the leader is dead"

No. It only means the follower has not heard from it recently.

### "Only one node thinks it is leader"

Temporary dual belief can occur; accepted authority and fencing must remain singular.

### "Leader election prevents duplicate jobs"

Not completely. Handoff and timeout can repeat work; jobs still need idempotency.

### "The node with the highest ID is always safest"

Identity does not prove it contains the latest committed data.

### "A lock with TTL fully solves election"

An expired owner may continue running. Use fencing and idempotent effects.

## 22. Design Checklist

- What role is being elected and at what scope?
- What constitutes a valid majority?
- How are terms/epochs generated?
- How is candidate freshness checked?
- What happens during a network partition?
- How does an old leader lose write authority?
- Does the protected resource enforce fencing tokens?
- What is the failover timeline?
- How do clients discover and retry against a new leader?
- Are in-flight operations idempotent?
- How are membership changes performed?
- What election/churn metrics and alerts exist?

## 23. AWS Example Without Product Dependence

Application workers may use a consensus-backed coordination store to elect one scheduler. The winner receives a lease and increasing fencing token, while the job writes an idempotent execution ID to the authoritative database. AWS can host the nodes and coordination service, but election safety comes from quorum, terms, fencing, and retry-safe work.

## 24. Interview Summary

- Leader election assigns one current coordinating authority.
- Failure detection uses timeouts and can only suspect failure.
- Majority voting and one vote per term prevent two majority-elected leaders in one term.
- Terms/epochs distinguish authority generations.
- Replicated logs require freshness checks before a candidate can lead.
- Minority partitions cannot elect a majority leader.
- Old leaders must be fenced at protected resources.
- Leases require careful time assumptions and do not replace idempotency.
- Election recovers authority; it does not make all effects exactly once.

## 25. Popular Interview Questions

### 1. What problem does leader election solve?

Expected answer points:

- Select one coordinator/orderer among replicas.
- Automate failover.
- Prevent conflicting active authorities through protocol and fencing.

### 2. How is leader failure detected?

Expected answer points:

- Missing heartbeats and election timeout.
- Timeout is suspicion, not proof.
- Tune against network/process tail latency.

### 3. Why is majority voting used?

Expected answer points:

- Any two majorities overlap.
- With one vote per term, two candidates cannot both win the same term.
- Minority partition cannot establish authority.

### 4. What are terms or epochs?

Expected answer points:

- Monotonically increasing leadership generations.
- Higher term supersedes lower term.
- Used to reject stale messages/leaders.

### 5. What is split brain?

Expected answer points:

- Multiple nodes act as leader for the same resource.
- Can create conflicting writes.
- Prevent with quorum, terms, safe membership, and fencing.

### 6. Why are fencing tokens needed?

Expected answer points:

- Old leader may continue after pause or lease expiry.
- Resource accepts only tokens newer than any seen.
- TTL alone cannot stop stale in-flight work.

### 7. Why randomize election timeouts?

Expected answer points:

- Reduces simultaneous candidates and repeated split votes.
- Range must remain above normal delay.

### 8. Can any follower become leader?

Expected answer points:

- Only an eligible sufficiently current follower.
- Election compares log term/index or committed position.

### 9. Does leader election guarantee exactly-once scheduled jobs?

Expected answer points:

- No; handoff can repeat or overlap work.
- Use fencing and idempotent job execution IDs.

### 10. What determines failover time?

Expected answer points:

- Detection timeout, election, initialization/log repair, routing update, client reconnect/retry.
- Lower timeout risks false elections.
