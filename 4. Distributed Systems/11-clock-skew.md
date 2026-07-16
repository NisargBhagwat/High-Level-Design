# Clock Skew in Distributed Systems

## 1. The Core Problem

Every machine has its own physical clock. These clocks do not advance at exactly the same rate and are corrected independently.

**Clock skew** is the difference between clock readings on different nodes at the same real instant.

```text
Real instant:          T
Node A wall clock:     10:00:00.120
Node B wall clock:     09:59:59.870
Observed skew:         250 ms
```

In one process, a timestamp often seems like a natural ordering source. Across machines, wall-clock timestamps can misorder events and break leases, conflict resolution, expiry, and metrics.

## 2. Why Physical Clocks Drift

Hardware oscillators run at slightly different rates because of:

- Manufacturing variation
- Temperature
- Power conditions
- Virtualization pauses
- Hardware quality

Clock synchronization services periodically correct local time, but they cannot make all clocks perfectly equal at every instant.

## 3. Skew Versus Drift

- **Skew/offset:** difference between clocks at a particular instant.
- **Drift:** difference in the rate at which clocks advance.

If one clock gains 20 milliseconds per hour relative to another, skew grows until synchronization adjusts it.

## 4. Wall Clock Versus Monotonic Clock

### Wall Clock

Represents calendar time, such as Unix time or UTC.

Uses:

- Audit timestamps
- User-visible dates
- Certificate validity
- Scheduled calendar events

It may jump or be adjusted by synchronization.

### Monotonic Clock

Measures elapsed duration and does not move backward during normal process execution.

Uses:

- Timeouts
- Latency measurement
- Retry deadlines
- Lease-renewal intervals within one process

A monotonic clock is not globally comparable across machines and usually has an arbitrary origin.

Rule:

```text
Use monotonic time for durations.
Use wall time for human/calendar meaning.
Do not use unsynchronized wall time as a global event order.
```

## 5. Clock Synchronization

Protocols such as NTP estimate offset using network messages and adjust clocks by stepping or gradually slewing them.

Limitations:

- Network delay is asymmetric and variable.
- Synchronization server may be unreachable.
- Virtual machines can pause.
- Correction has finite accuracy.
- Misconfiguration can create large jumps.

Clock sync reduces uncertainty; it does not eliminate it.

## 6. Event Ordering Failure

Two events happen in causal order:

1. Node A publishes order-created.
2. Node B receives it and publishes order-confirmed.

Because B's clock is behind:

```text
order-created:   timestamp 10:00:00.500
order-confirmed: timestamp 10:00:00.200
```

Sorting by wall-clock timestamp places the effect before its cause.

Use sequence numbers, log offsets, or logical clocks for ordering.

## 7. Last-Write-Wins Failure

Two replicas use physical timestamps:

```text
Replica A clock is +500 ms
A writes name="old-intent" at timestamp 1000

Replica B clock is correct
B later writes name="new-intent" at timestamp 700
```

LWW selects A's older real-world write because its timestamp is larger.

LWW provides deterministic selection under its timestamp rule, not guaranteed preservation of real-time or user intent.

## 8. Lease and Lock Failure

If client A believes a lease expires at its wall time `10:00:30`, while the lock service and client B use different clocks, ownership intervals may be interpreted inconsistently.

Safer approaches:

- Let the authoritative lock service evaluate expiry using its own timeline.
- Use monotonic elapsed time within each process.
- Keep conservative drift margins.
- Use fencing tokens so stale owners cannot write.
- Treat renewal timeout as loss of authority.

Never base strict mutual exclusion only on clients comparing wall-clock expiry timestamps.

## 9. TTL and Expiration

Distributed TTL may be evaluated by:

- Storage server that owns the record
- Leader timestamp embedded in log
- Client-provided wall time
- Background cleanup process

Server-authoritative TTL is easier to reason about than trusting arbitrary client clocks.

Even after logical expiry:

- Physical deletion may happen later.
- Stale replicas may still expose data.
- Business logic should check expiry explicitly if it matters.
- Tombstones/versioning may be required to prevent resurrection.

## 10. Authentication and Security Effects

Clock skew can affect:

- JWT `exp`, `nbf`, and `iat` checks
- TLS certificate validity
- Signed-request timestamp windows
- One-time code validity
- Replay-protection windows

Systems often allow a small bounded tolerance, but excessive tolerance increases replay/validity risk. Monitor clock health rather than hiding large skew with a large grace period.

## 11. Metrics and Tracing Effects

Cross-service traces use timestamps from many machines. Skew can show:

- Negative duration
- Child span before parent
- Response before request
- Incorrect queue time

Mitigations:

- Use monotonic time for local span durations.
- Preserve causal parent/child relationships.
- Synchronize hosts and expose clock-offset metrics.
- Avoid relying only on timestamps for event order.

## 12. Logical Clocks

Logical clocks order events based on communication rather than physical time.

They capture the **happened-before** relation:

- Events in one process follow program order.
- Sending a message happens before receiving it.
- The relation is transitive.

If neither `A -> B` nor `B -> A`, events may be concurrent.

## 13. Lamport Clocks

Each process maintains counter `L`:

1. Increment before a local event.
2. Include `L` in messages.
3. On receive, set `L = max(local, received) + 1`.

```mermaid
sequenceDiagram
    participant A as Node A
    participant B as Node B

    Note over A: L=4
    A->>B: message with L=5
    Note over B: local L=2
    Note over B: receive -> max(2,5)+1 = 6
```

Property:

```text
If event A happened before B, then L(A) < L(B).
```

The reverse is not necessarily true. `L(A) < L(B)` does not prove causality; concurrent events can receive ordered Lamport values.

A node ID can break ties to produce a deterministic total order, but that total order is not real time.

## 14. Vector Clocks

Each participant maintains a vector of counters.

Example for nodes A and B:

```text
A version: [3,1]
B version: [2,4]
```

Comparison:

- `V1 <= V2` component-wise and at least one lower means `V1` happened before `V2`.
- If one vector is higher in some components and lower in others, versions are concurrent.

Benefits:

- Detects concurrency.
- Useful for conflict-aware replication.

Costs:

- Metadata grows with participants.
- Dynamic membership and compaction are complex.
- It does not directly provide human time.

## 15. Hybrid Logical Clocks

A hybrid logical clock (HLC) combines:

- Approximate physical timestamp
- Logical counter for ties/backward movement

It provides timestamps close to wall time while preserving causal ordering properties under the algorithm.

Uses:

- Version ordering
- Distributed transactions
- Snapshot timestamps
- Easier operational interpretation than pure counters

HLC still requires implementation rules and does not make physical clocks perfectly accurate.

## 16. Bounded-Uncertainty Time

Some systems expose physical time as an interval:

```text
actual time is within [earliest, latest]
```

To ensure real-time ordering, a transaction may wait until the uncertainty interval has passed before making a commit externally visible.

This converts measured/bounded clock uncertainty into a consistency protocol at the cost of wait latency and specialized time infrastructure.

The interview lesson is that correctness comes from accounting for uncertainty, not assuming zero skew.

## 17. Database Timestamp Problems

### Auto-Generated `updated_at`

Safe for display/audit on one database authority, but not necessarily a conflict version across multi-writer regions.

### Cross-Node ID Generation

Time-based IDs can collide or become non-monotonic if clocks move backward. Include node/sequence components and handle rollback.

### Snapshot and Transaction Order

Use database-assigned transaction/log timestamps rather than application-server wall clocks for correctness.

### Data Retention

Base expiry on authoritative ingestion/event semantics and account for late data, rather than blindly trusting producer clocks.

## 18. Example: Order Events

Bad design:

- Consumers sort order events by producer `created_at`.
- Different service clocks skew.
- `SHIPPED` can be applied before `PAID` or older events can overwrite newer state.

Better design:

- Route one order's events to one ordered partition.
- Assign per-order sequence number or aggregate version.
- Consumer accepts only next valid transition/version.
- Wall time remains display/audit metadata.

## 19. Example: Distributed Cache Expiry

If application nodes calculate absolute expiry using their clocks, identical TTL requests may produce inconsistent expiration.

Better:

- Send a duration to the cache.
- Let cache authority evaluate elapsed TTL.
- Add jitter to avoid synchronized expiry.
- Treat cache TTL as freshness/performance behavior, not an authoritative business deadline.

For legal expiration or reservation validity, the source of truth evaluates the deadline.

## 20. Example: Snowflake-Style IDs

A time-based distributed ID may combine:

```text
timestamp bits | worker ID | per-time-unit sequence
```

Benefits:

- Unique without central round trip
- Roughly time sortable

Clock rollback problem:

- New timestamp may be lower than previous.
- ID order may regress or collide if sequence resets.

Mitigations include waiting, using stored last timestamp, rejecting generation, logical increment, or changing worker epoch. Exact behavior must be designed.

## 21. Retry and Deadline Design

Use an absolute deadline propagated across services carefully:

- At ingress, derive remaining budget.
- Each hop uses local monotonic elapsed time.
- Do not reset full timeout at every retry/hop.
- Reserve time for upstream response.

If absolute wall timestamps cross machines, allow only known bounded skew or pass relative budget while accounting for transport elapsed time.

## 22. Monitoring Clock Health

Track:

- Estimated offset from trusted time source
- Synchronization status
- Frequency/rate adjustments
- Clock steps
- Stratum/source health if applicable
- Nodes exceeding skew threshold
- Token/certificate validation failures caused by time
- Negative trace durations
- Lease anomalies

Remove severely skewed nodes from sensitive coordination until corrected.

## 23. Common Misconceptions

### "NTP makes clocks identical"

No. It reduces and estimates offset; uncertainty remains.

### "Unix timestamps provide a global total order"

No. Equal timestamps, skew, and clock adjustments violate that assumption.

### "Monotonic clocks are synchronized"

No. They are useful for local duration, not cross-machine comparison.

### "The highest timestamp is the latest real event"

Not necessarily across nodes.

### "Fencing tokens can be wall-clock timestamps"

Only if strict monotonic uniqueness is guaranteed by an authority; consensus/database sequence tokens are safer.

### "Clock skew only affects logging"

It can break leases, security windows, conflict resolution, IDs, retention, and ordering.

## 24. Design Guidelines

- Use monotonic clocks for elapsed time and timeouts.
- Use synchronized wall clocks for display/audit, with known uncertainty.
- Use log positions, versions, or logical clocks for correctness ordering.
- Let authoritative services evaluate leases and business expiry.
- Add fencing tokens to lease-protected writes.
- Avoid client timestamps for LWW of important data.
- Use per-key/aggregate sequence numbers for state machines.
- Design time-based IDs for rollback and duplicate worker IDs.
- Monitor clock offset and quarantine unhealthy nodes.
- Test backward jumps, long pauses, and delayed messages.

## 25. AWS Example Without Product Dependence

Instances can synchronize against a reliable time source, but application design should still use database versions for order transitions and monotonic timers for local deadlines. A lease-protected worker includes a database-generated fencing token. AWS time synchronization reduces skew; it does not replace ordering protocols.

## 26. Interview Summary

- Physical clocks on different machines are never perfectly synchronized.
- Skew is offset; drift is rate difference.
- Wall clocks can jump and are for calendar time.
- Monotonic clocks are for local durations, not global comparison.
- Timestamps alone cannot safely order distributed events.
- Lamport clocks preserve happened-before implication; vector clocks detect concurrency.
- HLC combines approximate physical time with logical ordering.
- Leases need drift assumptions and fencing.
- Sequence/version/log order should protect business state transitions.

## 27. Popular Interview Questions

### 1. What is clock skew?

Expected answer points:

- Difference between node clock readings at the same real instant.
- Caused by oscillator drift and imperfect synchronization.
- Can misorder events and break time-based logic.

### 2. Clock skew versus clock drift?

Expected answer points:

- Skew is current offset.
- Drift is difference in running rate.
- Drift causes skew to grow between corrections.

### 3. Wall clock versus monotonic clock?

Expected answer points:

- Wall clock represents calendar time and may be adjusted.
- Monotonic clock measures local elapsed duration and does not move backward normally.
- Monotonic values are not globally comparable.

### 4. Why is LWW risky with physical timestamps?

Expected answer points:

- Skew can make an older real event have a larger timestamp.
- Concurrent intent may be discarded.
- Prefer versions, causal metadata, or domain merge.

### 5. What is a Lamport clock?

Expected answer points:

- Logical counter advanced locally and on receive.
- If A happened before B, `L(A) < L(B)`.
- Reverse does not prove causality.

### 6. What is a vector clock?

Expected answer points:

- Per-participant counters.
- Component comparison distinguishes causally ordered from concurrent versions.
- Metadata/membership cost grows.

### 7. What is a hybrid logical clock?

Expected answer points:

- Approximate physical component plus logical counter.
- Preserves useful causal ordering while remaining near wall time.
- Still needs protocol and clock-health assumptions.

### 8. How does skew affect distributed locks?

Expected answer points:

- Owners may disagree about lease expiry.
- Evaluate expiry at authority, use monotonic duration/margins, and fence stale owners.

### 9. How should distributed events be ordered?

Expected answer points:

- Per-key sequence/log offset or logical/causal metadata.
- Use producer timestamp for display, not sole correctness order.

### 10. Does NTP solve clock skew?

Expected answer points:

- It reduces and estimates skew but cannot eliminate uncertainty.
- Monitor offset and design algorithms that tolerate bounds/jumps.

