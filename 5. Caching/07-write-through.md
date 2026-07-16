# Write-Through Cache

## 1. What Write-Through Means

In write-through caching, every accepted write is synchronously written to the cache and the backing store before the operation is considered successful according to the implementation's contract.

Conceptual architecture:

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Cache layer
    participant D as Backing store

    A->>C: Write K=V
    C->>D: Persist K=V
    D-->>C: Commit success
    C->>C: Store/update cached V
    C-->>A: Success
```

The defining idea is that the write path keeps cache and durable store updated synchronously rather than waiting for a later cache miss.

## 2. Terminology Caveat

Two architectures are often called write-through:

### Cache-Managed Write-Through

Application writes through a cache/data-access layer that synchronously persists to backing store.

### Application Dual Write

Application writes database and cache itself before returning.

The second does not create atomicity. It is two distributed writes with partial-failure risk. In interviews, state the exact ordering and failure behavior rather than relying on the label.

## 3. The Problem Before Write-Through

Cache-aside writes often invalidate a key. The next read misses and pays source latency.

For read-after-write-heavy data:

- Cache repeatedly becomes cold after updates.
- Hot-key invalidation can cause stampede.
- Writer may not see updated value if stale cache survives.

Write-through keeps the cache warm with the new value as part of the write path.

## 4. Benefits

- Cache contains newly written value immediately after successful write path.
- Fewer read misses after writes.
- Can improve read-your-writes behavior.
- Central cache layer can standardize serialization and persistence.
- Source remains durable if acknowledgement waits for its commit.
- Easier read path than write-back because source is already updated.

## 5. Costs and New Problems

- Higher write latency from cache plus backing-store work.
- Every write consumes cache even if never read.
- Cache and database partial failures.
- Multiple cached views may not be updated together.
- Cache memory churn from write-heavy cold data.
- Write throughput limited by synchronous backing store.
- Ordering/concurrent-write issues remain.

## 6. Ordering Option: Database Then Cache

```mermaid
sequenceDiagram
    participant A as Application
    participant D as Database
    participant C as Cache

    A->>D: Commit value v9
    D-->>A: Success
    A->>C: SET value v9
    C-->>A: Success
    A-->>A: Return success
```

Failure after database commit but before cache update leaves stale/missing cache.

Mitigations:

- Retry cache write.
- Invalidate instead of trusting stale key.
- Include source version.
- Outbox/CDC repairs cache asynchronously.
- Read path validates version where strict.

Database remains correct; cache may temporarily be wrong.

## 7. Ordering Option: Cache Then Database

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Cache
    participant D as Database

    A->>C: SET value v9
    C-->>A: Success
    A->>D: Persist value v9
    D-->>A: Failure
```

Now cache exposes value that never committed to source.

This is dangerous unless the cache layer can roll back safely or does not expose uncommitted data. Ordinary application dual-write should generally commit durable source first.

## 8. True Cache-Layer Write-Through

A storage/cache product may own the backing-store adapter:

1. Cache receives write.
2. It synchronously invokes store writer.
3. Store confirms.
4. Cache makes value visible/returns success.

This centralizes policy but still needs answers:

- What if process crashes between store commit and cache visibility?
- Are retries idempotent?
- What consistency exists across cache nodes?
- Is write order preserved per key?
- What if store latency spikes?

## 9. Atomicity Boundary

Unless cache and store are one transactional system, there is no atomic commit across both.

Practical design accepts:

- Database is correctness boundary.
- Cache can be repaired/rebuilt.
- Versioned writes prevent stale overwrite.
- A durable event/outbox restores eventual cache state.

Do not use cache value as proof that the database transaction committed.

## 10. Concurrent Write Race

```mermaid
sequenceDiagram
    participant W1 as Writer 1
    participant D as Database
    participant W2 as Writer 2
    participant C as Cache

    W1->>D: Commit v10
    W2->>D: Commit v11
    W2->>C: SET v11
    W1->>C: SET v10 arrives late
    Note over C: Cache regresses to v10
```

Use:

- Cache conditional set by monotonic source version
- Per-key ordered write stream
- Invalidate on update rather than blind set
- Compare-and-set at cache
- Key includes version and a pointer/generation changes atomically

Wall-clock timestamps are unsafe version order across nodes.

## 11. Cache Write Failure

After database success, cache may be unavailable.

Choices:

### Fail the API Write

Misleading: durable update committed but client sees failure and may retry.

Requires idempotency and status semantics.

### Return Success and Repair Cache

Usually appropriate when cache is only performance optimization.

- Delete/invalidate best-effort.
- Enqueue repair.
- TTL/version protects stale window.

### Roll Back Database

Only possible within carefully designed transaction before external commit; normally undesirable for a cache dependency.

## 12. Database Write Failure

The operation must not leave a visible authoritative cache-only value.

If cache was written first:

- Remove/restore cache value conditionally.
- Prevent readers seeing uncommitted entry.
- Use pending state not exposed as committed.

This is why source-first or cache-managed transaction semantics are preferred.

## 13. Read Path

After a successful write-through:

- Cache hit returns current written value for that key/version.
- Eviction still causes source miss.
- Cache failover can lose recent entry.
- Other derived/list keys may remain stale.
- Replica/source concurrent writes can still invalidate assumptions.

Write-through does not mean every possible cached query view is instantly consistent.

## 14. Write Allocation

Write-through commonly allocates a cache entry on every write.

This can be wasteful for:

- One-time logs
- Cold user records
- Bulk imports
- High-cardinality write-only data

Options:

- Cache only selected entity types.
- Admission based on read frequency.
- Use write-around: write database but do not populate cache.
- Keep short TTL for uncertain popularity.

## 15. Write-Around Contrast

Write-around writes directly to source and bypasses cache. Existing cache is invalidated.

Advantages:

- Avoids polluting cache with write-only/cold data.

Cost:

- First later read misses.

Cache-aside with invalidate-on-write is a common write-around-like approach.

## 16. Partial Cached Objects

If cache stores a projection:

```json
{
  "productId": 42,
  "name": "...",
  "price": 500,
  "rating": 4.7
}
```

one write service may know new price but not latest rating. Blindly reconstructing the object can overwrite fresh fields with stale ones.

Options:

- Invalidate projection.
- Fetch canonical row after commit.
- Store fields separately only if consistency/atomicity is understood.
- Build projection from event stream/materialized view.

## 17. Multi-Key Invariants

Updating entity key does not update:

- Category lists
- Search results
- Aggregated counters
- Recommendations
- CDN/browser copies

These derived views may update asynchronously. Name each cache's freshness rather than saying "write-through keeps everything consistent."

## 18. TTL With Write-Through

TTL is still needed:

- Bounds stale entries after failed updates/invalidation.
- Reclaims cold values.
- Handles source changes bypassing write-through path.
- Limits schema migration residue.

Write-through reduces cold reads after writes but does not remove eviction or expiry.

## 19. Source Changes Outside the Path

If admin scripts, batch jobs, or another service update the database directly, cache remains stale.

Mitigations:

- Enforce one write service.
- CDC invalidation/update.
- Database triggers/outbox where appropriate.
- TTL and version validation.
- Operational rule forbidding bypass.

All mutation paths must participate in cache coherence.

## 20. Example: User Preferences

Requirements:

- Reads vastly outnumber writes.
- User expects immediate own update.
- Database remains authoritative.

Flow:

1. Validate request.
2. Commit preference with version `18`.
3. Set cache value only if incoming version is newer/equal.
4. Return updated representation/version.
5. If cache set fails, return durable success and enqueue repair.

Other instances read warm cache. TTL protects rare repair failure.

## 21. Example: Product Price

Browsing can use write-through cached price, but checkout should validate current authoritative price and promotion rules.

Why:

- CDN/browser caches may still be stale.
- Cache update can fail.
- Price may depend on customer/time/currency.

Write-through improves display freshness; it does not replace authoritative transaction validation.

## 22. Example Pseudocode

```js
async function updatePreference(userId, input) {
  const saved = await preferencesRepository.update(userId, input);
  const key = `preferences:${userId}:v1`;

  try {
    await cache.setIfVersionNotOlder(key, {
      version: saved.version,
      value: saved,
    }, { ttlSeconds: 3600 });
  } catch (error) {
    await cacheRepairOutbox.enqueue({
      key,
      minimumVersion: saved.version,
    });
  }

  return saved;
}
```

The version-conditional operation must be atomic in the cache implementation. Otherwise an older writer can still win.

## 23. Performance

Write latency roughly includes:

```text
database commit + cache operation + application coordination
```

Pipelining does not make two independent systems atomic. Async repair can remove cache from critical path while retaining eventual warming, but then the pattern is no longer fully synchronous write-through.

Measure p99 of both dependencies and total write path.

## 24. Availability

If cache must succeed before API success, cache outage makes writes unavailable even though database is healthy.

For a performance cache, this is usually the wrong coupling. Prefer source commit success with cache repair.

If cache is itself the authoritative interface, its durability/availability contract must be treated as primary storage.

## 25. Metrics

- Write-through total latency
- Database and cache component latency
- Partial success: DB committed/cache failed
- Repair queue age/backlog
- Version-regression rejections
- Cache allocation and immediate eviction
- Read hit rate after write
- Bypass mutation detection
- Stale cache incident count
- Write amplification

## 26. Benefits Versus Cache-Aside

| Aspect | Write-through | Cache-aside invalidate |
|---|---|---|
| Cache after write | Warm | Usually absent until read |
| Write latency | Higher | Lower cache work, though invalidation occurs |
| Cold-data pollution | Higher | Only read data cached |
| Dual-write complexity | High | Invalidation complexity |
| Read-after-write | Better with versions | Needs response/bypass/version handling |
| Next read | Usually hit | Miss |

## 27. Common Misconceptions

### "Write-through makes cache and database atomic"

Not unless one system truly provides a shared transaction/commit protocol.

### "Write cache first is fastest and safe"

It can expose data that database later rejects.

### "If database write succeeds, failing API because cache failed is harmless"

Client may retry an already committed operation. Idempotency is required.

### "Write-through removes TTL"

TTL still handles cold data, bypass writes, failed repair, and memory pressure.

### "All reads become strongly consistent"

Other replicas, list/query caches, CDN/browser layers, and concurrent ordering can remain stale.

## 28. Design Checklist

- Who owns write-through: cache layer or application?
- What is the exact write order?
- What makes the database write committed?
- Can cache expose uncommitted value?
- What happens if DB succeeds and cache fails?
- Are retries idempotent?
- How are concurrent versions ordered?
- Can older writer overwrite newer cache entry?
- Are projections/lists invalidated too?
- Do all mutation paths use this layer?
- Is every written record worth caching?
- What TTL and repair mechanism exist?

## 29. AWS Example Without Product Dependence

An application may synchronously commit a user preference to Amazon RDS and update an ElastiCache entry with the database version. Failed cache updates go to a durable repair path. This is application-managed write-through behavior, not an atomic transaction across RDS and Redis.

## 30. Interview Summary

- Write-through synchronously keeps cache and backing store updated on writes.
- Clarify cache-managed write-through versus application dual write.
- It keeps reads warm and can improve read-your-writes.
- It increases write latency and may cache unread data.
- Cache and database are usually not atomic; source-first plus versioned repair is safer.
- Concurrent writes need monotonic versions/conditional cache updates.
- TTL and invalidation remain necessary for bypass paths and failures.
- Do not fail a committed business write casually because an optional cache update failed.

## 31. Popular Interview Questions

### 1. What is write-through caching?

Expected answer points:

- Write updates cache and backing store synchronously before success contract.
- Cache remains warm after write.
- Clarify exact owner/order.

### 2. What problem does write-through solve?

Expected answer points:

- Avoids cold miss immediately after writes.
- Improves read-heavy/read-after-write workloads.

### 3. Main disadvantage?

Expected answer points:

- Higher write latency and dual-system partial failures.
- Caches unread/cold writes and adds write amplification.

### 4. Should you write cache or database first?

Expected answer points:

- Ordinary dual-write: durable source first to avoid exposing uncommitted data.
- Then versioned cache update/repair.
- A true cache-managed layer may define stronger sequencing.

### 5. What if database succeeds but cache update fails?

Expected answer points:

- Database remains authoritative.
- Retry/repair or invalidate; TTL/version bounds staleness.
- Avoid misleading non-idempotent client retry.

### 6. How do concurrent writes create stale cache?

Expected answer points:

- Older writer's cache set can arrive after newer writer.
- Use source versions and atomic conditional set/order.

### 7. Write-through versus write-back?

Expected answer points:

- Write-through waits for backing-store persistence.
- Write-back acknowledges cache/buffer first and persists later.
- Write-back is faster but risks loss/lag and needs durable queue.

### 8. Write-through versus cache-aside?

Expected answer points:

- Write-through warms every write, higher write cost.
- Cache-aside loads on demand and commonly invalidates on write.

### 9. Does write-through provide strong consistency?

Expected answer points:

- Not automatically across independent systems/replicas/other caches.
- Need atomicity, ordering, read route, and all write paths defined.

### 10. When should write-through be avoided?

Expected answer points:

- Write-heavy/read-rare data, strict low write latency, many derived views, or unreliable dual-write boundary.

