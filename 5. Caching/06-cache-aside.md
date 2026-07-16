# Cache-Aside Pattern

## 1. What Cache-Aside Is

Cache-aside, also called lazy loading, makes the application responsible for reading and populating the cache.

Read flow:

1. Read cache.
2. If hit, return cached value.
3. If miss, read source database/service.
4. Put result in cache with TTL.
5. Return result.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Application
    participant K as Cache
    participant D as Database

    C->>A: Get product 42
    A->>K: GET product:42
    K-->>A: Miss
    A->>D: SELECT product 42
    D-->>A: Product v8
    A->>K: SET product:42=v8 TTL 300
    A-->>C: Product v8
```

The cache does not fetch the database itself; the application knows both systems.

## 2. The Problem It Solves

Reading every request from the source causes repeated query, I/O, CPU, and network cost.

Preloading every record into cache wastes memory on cold data.

Cache-aside loads only data that is actually requested, making it a practical default for read-heavy workloads.

## 3. Cache Hit

```mermaid
sequenceDiagram
    participant A as Application
    participant K as Cache

    A->>K: GET product:42
    K-->>A: Product v8
    Note over A: Return without database query
```

Hit latency includes cache network/serialization but avoids source work.

## 4. Cache Miss

A miss can occur because:

- Key never requested
- TTL expired
- Entry was invalidated
- Memory-pressure eviction
- Cache restarted/failed over
- Key format/version changed
- Wrong cache key dimension

Miss is normal. The source path must be correct and capacity-protected.

## 5. Write Strategy: Invalidate After Source Commit

Common pattern:

1. Update database.
2. Commit transaction.
3. Delete cache key.

```mermaid
sequenceDiagram
    participant A as Application
    participant D as Database
    participant K as Cache

    A->>D: Update product to v9
    D-->>A: Commit success
    A->>K: DEL product:42
    K-->>A: Deleted
```

The next read misses and repopulates v9.

Why commit first:

- If cache is deleted before a database transaction commits, a reader can miss, read old database value, and repopulate it.
- If database update fails, deleting cache was unnecessary and increases load.

## 6. Delete Versus Update the Cache

### Delete on Write

Benefits:

- Next reader loads canonical representation.
- Avoids recreating complex cached views in write path.
- Fewer partial field/update mistakes.

Costs:

- Next read pays miss.
- Hot keys can stampede after invalidation.

### Update on Write

Benefits:

- Cache remains warm.
- Writer can provide read-your-writes faster.

Costs:

- Cache value may include derived/joined data not available to writer.
- Database and cache dual write can partially fail.
- Multiple related keys/views need updates.

Delete is usually safer for ordinary cache-aside unless the full canonical cached value is easy to produce.

## 7. Why Cache and Database Are Not Atomic

They are two independent systems. This sequence can fail:

1. Database commit succeeds.
2. Cache delete request fails.
3. Old cached value remains until TTL.

Solutions:

- Retry invalidation safely.
- Publish invalidation through transactional outbox/CDC.
- Use short fallback TTL.
- Include source version and reject older cache writes.
- For strict reads, bypass cache or validate version.

Do not use distributed transaction across cache and database by default; it usually adds more cost than caching justifies.

## 8. The Stale Repopulation Race

One subtle race:

```mermaid
sequenceDiagram
    participant R as Reader
    participant K as Cache
    participant D as Database
    participant W as Writer

    R->>K: GET K -> miss
    R->>D: Read product v8
    W->>D: Commit product v9
    W->>K: Delete K
    R->>K: SET K = v8
    Note over K: Stale v8 now cached after invalidation
```

TTL eventually repairs it, but the stale window may be too long.

## 9. Mitigating Stale Repopulation

### Versioned Value and Conditional Set

Store source version with value. Cache accepts new value only if version is not older than existing/invalidation version.

### Generation/Namespace Key

Keep a generation:

```text
product:42:g9
```

Writer increments authoritative generation; stale reader fills old generation no longer referenced.

### Invalidation Event After Commit

Transactional outbox/CDC can repeat deletion after readers finish. Delivery remains asynchronous, so TTL/version helps.

### Delayed Second Delete

Delete once after commit and again after a delay longer than typical read/fill duration.

This is a heuristic: unusual slow reads can exceed delay, and extra invalidations add load. It is not a proof of consistency.

### Lock/Single-Flight Fill

Serialize fills per key and recheck source/version before set.

Cost: coordination and failure handling.

## 10. Cache Stampede on Miss

Many callers miss one key simultaneously and all read the database.

Mitigations:

- Per-key single-flight within instance
- Distributed fill lock with short lease
- Stale-while-revalidate
- Refresh-ahead
- TTL jitter
- Source concurrency limit

See [Cache Stampede](./11-cache-stampede.md).

## 11. Example Node.js Read Path

Conceptual Redis-style code:

```js
async function getProduct(productId) {
  const key = `catalog:product:${productId}:v1`;
  const cached = await redis.get(key);

  if (cached !== null) {
    return JSON.parse(cached);
  }

  const product = await productRepository.findById(productId);
  if (!product) {
    await redis.set(key, JSON.stringify({ notFound: true }), {
      EX: 15,
    });
    return null;
  }

  const ttlSeconds = 300 + Math.floor(Math.random() * 60);
  await redis.set(key, JSON.stringify({
    version: product.version,
    value: product,
  }), { EX: ttlSeconds });

  return product;
}
```

Production code should handle cache timeout separately from source failure and coalesce concurrent fills.

## 12. Example Node.js Write Path

```js
async function updateProduct(productId, patch) {
  const updated = await productRepository.updateInTransaction(productId, patch);

  const key = `catalog:product:${productId}:v1`;
  try {
    await redis.del(key);
  } catch (error) {
    invalidationMetrics.increment("product_cache_delete_failed");
    await invalidationQueue.enqueue({ key, version: updated.version });
  }

  return updated;
}
```

The queue/outbox needs durable delivery semantics appropriate to the stale-data risk. If invalidation failure is security-critical, fail or bypass cache rather than silently continue.

## 13. Negative Caching

Without negative caching, bots or callers can repeatedly query nonexistent IDs.

Store a sentinel for a short TTL:

```text
product:999 -> NOT_FOUND, TTL 15 seconds
```

Do not use the same representation as cache miss. Keep negative TTL short because the record may be created.

## 14. TTL Selection

TTL balances:

- Staleness window after missed invalidation
- Hit rate
- Source load
- Memory use
- Change frequency

Examples:

- Immutable reference data: long TTL/versioned key
- Product description: minutes
- Feature configuration: seconds/minutes with push invalidation
- Not found: very short
- Inventory decision: avoid cache or validate source

Add jitter to avoid synchronized expiry.

## 15. Cold Start

After cache flush/restart, every key is absent.

Protect source using:

- Request coalescing
- Concurrency limits
- Gradual traffic restoration
- Warm only known hot keys
- L1 cache
- Read replicas if consistency permits
- Load shedding

Never depend on the cache always being warm for source survival without an incident plan.

## 16. Cache Failure

For a normal performance cache:

```text
cache timeout -> query source under bounded concurrency
```

Important:

- Use short cache timeout; do not let cache delay every request.
- Circuit-break repeated cache attempts during outage.
- Avoid retrying cache many times before source fallback.
- Cap source concurrency.
- Recover gradually to avoid fill storm.

For sessions/security/rate limits, fail-open behavior may be unsafe. Decide per use case.

## 17. Read-Your-Writes

After update, the writer may immediately read through a stale cache if invalidation failed/raced.

Options:

- Return updated representation from write response.
- Bypass cache for a short version-aware session.
- Carry minimum source version and reject older cache entry.
- Update cache synchronously with committed version.

Global strong consistency usually requires authoritative read, not ordinary cache-aside.

## 18. Multi-Key/Query Caches

Caching queries such as:

```text
products:category:shoes:page:1:sort:popular
```

creates invalidation complexity. Updating one product may affect many list keys.

Strategies:

- Short TTL for lists
- Cache IDs only, fetch objects separately
- Tag/index keys by entity
- Version category generation
- Event-driven materialized view
- Avoid caching high-cardinality arbitrary queries

## 19. Large Objects

Large cache values:

- Increase network and serialization latency
- Consume shard memory
- Cause eviction of many small hot entries
- Produce expensive fill stampede

Consider:

- Store compact representation
- Split independently accessed parts
- Compress only when CPU/network trade-off helps
- Put large immutable bytes in object storage/CDN
- Enforce maximum value size

## 20. Multi-Region Cache-Aside

Independent regional caches are usually populated from a regional source/replica.

Questions:

- Can replica lag produce stale fills?
- Does write invalidation reach every region?
- Is region-specific TTL sufficient?
- Does writer require global RYW?

For strict data, route to authoritative region. For display data, regional eventual caches may be acceptable.

## 21. Failure Scenarios

### Database Commit Succeeds, Delete Fails

Old cache survives. Retry/outbox plus TTL/version.

### Delete Succeeds, Database Commit Fails

Extra miss only if delete was done too early; commit-first avoids this pattern.

### Reader Fills Old Value After Delete

Version/generation/conditional set or second invalidation.

### Fill Process Crashes

Other readers must eventually retry; lock must expire and no permanent in-flight marker remains.

### Cached Decoder Fails After Deployment

Treat as miss, change schema-versioned key, and monitor.

## 22. Metrics

- Hit/miss/negative-hit rates
- Miss source latency and errors
- Fill attempts and fill success
- Invalidation success/failure/retry lag
- Stale-value incidents/version mismatch
- Stampede lock wait/coalesced count
- Cache timeout and circuit-break rate
- Source request rate during cache outage
- Key/value size and eviction
- Cold-start recovery curve

## 23. Benefits

- Simple and widely supported
- Only requested data is cached
- Source remains authoritative
- Cache can often fail open to source
- Application controls key/TTL/serialization
- Works with any cache and database

## 24. Costs and New Problems

- Miss penalty includes cache plus source latency
- Application owns caching code
- Invalidation is not atomic with database
- Stale repopulation race
- Stampede on hot misses
- Cache may remain cold for infrequent keys
- Query-cache invalidation can be complex
- Source must survive controlled misses

## 25. When to Use

Good for:

- Read-heavy data
- Data that can tolerate bounded staleness
- Large data set with smaller hot subset
- Rebuildable cache entries
- Applications needing direct control

Avoid as the sole read path for:

- Strict authorization/revocation
- Last-unit inventory reservation
- Financial balance decisions
- Data that cannot be reconstructed

## 26. Common Misconceptions

### "Delete after database update guarantees no stale values"

Concurrent miss/fill can reinsert old data; versioning/TTL still matter.

### "Updating cache is always better than deleting"

It can duplicate derivation and create partial dual-write errors.

### "A cache miss happens only on first request"

Expiry, eviction, invalidation, restart, failover, and key changes all cause misses.

### "TTL solves invalidation"

It bounds stale duration but may not meet correctness requirements.

### "Cache outage can always fall back safely"

The database may collapse under sudden miss load, and some cache uses need fail-closed behavior.

## 27. Design Checklist

- What is the source of truth?
- What is the complete cache key/schema version?
- What is read miss flow and timeout?
- Does write delete or update cache?
- Is invalidation after source commit?
- How is invalidation retried durably?
- Can a stale reader repopulate after invalidation?
- Are versions/generations available?
- How are concurrent misses coalesced?
- Is negative caching safe?
- What is TTL and jitter?
- Can the source survive cache failure/cold start?
- Which operations bypass cache for correctness?

## 28. AWS Example Without Product Dependence

An application can use Amazon ElastiCache with an RDS database: reads follow cache-aside, writes commit to RDS and invalidate Redis keys, and an outbox retries failed invalidations. The database remains authoritative; the same pattern applies to any cache/database pair.

## 29. Interview Summary

- Cache-aside lets the application read cache, load source on miss, and populate lazily.
- It caches only demanded data and keeps source authoritative.
- Typical writes commit source first, then delete cache key.
- Cache/database updates are not atomic; invalidation failure and stale fill races must be handled.
- TTL, versions/generations, invalidation events, and conditional set bound stale behavior.
- Coalescing/locks, refresh, and jitter prevent miss stampedes.
- Cache outage needs source concurrency protection and defined fail-open/closed behavior.

## 30. Popular Interview Questions

### 1. Explain cache-aside.

Expected answer points:

- Read cache first, source on miss, populate cache, return.
- Application owns cache logic.
- Source remains authoritative.

### 2. How should writes work with cache-aside?

Expected answer points:

- Commit database first, then invalidate cache.
- Retry failed invalidation and keep TTL/version fallback.

### 3. Why delete instead of update cache?

Expected answer points:

- Next read builds canonical value.
- Avoids duplicated derivation and multiple-view updates.
- Costs one miss and can cause stampede.

### 4. What is the stale repopulation race?

Expected answer points:

- Reader misses and reads old DB value.
- Writer commits new value and deletes key.
- Reader then caches old value.
- Use versions/generations/conditional set/repeated invalidation.

### 5. How do you handle cache miss stampede?

Expected answer points:

- Single-flight, distributed lock, stale-while-revalidate, refresh-ahead, jitter, source limits.

### 6. What happens if cache invalidation fails?

Expected answer points:

- Old value remains until TTL.
- Durable retry/outbox/CDC and version checks.
- Strict reads bypass/validate source.

### 7. What is negative caching?

Expected answer points:

- Cache confirmed absence using sentinel and short TTL.
- Prevent repeated not-found source queries.

### 8. How do you choose TTL?

Expected answer points:

- Allowed staleness, source cost, update rate, memory and outage behavior.
- Add jitter and combine with invalidation.

### 9. How do you provide read-your-writes?

Expected answer points:

- Return updated object, bypass cache, or use minimum version/version-aware cache.
- Ordinary TTL alone is insufficient.

### 10. Why can cache-aside fail during cache outage?

Expected answer points:

- Every request falls through to database.
- Use short cache timeout, circuit breaker, source limits, load shedding, gradual recovery.

