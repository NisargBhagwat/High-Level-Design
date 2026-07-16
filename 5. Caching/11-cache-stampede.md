# Cache Stampede

## 1. What a Cache Stampede Is

A cache stampede, also called a thundering herd or dogpile effect, occurs when many requests simultaneously find a popular cache entry missing/stale and all perform the expensive source computation.

```mermaid
flowchart LR
    R1["Request 1"] --> M["Cache miss K"]
    R2["Request 2"] --> M
    R3["Request 3"] --> M
    R4["... 10,000 requests"] --> M
    M --> D[("Database / expensive service")]
```

The cache normally protects the source. At the exact moment protection disappears, the source receives the largest traffic spike.

## 2. The Problem Timeline

Assume one product key receives 10,000 requests/second and expires.

```mermaid
sequenceDiagram
    participant C as Many clients
    participant K as Cache
    participant D as Database

    Note over K: Hot key expires
    C->>K: Thousands of GET K
    K-->>C: Misses
    C->>D: Thousands of identical queries
    Note over D: CPU/connections saturate
```

Database slows, requests time out, clients retry, and overload can cascade.

## 3. Common Causes

- One hot key expires.
- Many related keys share same TTL.
- Cache node restarts/fails over.
- Entire cache is flushed.
- Deployment changes key namespace.
- Bulk invalidation.
- Cache outage sends all traffic to source.
- Negative cache expires for popular nonexistent key.
- Expensive computation fails, so key never fills.

## 4. Stampede Versus Hot Key

- **Hot key:** one key receives excessive traffic even while cached.
- **Stampede:** many callers concurrently recompute after miss/stale transition.

A hot key often creates a severe stampede when it expires. They are related but distinct.

## 5. Solution 1: In-Process Single-Flight

Within one application instance, store one in-flight promise per key.

```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant S as Single-flight map
    participant D as Source

    A->>S: Load K
    S->>D: One source request
    B->>S: Load K
    Note over B,S: Join existing promise
    D-->>S: Value
    S-->>A: Value
    S-->>B: Value
```

Benefits:

- Very fast
- No distributed lock dependency
- Removes duplicate requests per process

Limit:

- 100 application instances can still issue 100 source requests.

Use it even when also using distributed protection.

## 6. Solution 2: Distributed Fill Lock

Only one instance acquires a short per-key lease and loads source. Others wait briefly, retry cache, or serve stale.

Flow:

1. Cache miss.
2. Try `SET lockKey ownerToken NX PX lease`.
3. Winner double-checks cache.
4. Winner loads source and fills cache.
5. Winner releases lock only if token still matches.
6. Losers poll cache with jitter or serve stale.

## 7. Why Double-Check After Lock

Between initial miss and acquiring lock, another worker may have filled cache.

```text
miss -> wait/acquire lock -> GET cache again -> only then query source
```

This avoids unnecessary recomputation.

## 8. Safe Lock Ownership

Lock value must be unique per acquisition. Release atomically checks ownership.

Unsafe:

```text
DEL lockKey
```

An old worker can delete a newer worker's lock after its lease expired.

Use compare-token-and-delete server-side. The cache fill itself should include source version so a late old loader cannot overwrite newer data.

## 9. Node.js Redis-Style Example

Conceptual code using a Redis-compatible client:

```js
import crypto from "node:crypto";

const RELEASE_IF_OWNER = `
  if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
  end
  return 0
`;

async function getProduct(productId) {
  const key = `product:${productId}:v1`;
  const lockKey = `lock:fill:${key}`;

  const cached = await redis.get(key);
  if (cached !== null) return JSON.parse(cached);

  const owner = crypto.randomUUID();
  const acquired = await redis.set(lockKey, owner, {
    NX: true,
    PX: 5_000,
  });

  if (acquired) {
    try {
      const secondCheck = await redis.get(key);
      if (secondCheck !== null) return JSON.parse(secondCheck);

      const product = await productRepository.findById(productId);
      const ttlSeconds = 300 + Math.floor(Math.random() * 60);
      await redis.set(key, JSON.stringify(product), { EX: ttlSeconds });
      return product;
    } finally {
      await redis.eval(RELEASE_IF_OWNER, {
        keys: [lockKey],
        arguments: [owner],
      });
    }
  }

  // A bounded, jittered wait; never spin forever.
  for (let attempt = 0; attempt < 4; attempt += 1) {
    await new Promise((resolve) =>
      setTimeout(resolve, 30 + Math.floor(Math.random() * 70)),
    );
    const value = await redis.get(key);
    if (value !== null) return JSON.parse(value);
  }

  throw new Error("Cache fill is still in progress");
}
```

Production behavior should include source timeouts, negative caching, local single-flight, metrics, and a defined stale/fallback response.

## 10. Lock Lease Duration

Lease too short:

- Expires before source query ends.
- Another worker begins duplicate load.
- Late old worker may overwrite cache.

Lease too long:

- Crash blocks refill longer.

Choose from p99 load time plus margin, allow safe renewal if needed, and always use value versions/conditional set for late completion.

## 11. Waiting Client Policy

Losers should not poll continuously.

Options:

- Serve stale value.
- Wait on local notification.
- Retry cache with short jittered intervals.
- Return retryable response.
- Fall back to degraded response.

Bound wait by request deadline. Thousands of waiting requests can consume application memory/connections even if database is protected.

## 12. Solution 3: Stale-While-Revalidate

Keep a stale value beyond soft expiry. One caller refreshes while others receive stale.

```text
soft TTL: 5 minutes
hard TTL: 15 minutes
```

Benefits:

- Users do not wait.
- Source sees one refresh.
- Resilient to brief source failure.

Cost:

- Stale responses are intentional.
- Not suitable for strict decisions.

## 13. Solution 4: Refresh-Ahead

Refresh popular entry before expiry.

Benefits:

- Avoids transition to miss.
- Reduces user latency.

Costs:

- Background source load.
- Wasted work for cold keys.
- Needs refresh ownership/version safety.

See [Refresh-Ahead Caching](./09-refresh-ahead.md).

## 14. Solution 5: TTL Jitter

If 100,000 entries are inserted together with exact `300s` TTL, they expire together.

Use:

```text
TTL = 300 + random(0, 60) seconds
```

Jitter spreads unrelated expirations. It does not solve one extremely hot key by itself.

## 15. Solution 6: Probabilistic Early Recompute

Requests refresh with increasing probability as expiry approaches. Popular keys receive more chances to refresh early.

Benefits:

- Spreads refresh timing.
- Avoids synchronized hard threshold.

Still combine with single-flight and source budget.

## 16. Solution 7: Source Protection

Even with cache coordination, protect the source:

- Concurrency semaphore
- Rate limit
- Circuit breaker
- Bounded database pool
- Load shedding
- Read replica where staleness permits
- Query timeout
- Retry budget

The database should receive a controlled number of misses, not all waiting callers.

## 17. Solution 8: Pre-Warming

After deployment/restart, warm known top keys gradually.

Do not warm the full data set blindly. Use observed popularity and rate limits.

Warmers should share single-flight/lock rules with normal traffic so they do not duplicate work.

## 18. Negative Cache Stampede

Popular nonexistent resource can stampede source each time negative TTL expires.

Use:

- Short negative TTL with jitter
- Single-flight for misses
- Input validation/rate limiting
- Bloom filter/front index when false positives/semantics are acceptable
- Permanent negative only when resource cannot later appear

## 19. Failure Cache / Error Caching

If source returns transient error and no value is cached, callers retry continuously.

Options:

- Serve stale known-good value.
- Cache a short failure/degraded marker.
- Circuit-break source.

Do not cache permanent-looking error for long if recovery can occur, and do not turn one brief `500` into a long global outage.

## 20. Cold-Start Stampede

Entire cache empty after restart:

- Per-key locks still allow many different keys to hit source.
- Global source concurrency limit is also needed.
- Prioritize hot/critical keys.
- Restore traffic gradually.
- Use L1/L2 or stale snapshot if safe.

Stampede control needs both per-key and global limits.

## 21. Cache Outage Stampede

If cache times out for every request, applications may all fall back to database.

Mitigations:

- Very short cache timeout and circuit breaker
- Local L1 emergency cache
- Source semaphore/load shedding
- Reduce optional traffic
- Fail closed for selected non-critical endpoints if source protection requires
- Controlled recovery and fill rate

Fail-open is not safe without capacity control.

## 22. Multi-Region Stampede

Each region may independently miss and refresh one global key.

Options:

- Regional independent refresh, accepting N source calls
- Shared L2/origin shield
- Global refresh event
- Stagger TTL per region
- Source global concurrency budget

Global lock adds latency/dependency and may be unnecessary if a few regional fills are affordable.

## 23. Late Loader Race

Worker A holds lock and reads v10 slowly. Lock expires. Writer updates source v11 and Worker B fills v11. A finishes and writes v10.

Lock ownership alone cannot stop A after expiry.

Use:

- Source version in cached value
- Atomic set-if-version-newer
- Generation key
- Recheck source/version before write
- Fencing token if resource supports it

## 24. Example: Product Launch

One product page receives 100,000 requests/s.

Design:

- CDN caches public page/media.
- Application L1 caches product for seconds.
- Distributed L2 stores product with soft/hard TTL.
- Refresh-ahead renews before soft expiry.
- One per-key distributed refresh owner.
- Checkout bypasses display cache for stock/price validation.
- Source has concurrency cap and stale fallback.

Multiple layers reduce dependence on one Redis key and one database query.

## 25. Example: Expensive Report

- Report result key includes tenant, parameters, source version.
- One job computes; callers receive operation status or stale prior report.
- Lock lease is longer and renewable with owner check.
- Result written to object storage/cache.
- Failed computation stores short retry state.
- User does not hold thousands of synchronous waiting requests.

Long computations are often better modeled as asynchronous jobs than blocked cache fills.

## 26. Observability

- Concurrent misses per key
- Source requests per cache miss key
- Lock acquisition/wait/expiry
- Single-flight join count
- Refresh duration and failure
- Stale responses and age
- Hard-expiry count
- Cache cold-start/source surge
- Source concurrency/queue/timeout
- Retry amplification
- Top keys by miss cost
- Late-version write rejections

Hit rate alone does not reveal stampede. Measure miss concurrency and amplification.

## 27. Benefits of Stampede Controls

- Protect database/downstream service
- Stabilize p99 latency
- Reduce duplicate computation
- Improve outage recovery
- Allow high hit-rate cache to fail more gracefully

## 28. Costs and New Problems

- Lock/single-flight coordination
- Waiting request memory and deadlines
- Intentional stale responses
- Refresh background traffic
- Lock expiry and stale loader races
- More key metadata and metrics
- Failure behavior becomes use-case-specific

## 29. Common Misconceptions

### "A distributed lock completely solves stampede"

It limits per-key fill but can expire, fail, or leave many waiters; source global limits and version safety remain.

### "TTL jitter solves a hot key"

One key still has one expiry. Jitter mainly spreads many related keys.

### "Losers can all query database after waiting briefly"

They can create a delayed second stampede. Recheck cache and keep bounded control.

### "Long lock TTL is safest"

It delays recovery after worker crash.

### "Fail open to database is always reliable"

It can convert cache outage into database outage.

### "Stampede only happens at expiry"

Invalidation, eviction, restart, key migration, and cache outage also cause it.

## 30. Design Checklist

- Which keys are hot/expensive on miss?
- Is local single-flight implemented?
- Is distributed fill coordination necessary?
- Does winner double-check cache?
- Is lock ownership release safe?
- What if loader outlives lease?
- Are source versions used on fill?
- Can stale value be served, and until when?
- Is refresh-ahead useful?
- Are TTLs jittered?
- What per-key/global source limits exist?
- What happens during total cache cold start/outage?
- Are waits bounded by request deadlines?
- How is miss amplification measured?

## 31. AWS Example Without Product Dependence

Applications may use ElastiCache for the value and short fill lease, while RDS remains protected by a global semaphore/concurrency limit. CloudFront absorbs public hot traffic. The same controls apply outside AWS: local single-flight, distributed ownership, stale policy, version safety, jitter, and source protection.

## 32. Interview Summary

- Stampede occurs when many callers recompute one missing/stale key concurrently.
- Common triggers are expiry, invalidation, eviction, restart, and outage.
- Use local single-flight and, when needed, distributed per-key fill ownership.
- Winner double-checks cache; release checks owner token.
- Lock expiry does not prevent late stale writes, so use source versions.
- Stale-while-revalidate and refresh-ahead keep users off miss path.
- TTL jitter spreads many expirations.
- Per-key control plus global source concurrency limits are both necessary.
- Cache outage recovery must be gradual and bounded.

## 33. Popular Interview Questions

### 1. What is a cache stampede?

Expected answer points:

- Many requests miss same hot key and all fetch/compute source.
- Source overload, timeout, and retry cascade can follow.

### 2. What causes stampede?

Expected answer points:

- Expiry, invalidation, eviction, cache restart/outage, key-version deployment, failed fills.

### 3. What is single-flight?

Expected answer points:

- One in-flight loader per key; other callers share/wait.
- Local single-flight reduces one process; distributed coordination spans instances.

### 4. How does a Redis lock protect cache fill?

Expected answer points:

- Atomic set-if-absent with lease and unique owner.
- Winner double-checks, fills, owner-checked release.
- Losers wait/recheck/serve stale.

### 5. Why is a lock not enough?

Expected answer points:

- Lease can expire during slow load.
- Late loader can overwrite newer value.
- Use versions/conditional set and source global limits.

### 6. What is stale-while-revalidate?

Expected answer points:

- Serve stale value during bounded window while one refreshes.
- Reduces latency/stampede at cost of intentional staleness.

### 7. Why add TTL jitter?

Expected answer points:

- Spreads expiration of many keys inserted together.
- Does not alone solve one hot key.

### 8. How do you handle total cache failure?

Expected answer points:

- Circuit-break cache, cap source concurrency, load shed, use safe stale/L1, recover gradually.
- Do not send all traffic to DB.

### 9. How do you handle negative-cache stampede?

Expected answer points:

- Short jittered negative TTL, single-flight, validation/rate limits, optional membership filter.

### 10. What metrics detect stampede?

Expected answer points:

- Concurrent misses, source requests per key/miss, lock wait, coalesced requests, source queue/timeout, late-version rejects.

