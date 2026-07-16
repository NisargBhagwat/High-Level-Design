# Write-Back Cache

## 1. What Write-Back Means

Write-back caching, also called write-behind, acknowledges a write after placing it in a cache or durable intermediate buffer, then persists it to the backing store asynchronously.

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Write-back cache/buffer
    participant D as Backing database

    A->>C: Write K=V
    C->>C: Accept as dirty/pending
    C-->>A: Success
    Note over A,C: Client response does not wait for database
    C-->>D: Persist later
    D-->>C: Commit acknowledgement
    C->>C: Mark clean/remove pending record
```

The write-back tier temporarily becomes part of the durability and ordering path, not merely a disposable read cache.

## 2. The Problem It Solves

Synchronous writes can be slow when backing storage has:

- High latency
- Limited write IOPS
- Expensive per-write transaction overhead
- Benefit from batching/coalescing
- Burstier ingress than sustainable write throughput

Write-back absorbs bursts, acknowledges quickly, and writes efficiently later.

## 3. Why It Is Riskier Than Write-Through

In write-through, the source is committed before success. In write-back, acknowledged data may exist only in the intermediate tier.

If that tier loses the pending write, the system loses an acknowledged operation.

Therefore a production write-back design needs:

- Durable write-ahead log or replicated queue
- Recovery/replay
- Per-key ordering/versioning
- Idempotent database writes
- Backpressure
- Monitoring of unflushed data
- Clear read semantics

An ordinary evictable cache is not enough.

## 4. Dirty Entries

A dirty entry contains a value newer than the backing store.

State:

```text
cache K = v12 (dirty)
database K = v11
```

It must not be evicted as though it were rebuildable until v12 is durably persisted or retained in another durable log.

## 5. Durability Levels

Possible acknowledgement points:

### Memory on One Node

- Fastest
- Process/node failure loses acknowledged writes
- Suitable only for explicitly lossy workloads

### Replicated Memory

- Survives one process/node failure under assumptions
- Power/correlated failure may lose data
- Async replication can still lose recent writes

### Durable Local Log

- Survives process restart
- Host/disk failure still matters

### Quorum-Replicated Durable Log

- Stronger acknowledged-write durability
- Higher latency and lower availability during quorum loss
- Starts resembling a messaging/primary-storage system

State exactly what "accepted" means.

## 6. A Safer Architecture

```mermaid
flowchart LR
    A["Application"] --> L[("Durable replicated write log")]
    L --> C[("Read cache / latest state")]
    L --> W["Write-behind workers"]
    W --> D[("Database")]
    D --> ACK["Persisted offset/checkpoint"]
```

The durable log preserves writes; the cache serves latest state; workers persist and checkpoint.

Calling this merely a cache can hide the fact that it is a storage pipeline.

## 7. Write Coalescing

Multiple updates to the same key can be collapsed:

```text
K=1, K=2, K=3 -> persist only K=3
```

Good when backing store needs only final state.

Unsafe when every transition matters:

- Ledger entries
- Audit history
- Inventory movements
- Notifications/events

For event semantics, preserve every event and order. For state semantics, coalescing can reduce writes.

## 8. Batching

Workers persist many keys/events in one batch or transaction.

Benefits:

- Fewer network round trips
- Better storage throughput
- Lower per-row overhead

Costs:

- Larger failure/retry unit
- More waiting before flush
- One bad item can affect batch
- Transaction lock/size pressure

Bound batch count, bytes, and maximum wait time.

## 9. Flush Triggers

Write-back can flush based on:

- Time interval
- Dirty entry count
- Total bytes
- Per-key age
- Memory pressure
- Explicit sync/barrier
- Shutdown/rebalance

Use multiple triggers:

```text
flush when 1,000 items OR 5 MB OR oldest item is 500 ms
```

This balances throughput and maximum persistence lag.

## 10. Ordering

For one key:

```text
v10 -> v11 -> v12
```

Retries and parallel workers can persist v12 then late v11, regressing the database.

Mitigations:

- Partition writes by key to one ordered worker.
- Include monotonic source version.
- Database update condition `stored_version < incoming_version`.
- Use idempotent upsert.
- Preserve sequence in durable log.

Wall-clock timestamps are not a safe ordering source across writers.

## 11. Idempotency

Worker can crash after database commit but before recording checkpoint. It will replay the write.

Database operation must be idempotent:

```sql
UPDATE projections
SET value = :value, version = :version
WHERE key = :key AND version < :version;
```

For event inserts, use unique event ID. For increments, store/deduplicate operation ID or transform into versioned absolute state where appropriate.

## 12. Read Semantics

During lag, database is older than cache.

Options:

### Read From Cache First

Returns latest accepted value, but cache/log must be available.

### Read From Database

May not observe acknowledged write yet.

### Version-Aware Read

Client carries accepted version; read waits/uses cache until source reaches it.

### Read-Your-Writes Session

Writer's session uses cache/overlay while others may see database lag.

The API must not claim durable database visibility at acknowledgement if persistence is asynchronous.

## 13. Cache Miss for Dirty Data

If the read cache evicts a dirty value before database catches up, a database fallback returns old state.

Solutions:

- Dirty state is pinned until persisted.
- Durable log/latest-state index can reconstruct current value.
- Separate evictable read cache from non-evictable pending-write store.
- Read path checks pending version before source.

Never let ordinary eviction discard the only latest acknowledged copy.

## 14. Backpressure

If incoming rate exceeds database flush rate, backlog grows without bound.

Track:

- Pending item count/bytes
- Oldest unflushed age
- Log disk usage
- Flush throughput versus ingress

When thresholds are reached:

- Slow/reject new writes
- Reduce non-critical traffic
- Scale writers/database where possible
- Stop coalescing-incompatible work from overwhelming pipeline
- Preserve headroom for retries/recovery

A write buffer can absorb bursts, not an infinite sustained overload.

## 15. Failure: Cache Node Crashes

If only memory held data, acknowledged writes are lost.

With durable replicated log:

- New worker replays from last committed checkpoint.
- Read cache rebuilds latest state.
- Duplicate persistence is handled idempotently.

Recovery time and backlog must be capacity-tested.

## 16. Failure: Database Unavailable

Write-back can continue temporarily while buffer has capacity and durability.

Benefits:

- Hides short database outage from clients.

Risks:

- Backlog fills storage.
- Recovery creates a large flush surge.
- Long outage exceeds retention/capacity.
- Source-dependent validation cannot run.

Define maximum outage absorption window and behavior at capacity.

## 17. Failure: Poison Record

One malformed or constraint-violating record may fail repeatedly.

Design:

- Classify permanent versus transient failure.
- Isolate item from batch.
- Quarantine/dead-letter with original identity/version.
- Alert and provide repair/redrive.
- Do not advance checkpoint past it unless gap semantics are safe.

## 18. Failure: Partial Batch Commit

If database supports atomic transaction, batch either commits or rolls back. Large transactions may be expensive.

If partial success is possible:

- Record per-item result.
- Retry only failed items with same IDs.
- Do not duplicate successful effects.
- Preserve per-key ordering.

## 19. Shutdown and Rebalancing

Graceful shutdown can flush, but correctness cannot depend on graceful termination.

During partition reassignment:

- Stop old worker authority using epochs/fencing.
- New worker resumes from durable checkpoint.
- Prevent concurrent workers applying same key out of order.
- Idempotency handles replay.

## 20. Example: View Counter

Requirements:

- Extremely high write rate.
- Small loss may be acceptable.
- Exact real-time value is not financial.

Design:

- Increment local/distributed counters.
- Periodically batch deltas to database.
- Use operation interval/worker ID to deduplicate flushes.
- Approximate display uses cache.

This may accept weaker durability for performance.

## 21. Example: User Preferences

If user expects durable success, use a durable replicated log before acknowledgement.

- Accepted update has key, version, user ID.
- Cache shows latest version immediately.
- Worker conditionally upserts database.
- User reads from cache/version-aware path until persisted.
- Reconciliation compares log and database.

This is significantly more complex than synchronous database write. Use only if latency/throughput justifies it.

## 22. Example: Metrics Aggregation

Agents write counters to an in-memory/replicated buffer, aggregate by time bucket, and flush compressed batches to a time-series store.

Appropriate because:

- Updates are mergeable.
- Batching is efficient.
- Some bounded loss may be acceptable or log can make it durable.

Do not apply identical loss assumptions to billing metrics without durable design.

## 23. Write-Back Versus Event Queue

A durable write-back cache and event log can look similar.

Difference of emphasis:

- Cache emphasizes latest keyed state/read acceleration.
- Queue/log emphasizes ordered durable events and consumer processing.

If every write must be durably retained and replayed, using a proven message log plus materialized cache is often clearer than inventing cache persistence.

## 24. Write-Back Versus Write-Through

| Aspect | Write-through | Write-back |
|---|---|---|
| Acknowledge | After backing store | Before backing store |
| Write latency | Higher | Lower |
| Database lag | Minimal at success | Explicit |
| Data-loss risk | Lower | Depends on buffer durability |
| Batching/coalescing | Limited | Strong benefit |
| Complexity | Moderate | High |
| Backpressure requirement | Normal | Critical |

## 25. Capacity Planning

If ingest is `10 MB/s` and database outage absorption target is 30 minutes:

```text
minimum raw backlog = 10 MB/s * 1,800 s = 18 GB
```

Then add:

- Replication copies
- Index/metadata overhead
- Headroom
- Recovery writes while new traffic continues
- Safety margin

Recovery throughput must exceed incoming rate, or backlog never drains.

## 26. Observability

- Acknowledged-but-unpersisted count/bytes
- Oldest dirty age
- Flush throughput and latency
- Ingress/egress rate
- Retry and permanent failure count
- Database version lag
- Log utilization and retention headroom
- Coalescing ratio
- Batch size and partial failures
- Replay/recovery duration
- Data-loss/reconciliation discrepancies
- Read hits served from dirty state

Oldest unflushed age is often more meaningful than queue length alone.

## 27. Common Misconceptions

### "Write-back is just Redis plus a background job"

Only if data loss, ordering, retry, eviction, and backlog are safely handled.

### "Replication makes pending writes durable"

Depends on synchronous acknowledgement, failure domains, and persistence semantics.

### "The database is source of truth immediately"

It is intentionally behind until flush. Read contract must acknowledge that.

### "Coalescing updates is always safe"

Not when every event/transition has business meaning.

### "A buffer solves unlimited overload"

It only absorbs bounded bursts/outages. Sustained imbalance requires backpressure or more capacity.

### "Graceful shutdown flush prevents loss"

Crashes are not graceful; durability must exist before acknowledgement.

## 28. Design Checklist

- Why is synchronous write insufficient?
- What exactly is durable before acknowledgement?
- Can pending data be evicted?
- What is per-key ordering/version rule?
- Are persistence operations idempotent?
- Can updates be coalesced without losing meaning?
- What are batch triggers and maximum lag?
- How are reads served before database catches up?
- What happens when database is down?
- What backlog capacity/outage window is supported?
- How is backpressure applied?
- How are poison records and partial batches handled?
- How does recovery/rebalancing fence old workers?

## 29. AWS Example Without Product Dependence

A system could acknowledge writes after appending to a durable Kinesis-style log, maintain latest values in ElastiCache, and asynchronously batch them into a database. At that point the log, not the evictable cache, protects acknowledged writes. AWS services implement components; ordering, idempotency, backpressure, and read semantics remain architectural obligations.

## 30. Interview Summary

- Write-back acknowledges before backing-store persistence and flushes asynchronously.
- It reduces write latency and enables batching/coalescing.
- The intermediate tier becomes part of the durability path.
- Dirty values cannot be lost through eviction/failover.
- Use durable replicated log, idempotent writes, per-key ordering, and checkpoints.
- Database can lag, so read-your-writes/current-state behavior must be explicit.
- Backpressure is mandatory when flush rate falls behind ingest.
- It suits mergeable/high-throughput state but is much more complex than write-through.

## 31. Popular Interview Questions

### 1. What is write-back caching?

Expected answer points:

- Accept write in cache/buffer, acknowledge, persist backing store later.
- Lower write latency and batching.
- Creates acknowledged unpersisted state.

### 2. Main risk of write-back?

Expected answer points:

- Loss of acknowledged dirty writes if buffer fails.
- Requires durable replication/log and recovery.

### 3. How do you preserve write order?

Expected answer points:

- Partition by key, monotonic versions, conditional DB update, ordered log.
- Do not use raw wall clock alone.

### 4. How do retries remain safe?

Expected answer points:

- Stable event/request ID, idempotent upsert, version condition.
- Worker may replay after commit-before-checkpoint crash.

### 5. What is write coalescing?

Expected answer points:

- Collapse many state updates to latest value.
- Safe only when intermediate transitions have no required meaning.

### 6. How are reads served before flush?

Expected answer points:

- Read latest cache/pending state or use minimum version.
- Database alone may be stale.
- Dirty data must not be evicted.

### 7. What happens if database stays down?

Expected answer points:

- Durable backlog grows until capacity.
- Apply backpressure/reject before overflow.
- Recovery throughput must exceed ingress.

### 8. Write-back versus write-through?

Expected answer points:

- Through waits for database, back acknowledges earlier.
- Back is lower latency but higher durability/ordering/backpressure complexity.

### 9. Is Redis persistence enough for write-back?

Expected answer points:

- Depends on acknowledgement, replication, fsync, failover, eviction, and loss contract.
- A proven durable log may be clearer.

### 10. What metrics matter most?

Expected answer points:

- Oldest unflushed age, pending bytes, ingress/flush rate, retries, log capacity, version lag, reconciliation errors.

