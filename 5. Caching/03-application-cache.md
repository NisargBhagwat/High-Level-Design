# Application Cache

## 1. What an Application Cache Is

An application cache stores reusable data or computed results inside or immediately beside an application process.

Common examples:

- In-process map
- Bounded LRU/LFU library
- Memoized function results
- Parsed configuration
- Compiled templates or regular expressions
- Per-request cache/data loader
- Local sidecar cache

It is usually faster than a distributed cache because no network call is needed.

## 2. The Problem It Solves

Applications often repeat expensive work:

- Fetch the same configuration for every request.
- Parse the same schema repeatedly.
- Query the same reference data.
- Compute the same transformation.
- Make repeated identical calls within one request.

Without local caching, CPU, database, and network work is duplicated.

```mermaid
flowchart LR
    R1["Request 1"] --> A["Application"]
    R2["Request 2"] --> A
    A --> C{"Local cache"}
    C -->|"Hit"| V["Return value"]
    C -->|"Miss"| D["Compute or fetch"]
    D --> C
```

## 3. Application Cache Versus Distributed Cache

| Property | Application/local cache | Distributed cache |
|---|---|---|
| Access latency | Memory/local IPC | Network round trip |
| Sharing | One process/host | Many instances |
| Consistency | Each copy independent | Shared logical state |
| Capacity | Per-process memory | Cluster memory |
| Failure | Process restart clears it | Cluster failover/eviction |
| Best for | Tiny hot data, computed values | Shared application data |

Many systems use both: local L1 and distributed L2 cache.

## 4. Per-Request Cache

A per-request cache avoids duplicate fetches during one request and is discarded afterward.

Example:

- GraphQL resolvers request the same user many times.
- A request-scoped data loader batches and caches by user ID.

Benefits:

- No cross-request staleness.
- Simple lifecycle.
- Prevents N+1 duplicate fetches.

Cost:

- No benefit across requests.

## 5. In-Process Cache

Lives in application memory across requests.

```text
process A cache != process B cache != process C cache
```

Benefits:

- Extremely low latency
- No remote dependency
- Good for immutable/reference/computed data

New problems:

- Each instance has different entries and freshness.
- Memory multiplies by instance count.
- Restart or deployment creates cold cache.
- Autoscaling creates many simultaneous cold instances.
- Invalidation broadcasts are harder.

## 6. Sidecar or Host-Local Cache

A cache process beside the application may be shared by processes on one host/pod boundary.

Benefits:

- Separates cache memory/lifecycle from app runtime.
- Can share data among local workers.
- Network remains local.

Costs:

- Extra process and IPC.
- Still not globally shared.
- Sidecar restart/capacity needs handling.

## 7. Good Candidates

- Immutable metadata
- Parsed/compiled objects
- Feature configuration with version/TTL
- Public keys/JWKS with controlled refresh
- Small reference tables
- Expensive pure-function results
- Frequently repeated read-only lookups
- Per-request entity loads

Poor candidates:

- Rapidly changing inventory count used for reservation
- Authorization revocation requiring immediate global effect
- Unbounded user-generated keys
- Large objects that pressure heap
- Data with unclear invalidation owner

## 8. Cache Entry Structure

Useful metadata:

```text
value
loaded_at
expires_at
source_version
refresh_in_progress
estimated_size
```

Version and timing make freshness/debugging explicit.

## 9. Bounded Cache

Never allow arbitrary keys to grow process memory without a limit.

Bound by:

- Maximum entry count
- Approximate total bytes
- Per-entry size
- TTL
- Admission policy

Entry count alone is insufficient when values vary greatly in size.

## 10. Example Node.js Local Cache

Conceptual bounded TTL cache:

```js
class LocalTtlCache {
  constructor({ maxEntries = 1_000 } = {}) {
    this.maxEntries = maxEntries;
    this.entries = new Map();
  }

  get(key) {
    const entry = this.entries.get(key);
    if (!entry) return undefined;

    if (entry.expiresAt <= Date.now()) {
      this.entries.delete(key);
      return undefined;
    }

    // Refresh insertion order to approximate LRU behavior.
    this.entries.delete(key);
    this.entries.set(key, entry);
    return entry.value;
  }

  set(key, value, ttlMs) {
    this.entries.delete(key);
    this.entries.set(key, { value, expiresAt: Date.now() + ttlMs });

    while (this.entries.size > this.maxEntries) {
      const oldestKey = this.entries.keys().next().value;
      this.entries.delete(oldestKey);
    }
  }

  delete(key) {
    this.entries.delete(key);
  }
}
```

In production, prefer a maintained library with size accounting, concurrency behavior, statistics, and tested eviction rather than expanding a custom implementation casually.

## 11. Memoization

Memoization caches a function result by inputs:

```text
f(input) -> output
```

Safe when:

- Function is pure or result validity is known.
- Inputs fully determine output.
- Key serialization is stable.
- Result size and cardinality are bounded.

Unsafe key example:

```text
calculatePrice(productId)
```

if price also depends on currency, customer segment, time, promotion, or region. Missing dimensions returns wrong results.

## 12. Request Coalescing

Concurrent misses for one key should share one in-flight fetch.

```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant C as Local cache
    participant D as Database

    A->>C: get K
    B->>C: get K
    Note over C: one in-flight promise for K
    C->>D: one fetch
    D-->>C: value
    C-->>A: value
    C-->>B: value
```

Store the in-flight promise separately or carefully remove it on failure. Do not cache a permanently rejected promise.

## 13. Negative Caching

Caching "not found" prevents repeated expensive misses.

Use a sentinel distinct from cache miss:

```text
undefined -> no cache entry
NOT_FOUND -> source confirmed absent
```

Use shorter TTL because the record may be created later.

## 14. TTL and Jitter

TTL bounds staleness and memory residency.

Add jitter:

```text
effective TTL = base TTL * random(0.9, 1.1)
```

This prevents every process from expiring the same reference data simultaneously.

TTL is a fallback, not necessarily an invalidation strategy for correctness-sensitive data.

## 15. Invalidation Across Instances

Approaches:

- Short TTL only
- Publish invalidation message to all instances
- Include source version in cache key
- Poll configuration/version
- Deploy/restart to clear immutable build data
- Do not locally cache strict mutable data

Invalidation events can be lost, and newly started instances may miss prior events. Combine messages with TTL/version checks.

## 16. L1 and L2 Caching

```mermaid
flowchart LR
    A["Application"] --> L1{"L1 local cache"}
    L1 -->|"hit"| R["Return"]
    L1 -->|"miss"| L2{"L2 distributed cache"}
    L2 -->|"hit"| P["Populate L1"]
    L2 -->|"miss"| DB[("Database")]
    DB --> L2
    L2 --> P
```

Benefits:

- L1 removes network latency for hottest values.
- L2 shares values across instances and protects database.

New problems:

- Two invalidation layers
- L1 may remain stale after L2 update
- More metrics/debugging complexity
- Hot key can shift from L2 to source during invalidation

Use very short L1 TTL or versioned entries when freshness matters.

## 17. Thread and Async Safety

Multiple threads/requests can mutate the cache concurrently.

Need:

- Atomic library operations
- Safe in-flight request map
- No mutation of shared cached objects by callers
- Copy/freeze immutable values where needed
- Bounded callback/listener growth

Returning a mutable shared object can let one request corrupt cached data for others.

## 18. Memory Pressure

Application cache shares memory with:

- Request objects
- Runtime heap
- Buffers
- Connections
- Code and libraries

Too much cache can cause:

- Garbage-collection pauses
- Out-of-memory termination
- Latency spikes
- Container memory-limit eviction

Measure actual entry size and leave runtime headroom. A local cache hit is not useful if it destabilizes the process.

## 19. Cold Start and Autoscaling

New instances have empty caches and hit downstream services.

During rapid scale-out:

```text
100 new instances x same first 1,000 keys -> source spike
```

Mitigations:

- L2 distributed cache
- Lazy load with coalescing
- Controlled warming of tiny critical reference sets
- Stagger instance startup
- Downstream concurrency limits
- Longer-lived sidecar/local persistent tier if justified

## 20. Cache Outage Behavior

For in-process cache, a restart simply creates misses. The source must handle at least bounded miss traffic.

If values are required for correctness, decide whether to:

- Fail closed when unavailable/stale
- Fetch source
- Use last known value for a bounded period

Configuration caches need explicit startup and refresh failure behavior.

## 21. Example: Feature Configuration

Design:

- Application stores config plus version locally.
- Background refresh polls every 30 seconds with jitter.
- Invalidation message triggers early refresh.
- Last known good config can be used for a bounded outage.
- Security kill switches may use a stricter push/version check.

Do not treat every feature flag as having the same freshness requirement.

## 22. Example: Product Reference Data

- L1 caches product category names for 30 seconds.
- L2 distributed cache holds them for 10 minutes.
- Database is source of truth.
- Update deletes L2 key and publishes L1 invalidation.
- Product purchase validates current price/inventory at authoritative service.

The cache serves display data, not the irreversible decision.

## 23. Example: Public-Key Cache

Token verification may cache issuer public keys.

Design concerns:

- Respect key identifiers and cache headers.
- Refresh when an unknown key ID appears, with request coalescing.
- Retain previous keys during rotation window.
- Bound stale usage if issuer is unavailable.
- Prevent attacker-generated random key IDs from causing unbounded fetches.

## 24. Metrics

Track per instance and aggregated:

- Hit, miss, stale, negative-hit rates
- Entry count and estimated bytes
- Evictions by reason
- Load/fetch latency
- In-flight coalesced requests
- Refresh success/failure
- Source request reduction
- Process heap and GC pauses
- Key cardinality and top entries
- Cold-start miss rate

A 99% hit rate can still be harmful if the remaining 1% targets one expensive hot key or if cache consumes excessive heap.

## 25. Benefits

- Nanosecond/microsecond-level local access
- No cache-network dependency on hits
- Reduces repeated CPU/network/database work
- Useful request-scoped batching
- Simple for immutable data
- Can remain available through short remote failures for safe stale values

## 26. Costs and New Problems

- Per-instance inconsistency
- Duplicate memory and load
- Cold starts
- Difficult global invalidation
- Heap/GC pressure
- Unbounded key/cardinality risk
- Cache key correctness bugs
- Stale security/business data
- Observability spread across instances

## 27. Common Misconceptions

### "In-memory cache is always faster overall"

It can increase GC pauses and memory failures if oversized.

### "Each instance having a cache is equivalent to Redis"

No. Local caches do not share entries or invalidation state.

### "TTL guarantees freshness"

It only bounds age under clock/runtime assumptions; data can remain stale until expiry.

### "Memoization needs only the main ID"

Every input that changes output must be represented in the key.

### "Cache miss is the same as cached null"

They must be distinguishable for negative caching.

### "A local cache needs no eviction"

Unbounded process memory is a reliability bug.

## 28. Design Checklist

- Is the cache request-scoped, process-local, or sidecar?
- What exact work does it avoid?
- What is the complete cache key?
- What is the stale-data impact?
- What bounds entries and bytes?
- Which eviction policy is used?
- How are concurrent misses coalesced?
- Is negative caching safe?
- How are multiple instances invalidated?
- What happens on process restart/scale-out?
- How much heap headroom remains?
- Are cached objects immutable to callers?
- Would a shared L2 cache be more appropriate?

## 29. AWS Example Without Product Dependence

Application instances on AWS may keep a tiny L1 cache for immutable configuration and use a shared managed Redis-compatible cluster as L2. Instance autoscaling creates cold L1 caches, so L2 and source concurrency limits protect the database. The local-cache design remains runtime-specific, not AWS-specific.

## 30. Interview Summary

- Application cache lives in or near one application instance.
- It is faster than a distributed cache but is not globally shared.
- Good candidates are immutable/reference/computed data with bounded keys.
- Per-request cache avoids N+1 work without cross-request staleness.
- Coalesce concurrent misses and distinguish negative cache from miss.
- Bound memory by count/bytes and monitor GC.
- Multi-instance invalidation is best-effort unless backed by versions/short TTL.
- L1 plus L2 improves latency but creates two consistency layers.

## 31. Popular Interview Questions

### 1. What is an application cache?

Expected answer points:

- Process/request/host-local storage of reusable values or computations.
- Avoids network on hit.
- Independent per instance unless sidecar/shared locally.

### 2. Application cache versus distributed cache?

Expected answer points:

- Local is faster but not shared and duplicates memory.
- Distributed adds network/cluster but shares state and capacity.

### 3. What is request-scoped caching?

Expected answer points:

- Deduplicates loads during one request.
- Useful for GraphQL/data loaders.
- No cross-request staleness or benefit.

### 4. How do you prevent local cache stampede?

Expected answer points:

- Store one in-flight fetch/promise per key.
- TTL jitter and refresh-ahead.
- Remove failed in-flight state safely.

### 5. How do you invalidate caches across application instances?

Expected answer points:

- Invalidation pub/sub plus TTL/version.
- Messages can be lost and new instances miss history.
- Avoid caching strict mutable data locally.

### 6. What is an L1/L2 cache?

Expected answer points:

- L1 process-local; L2 shared distributed.
- L1 lowers network latency, L2 protects source/shared warming.
- More invalidation complexity.

### 7. Why bound an in-process cache?

Expected answer points:

- Prevent heap exhaustion and GC latency.
- Limit entry count/bytes and use TTL/eviction/admission.

### 8. What is negative caching?

Expected answer points:

- Cache confirmed absence with distinct sentinel.
- Reduces repeated misses.
- Use short TTL because data may be created.

### 9. How does autoscaling affect local caches?

Expected answer points:

- New instances are cold and can spike source load.
- L2, coalescing, staggered startup, and limits help.

### 10. When should you avoid application caching?

Expected answer points:

- Unbounded/high-cardinality, rapidly changing strict state, large values, or unclear invalidation.
- Direct source or distributed cache may be safer.

