# Cache Invalidation

## 1. What Cache Invalidation Is

Cache invalidation removes or marks cached data unusable when its source changes or when its freshness contract ends.

Without invalidation, a cache can continue serving an older representation even though the source of truth contains a newer value.

```text
source product version = 12
cached product version = 10
```

Invalidation is difficult because cached copies may exist across processes, shards, regions, CDNs, browsers, and derived query keys.

## 2. The Problem Created by Caching

Before caching, every read reaches the source and sees whatever consistency that source provides.

After caching:

- There are multiple copies.
- The source may change without cache knowing.
- Update and invalidation are separate operations.
- Messages can be delayed/lost/reordered.
- One entity may appear in many cached views.

Caching improves latency by deliberately accepting a coherence problem.

## 3. Invalidation Versus Expiration

- **Invalidation:** event/action marks entry stale because source changed.
- **Expiration:** entry becomes unusable after a time/TTL.
- **Eviction:** cache removes entry under memory/admission policy.

TTL is not precise invalidation. It bounds how long stale data may remain when an update signal is absent or fails.

## 4. Strategy 1: TTL Only

```text
cache product for 5 minutes
```

Benefits:

- Simple
- No invalidation infrastructure
- Self-healing after bounded time

Costs:

- Data may be stale for full TTL.
- Short TTL lowers hit ratio and increases source load.
- Many keys can expire together.

Good for content with explicit bounded-staleness tolerance.

## 5. Strategy 2: Delete on Source Update

Common cache-aside pattern:

1. Commit source update.
2. Delete affected cache key.
3. Next read repopulates.

```mermaid
sequenceDiagram
    participant W as Writer
    participant D as Database
    participant C as Cache

    W->>D: Update K to v8
    D-->>W: Commit
    W->>C: Delete K
    C-->>W: Deleted
```

Benefits:

- Simple
- Next reader builds canonical value
- Avoids reconstructing complex cached object on write path

Costs:

- Next read misses.
- Delete can fail.
- Concurrent old reader can repopulate stale data.
- Hot invalidations can stampede.

## 6. Strategy 3: Update Cache on Write

Writer updates source and cached value.

Benefits:

- Cache remains warm.
- Better read-after-write behavior.

Costs:

- Source and cache are not usually atomic.
- Older concurrent writer may overwrite newer cache value.
- Writer may not have all fields for a cached projection.
- Every related list/query cache still needs handling.

Use source version and atomic conditional cache update.

## 7. Strategy 4: Versioned Keys

Put a version in key:

```text
product:42:v12
```

Readers discover/reference current version. Updating creates a new key instead of overwriting old content.

Benefits:

- Old cached value cannot be confused with new version.
- Excellent for immutable assets and snapshots.
- Rollback is easy.

Costs:

- Need reliable current-version pointer.
- Old keys consume memory until TTL/cleanup.
- Compound query versions are complex.

Browser/CDN hashed assets are the strongest example.

## 8. Strategy 5: Generation/Namespace Version

Maintain generation per entity/group:

```text
category:shoes:g17:page:1
```

When category changes, increment generation to `g18`. Readers stop addressing old keys.

Benefits:

- Invalidates many related keys with one generation change.
- No need to enumerate every page/filter key.

Costs:

- Old generations consume memory until expiry.
- Reading generation is another lookup unless cached.
- Race/order around generation update must be defined.

## 9. Strategy 6: Cache Tags or Dependency Index

Associate cached entries with dependency tags:

```text
page:/shoes/1 -> tags [category:shoes, product:42, product:91]
```

On product 42 update, invalidate all keys tagged `product:42`.

Benefits:

- Handles derived pages and many URLs.

Costs:

- Dependency index storage and cleanup.
- Tag explosion/high cardinality.
- Missing tag leaves stale data.
- Broad tag can cause invalidation storm.

## 10. Event-Driven Invalidation

Source publishes an event after change:

```mermaid
flowchart LR
    W["Writer"] --> D[("Database")]
    D --> O["Transactional outbox / CDC"]
    O --> B["Event broker"]
    B --> C1["Regional cache invalidator"]
    B --> C2["Application L1 invalidator"]
    B --> C3["Search/read-model updater"]
```

Benefits:

- Decouples writer from every cache tier.
- Reaches multiple regions/services.
- Can update derived views.

New problems:

- Event lag creates stale window.
- Duplicate/out-of-order delivery.
- Consumer outage and replay.
- Source commit and event publication must be reliable.

Use transactional outbox or CDC so committed changes are not silently missing events.

## 11. Why Direct Publish After Commit Can Fail

```text
database commit succeeds
process crashes before publishing invalidation
```

Cache remains stale until TTL/manual repair.

Outbox solution:

1. Business change and outbox row commit in one database transaction.
2. Dispatcher publishes row repeatedly until acknowledged.
3. Consumers handle duplicates idempotently.
4. TTL remains safety net.

## 12. Idempotent Invalidation

Deleting an already absent key is naturally idempotent.

Updating cache from events needs versions:

```text
cached v12
late event v11 -> ignore
event v13 -> apply/invalidate
```

Do not rely on event delivery order unless broker partitioning and producer semantics guarantee the required per-key order.

## 13. Invalidation Ordering Race

```mermaid
sequenceDiagram
    participant R as Reader
    participant C as Cache
    participant D as Database
    participant W as Writer

    R->>C: Miss
    R->>D: Read v10
    W->>D: Commit v11
    W->>C: Invalidate
    R->>C: Set v10 after invalidation
```

Mitigations:

- Source versions with conditional set
- Generation keys
- Second delayed invalidation as heuristic
- Single-flight fill with recheck
- Short TTL
- Write-through/update using ordered source version

## 14. Delete Before or After Database Update?

### Delete Before

Reader can miss, read old database value before commit, and repopulate stale data.

### Delete After Commit

Usually safer. The remaining race is an old in-flight reader setting after delete.

Rule:

```text
commit authoritative state first, then invalidate, plus version/TTL safety
```

## 15. Multi-Layer Invalidation

A value may exist in:

```text
browser -> CDN -> application L1 -> distributed L2 -> database buffer
```

Each layer has different control:

- Browser: version URL or headers; cannot reliably purge every client.
- CDN: purge/tag/version; propagation takes time.
- L1: pub/sub/event plus short TTL/version.
- L2: delete/update/generation.
- Database buffer: engine handles page coherence.

Define maximum stale behavior end-to-end, not only in Redis.

## 16. Browser and CDN Invalidation

Best practice:

- Immutable content gets new content-hashed URL.
- Mutable HTML/API uses short freshness/revalidation.
- CDN targeted purge handles urgent correction.
- Keep old assets available while old documents reference them.

Purging CDN does not clear a fresh browser cache already holding the object.

## 17. Query Cache Invalidation

One product can affect many keys:

```text
product:42
category:shoes:page:1
search:red-shoes:page:1
recommendations:user:9
homepage:popular
```

Approaches:

- Entity cache plus short-lived list IDs
- Generations by category/segment
- Tags/dependency index
- Event-driven projection update
- Accept bounded staleness for derived views
- Avoid caching arbitrary query combinations

Trying to synchronously invalidate every derivative can make writes fragile and slow.

## 18. Bulk Update and Invalidation Storm

Updating one million records can produce one million deletion events and source misses.

Mitigations:

- Bump namespace/schema generation.
- Batch/coalesce invalidations.
- Rate-limit consumers.
- Warm only hot entries.
- Keep source protected during repopulation.
- Use event version/watermark.

Invalidation traffic itself needs capacity and backpressure.

## 19. Cache Invalidation and Transactions

If transaction modifies several records, invalidation should follow committed outcome.

Before commit:

- Changes may roll back.
- Readers may repopulate old state.

After commit/outbox:

- Invalidation reflects a durable state.
- Consumers may still see events asynchronously.

For strict transaction result, read source or version-aware path until invalidations propagate.

## 20. Security-Sensitive Invalidation

Examples:

- Role revoked
- Account disabled
- Credential rotated
- Session terminated

Long TTL alone may be unacceptable.

Options:

- Short token/cache lifetime
- Authoritative policy-version/epoch check
- Push invalidation
- Fail closed on stale/unknown policy
- Bypass cache for critical operations
- Keep cache only as optimization after version validation

Do not treat ordinary best-effort cache invalidation as a security boundary.

## 21. Cache Invalidation During Deployment

Cached value schema may change.

Use:

- Key namespace version: `product:v2:42`
- Backward-compatible readers during rollout
- Decode failure treated as miss
- TTL cleanup of old namespace
- Avoid global `FLUSHALL` because it causes cold-start storm and may affect unrelated data

Versioned namespaces make rollback safer.

## 22. Cache Invalidation During Failover

Asynchronous cache replica may not contain latest delete/update. Promotion can resurrect old entry.

Because cache is rebuildable:

- Short TTL and source version should correct it.
- Failover can flush affected shard if stale risk is unacceptable, but creates load.
- Critical reads validate source.

Replication does not remove invalidation design.

## 23. Example: Product Update

Requirements:

- Browse price can be stale for 30 seconds.
- Checkout price must be current.

Design:

1. Product DB commits version `v21`.
2. Outbox publishes product-updated `v21`.
3. L2 product key is deleted/version-updated.
4. CDN pages tagged `product:42` are purged or expire shortly.
5. L1 caches receive event and delete local key.
6. Checkout reads authoritative pricing service/version.

The strict command path is separated from eventually coherent display caches.

## 24. Example: Permission Revocation

- User permission record stores policy epoch.
- Revocation transaction increments epoch.
- Services cache permission data briefly.
- Sensitive request presents/checks epoch against authoritative or strongly updated metadata.
- Invalidation message reduces stale period.

If an invalidation message is lost, epoch/short TTL still prevents indefinite access.

## 25. Repair and Reconciliation

At scale, assume invalidation occasionally fails.

Repair options:

- TTL expiry
- Version comparison on read
- Periodic cache/source sampling
- Rebuild from source
- Replay change log/outbox
- Detect stale-version metrics
- Admin targeted purge

Self-healing paths are more reliable than assuming every event arrives once in order.

## 26. Metrics

- Invalidation event production/consumption lag
- Delete/update success/failure
- Retry/replay count
- Cache stale-version detection
- Event duplicates/out-of-order rejects
- Invalidation fan-out and batch size
- Purge propagation time
- Cold misses after invalidation
- Source load caused by invalidations
- Namespace/version adoption
- Security-policy cache age

## 27. Benefits of Explicit Invalidation

- Fresher data than TTL-only
- Allows longer TTL and higher hit rate
- Responds to real changes rather than periodic polling
- Supports multiple cache tiers/derived views
- Reduces stale window after updates

## 28. Costs and New Problems

- Dual-system/source-event atomicity
- Event delivery lag and failure
- Dependency tracking for query caches
- Invalidation storms
- Race with in-flight fills
- Multiple regional/tier behavior
- More operations and observability
- Security risk if invalidation is assumed perfect

## 29. Common Misconceptions

### "Deleting after write guarantees consistency"

An old in-flight read can repopulate after deletion.

### "TTL is an invalidation mechanism"

It is time-based expiration and a stale-duration bound, not change-aware invalidation.

### "Pub/sub guarantees every cache hears the update"

Subscribers can disconnect and pub/sub may not retain history. Use durable log/TTL/version for required delivery.

### "CDN purge clears browser cache"

No. Browser may hold its own fresh copy.

### "Update every cached view synchronously"

This can make writes slow and brittle. Derived views often use events and bounded staleness.

### "Flush the entire cache after deployment"

It creates a cold-start storm and may affect unrelated workloads. Version namespaces instead.

## 30. Design Checklist

- What source change makes each key stale?
- Is bounded TTL enough?
- Delete, update, version, generation, or tag?
- Does invalidation occur only after commit?
- How is commit-to-event gap closed?
- Are events durable, idempotent, and versioned?
- Can old fills complete after invalidation?
- Which browser/CDN/L1/L2 copies exist?
- What are query-view dependencies?
- How are bulk invalidations rate-limited?
- Which security data needs stricter validation?
- What repair path detects/cleans stale entries?
- What source load follows invalidation?

## 31. AWS Example Without Product Dependence

A database transaction can write an outbox row, publish change events through a managed stream/queue, invalidate ElastiCache keys, and request targeted CloudFront purge for affected public pages. TTL and source versions remain safety nets because every tier updates asynchronously.

## 32. Interview Summary

- Invalidation marks cached copies stale after source changes.
- TTL bounds staleness but is not change-aware coherence.
- Source commit should happen before invalidation.
- Database and cache are usually not atomic; outbox/CDC closes the publication gap.
- Events must be idempotent and version-aware.
- In-flight old reads can repopulate stale data after deletion.
- Versioned URLs/keys and generation counters avoid many purge problems.
- Multi-layer caches have separate invalidation mechanisms.
- Critical security/business decisions should validate an authority, not trust best-effort invalidation.

## 33. Popular Interview Questions

### 1. Why is cache invalidation hard?

Expected answer points:

- Many copies, async messages, partial failures, races, and derived keys.
- Source/cache are not one atomic system.

### 2. TTL versus invalidation?

Expected answer points:

- TTL expires by age and bounds stale time.
- Invalidation reacts to source change.
- Use both for reliability.

### 3. Delete cache before or after database update?

Expected answer points:

- Usually after committed database update.
- Before can let reader repopulate old source value.
- Version/TTL still needed for in-flight race.

### 4. How do you solve commit succeeds but event/delete fails?

Expected answer points:

- Transactional outbox or CDC.
- Idempotent retry and TTL/version fallback.

### 5. What is versioned-key invalidation?

Expected answer points:

- New source version creates new key/namespace.
- Readers stop referencing old keys.
- Old keys expire/clean later.

### 6. How do you invalidate query caches?

Expected answer points:

- Tags/dependency index, generation counters, short TTL, entity IDs, or async materialized views.
- Avoid arbitrary high-cardinality query caching.

### 7. How do you invalidate L1 caches on many instances?

Expected answer points:

- Event/pub-sub plus short TTL/source version.
- Pub/sub can lose messages and new instances miss history.

### 8. How do you handle security-sensitive cache invalidation?

Expected answer points:

- Policy epoch/authoritative check, short TTL, push, fail closed where needed.
- Best-effort cache delete is insufficient.

### 9. What is an invalidation storm?

Expected answer points:

- Bulk changes trigger many deletes/misses/source loads.
- Batch/coalesce, generation bump, rate limit, warm only hot keys.

### 10. How do browser and CDN invalidation differ?

Expected answer points:

- CDN can be purged but propagation takes time.
- Browser cannot be reliably centrally purged.
- Use versioned immutable URLs and revalidation.

