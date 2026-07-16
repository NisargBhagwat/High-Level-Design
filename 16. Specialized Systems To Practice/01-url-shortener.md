# Design a URL Shortener

This is a complete mock system design interview for a service similar to TinyURL or Bitly. The important skill is not drawing a large architecture immediately. It is identifying that redirect traffic is read-heavy, short-code uniqueness is a correctness requirement, popular links create hot keys, and analytics should not slow the redirect path.

## 1. Interview Prompt

> Design a URL shortening service. A user submits a long URL and receives a short URL. Opening the short URL redirects the user to the original URL.

Begin by clarifying scope instead of silently designing every possible feature.

## 2. Clarifying Conversation

**Candidate:** Do users need accounts, custom aliases, expiration, deletion, and click analytics?

**Interviewer:** Anonymous creation is allowed. Support optional custom aliases and expiration. Basic click counts are needed, but counts may be delayed.

**Candidate:** Can an existing short URL change its destination?

**Interviewer:** No. A created mapping is immutable except for disable/delete.

**Candidate:** What scale and latency should I target?

**Interviewer:** Assume 100 million new links and 10 billion redirects per month. Redirect p99 should be below 100 ms in the serving region. The system should remain available through a zone failure.

**Candidate:** Is global deployment required?

**Interviewer:** Users are global. Start with one write region and globally distributed redirects; then discuss multi-region writes.

This conversation establishes the important decisions: immutable mappings, delayed analytics, high read/write ratio, global reads, and one initial write authority.

## 3. Functional Requirements

### Required

- Create a short URL for a valid HTTP/HTTPS URL.
- Resolve a short code and redirect to the long URL.
- Support an optional globally unique custom alias.
- Support optional expiration and disable/delete.
- Record asynchronous click analytics.
- Prevent obviously malicious or abusive use.

### Out of scope for the first design

- Rich marketing campaigns and A/B destination routing
- Password-protected links
- Billing and enterprise administration
- Exact real-time analytics
- Editing a destination after creation

Explicitly excluding features protects interview time and reduces hidden correctness requirements.

## 4. Non-Functional Requirements

| Requirement | Target or implication |
|---|---|
| Redirect latency | p99 below 100 ms in-region; CDN/edge where useful |
| Availability | Redirect path is more important than creation |
| Durability | Accepted mappings must not disappear |
| Uniqueness | One active short code maps to at most one destination |
| Consistency | Read-your-write after creation; delayed analytics acceptable |
| Scale | Read-heavy, roughly 100 redirects per creation |
| Security | URL validation, abuse controls, no open internal-network fetch |
| Retention | Mapping retained until expiration/deletion policy |

## 5. Scale Estimation

Use decimal approximations and state that peak factors are assumptions.

~~~text
100 million creations / month
100,000,000 / 2,592,000 seconds ~= 39 writes/second average
assume 10x peak                         ~= 400 writes/second peak

10 billion redirects / month
10,000,000,000 / 2,592,000             ~= 3,900 reads/second average
assume 10x peak                         ~= 40,000 reads/second peak
~~~

Five years of creations:

~~~text
100 million x 60 months = 6 billion mappings

Assume 500 bytes of logical metadata per mapping:
6 billion x 500 bytes ~= 3 TB logical data
~~~

Indexes, replication, backups, and storage-engine overhead multiply that number. Redirect bandwidth is mostly a small HTTP response, while asynchronous analytics can create much more event volume.

The exact numbers matter less than conclusions:

- Reads dominate.
- Data is key-value shaped.
- The data set cannot live only in memory.
- A small percentage of links may dominate traffic.

## 6. Core Entities

### URL mapping

~~~text
short_code
long_url
owner_id nullable
created_at
expires_at nullable
status: ACTIVE | DISABLED | EXPIRED
redirect_type: TEMPORARY | PERMANENT
version
~~~

### Idempotency record

~~~text
creator_scope + idempotency_key
request_hash
short_code
response
expires_at
~~~

### Click event

~~~text
event_id
short_code
occurred_at
coarse_country
referrer_domain
device_class
bot_classification
~~~

Keep click events out of the transactional mapping row. Updating one counter on every redirect creates a hot write and couples analytics failure to serving.

## 7. API Design

### Create

~~~http
POST /v1/links
Idempotency-Key: 2ac...
Authorization: Bearer ...   # optional for anonymous tier

{
  "longUrl": "https://example.com/articles/system-design",
  "customAlias": "hld-guide",
  "expiresAt": "2027-01-01T00:00:00Z"
}
~~~

~~~json
{
  "code": "hld-guide",
  "shortUrl": "https://sho.rt/hld-guide",
  "longUrl": "https://example.com/articles/system-design",
  "expiresAt": "2027-01-01T00:00:00Z"
}
~~~

Possible responses:

- `201 Created`: mapping committed
- `400 Bad Request`: invalid URL or alias
- `409 Conflict`: custom alias already exists or idempotency key reused with different request
- `429 Too Many Requests`: creation quota exceeded

### Redirect

~~~http
GET /{code}
-> 302 Location: https://example.com/articles/system-design
~~~

### Disable

~~~http
DELETE /v1/links/{code}
If-Match: "version-7"
~~~

Authentication and ownership are required for management APIs, not for public redirect.

## 8. High-Level Architecture

~~~mermaid
flowchart LR
    U["Users"] --> DNS["DNS / global traffic routing"]
    DNS --> CDN["CDN / edge"]
    CDN --> R["Redirect service"]
    C["Creators"] --> API["Create API"]
    API --> ID["Code generator"]
    API --> DB[("URL mapping store")]
    R --> CACHE[("Distributed cache")]
    CACHE --> DB
    R --> STREAM["Click event stream"]
    STREAM --> AGG["Analytics processors"]
    AGG --> ADB[("Analytics store")]
~~~

The redirect request has one critical job: retrieve an immutable mapping and return `Location`. Analytics is best effort on this request and durable after asynchronous publication.

## 9. Baseline Single-Database Design

Start with:

~~~text
load balancer -> stateless application replicas -> relational database
~~~

Use a unique index on `short_code`. This is a sound initial design because creation QPS is modest, transactions make alias uniqueness easy, and the data model is simple.

Problems as traffic/data grows:

- Redirect reads consume database connections and I/O.
- Popular codes concentrate traffic.
- One database limits geographic latency and capacity.
- Synchronous click updates make hot rows.

The next solutions should address those measured problems, not appear by default.

## 10. Short-Code Generation Options

### Database sequence plus Base62

Generate a unique integer, then encode it using `0-9A-Za-z`.

~~~text
id 125 -> Base62 -> code "21"
~~~

**Benefits:** no collision after unique ID assignment; compact.  
**Costs:** sequence service can bottleneck; codes are predictable and reveal volume.

Use range allocation to reduce central calls:

~~~text
generator A receives IDs 1,000,000 through 1,999,999
generator B receives IDs 2,000,000 through 2,999,999
~~~

Unused IDs are acceptable. Uniqueness matters, not continuity.

### Random Base62

A seven-character Base62 space has:

~~~text
62^7 ~= 3.5 trillion possible codes
~~~

Generate with cryptographically strong randomness, perform a conditional insert, and retry on collision.

**Benefits:** decentralized and hard to enumerate sequentially.  
**Costs:** collisions become more likely as occupancy grows; uniqueness still depends on storage.

Do not claim that a large random space mathematically prevents collisions. The database conditional write is the final authority.

### Distributed ID generator

Time, machine/worker ID, and per-time-unit sequence can create decentralized unique IDs, then Base62-encode them.

**Benefits:** high throughput.  
**Costs:** clock/worker-ID management and potentially longer/predictable codes.

For the stated workload, random code plus conditional insert or range-allocated unique IDs are both defensible.

## 11. Code Length and Growth

Code space must exceed retained mappings with enough headroom.

| Length | Base62 combinations |
|---:|---:|
| 6 | about 56.8 billion |
| 7 | about 3.5 trillion |
| 8 | about 218 trillion |

Reserve blocked words, custom aliases, and operational namespaces. Do not rely on using every possible code. Increasing length for new codes is backward compatible because the resolver can accept a range of lengths.

## 12. Custom Alias Correctness

Custom alias creation is a compare-and-set operation:

~~~sql
INSERT INTO url_mapping(short_code, long_url, status, created_at)
VALUES (:alias, :url, 'ACTIVE', CURRENT_TIMESTAMP)
ON CONFLICT (short_code) DO NOTHING;
~~~

Success means exactly one row was inserted. Two regions cannot safely check "not found" and then insert independently without global coordination or deterministic ownership.

Options for global custom aliases:

- Route alias writes to one authority.
- Assign each alias to a home region by consistent hash and forward there.
- Use a database that supports globally coordinated conditional writes.

Availability may decrease during partition because uniqueness is a CP-style requirement for the same alias.

## 13. Create Flow

~~~mermaid
sequenceDiagram
    participant C as Client
    participant A as Create API
    participant D as Mapping store
    participant K as Cache
    C->>A: POST link + idempotency key
    A->>A: Authenticate, validate, quota, abuse check
    A->>D: Conditional insert mapping + idempotency outcome
    D-->>A: Committed code
    A->>K: Optional cache warm
    A-->>C: 201 short URL
~~~

Important ordering:

1. Normalize only the URL parts whose semantics are understood; do not rewrite arbitrary query strings.
2. Validate scheme, length, alias syntax, account quota, and policy.
3. Generate or validate code.
4. Commit mapping and idempotency outcome atomically.
5. Warm/invalidate cache after commit.
6. Return only after the durable mapping exists.

If cache warming fails, creation still succeeds because the database is authoritative.

## 14. Redirect Flow

1. Validate code syntax and length cheaply.
2. Check edge cache or distributed cache.
3. On miss, read mapping by primary key.
4. Reject disabled/expired records.
5. Populate cache with bounded TTL.
6. Return redirect.
7. Publish click event asynchronously without delaying the response beyond a tiny bounded enqueue budget.

If event publication fails, choose explicitly between losing a small amount of analytics and writing to a local durable buffer. Never make public redirects unavailable merely to preserve an approximate counter.

## 15. Redirect Status: 301, 302, 307, or 308

- `301` and `308` indicate permanent redirection and may be cached aggressively by browsers/intermediaries.
- `302` and `307` are temporary; the service retains more future control and observes more requests.
- `307/308` preserve HTTP method semantics, though public short links usually receive `GET`.

For immutable destinations, permanent redirects improve offload but can keep redirecting after the service disables a malicious link because clients may no longer contact the service. A common interview choice is `302` for control/analytics, with explicit trade-off against serving cost.

## 16. Storage Design

Access pattern is primarily:

~~~text
get mapping by exact short_code
create mapping if short_code absent
list links by owner (secondary management path)
expire links by time (background path)
~~~

Possible designs:

- Relational database with primary/unique key and owner index
- Distributed key-value store keyed by `short_code`
- Separate owner-link index for listing

Do not choose NoSQL merely because the interview says scale. A sharded SQL store works. A distributed key-value store is attractive when exact-key access dominates and automatic partitioning/replication is valuable.

Store the long URL in the authoritative mapping record. Do not place the only copy in cache.

## 17. Partitioning and Rebalancing

Partition by a stable hash of `short_code`, not by creation time.

~~~text
partition = hash(short_code) mod N
~~~

Hashing spreads normal keys. Consistent hashing or a managed partition map reduces movement when nodes change.

Cross-partition operations are not on the redirect path. Owner listing can use a separately maintained index partitioned by owner ID.

New problems:

- Rebalancing and replica recovery
- Hot keys despite even key distribution
- Cross-region replica lag
- Secondary-index consistency

## 18. Cache Design

Use cache-aside:

~~~text
cache hit -> redirect
cache miss -> database -> cache -> redirect
~~~

Cache key:

~~~text
url:v1:{short_code}
~~~

Value includes long URL, status, expiration, and mapping version. TTL must never exceed the remaining business expiration unless the resolver rechecks expiration embedded in the value.

Cache negative results briefly to protect storage from repeated random-code scans, but avoid long negative caching because a code may be created soon afterward.

Because mappings are immutable, positive caching is unusually simple. Disable/delete requires cache invalidation or a short enough safety TTL.

## 19. Hot URL Problem

A viral link can overwhelm one cache node even though hash partitioning distributes the overall keyspace.

Mitigations:

- CDN/edge cache the redirect response where policy permits.
- Replicate extremely hot cache entries across salted keys and choose a replica.
- Use local in-process cache for a tiny hot set with bounded TTL.
- Request coalescing on cache miss.
- Prewarm after hot-key detection.
- Rate-limit abusive clients separately from legitimate popularity.

Do not shard the authoritative record into conflicting copies. Replicate immutable values for reads while keeping one authoritative mapping.

## 20. Cache Stampede and Failure

When a hot entry expires, thousands of requests may miss together.

Controls:

- TTL jitter
- Single-flight/request coalescing per code
- Refresh-ahead for hot entries
- Serve stale briefly while one request refreshes
- Database admission control

If distributed cache is unavailable, unrestricted fallback can overload the database. Use local cache, circuit breaking, bounded database concurrency, and load shedding. A cache is not useful resilience if its failure immediately destroys the source of truth.

## 21. Expiration, Disable, and Deletion

Resolver checks logical expiration even if physical deletion has not happened.

~~~text
ACTIVE + expires_at in future -> redirect
ACTIVE + expires_at past      -> 410 Gone or product-specific page
DISABLED                      -> 404/410/policy warning
missing                       -> 404 Not Found
~~~

A background lifecycle job can delete/archive expired records in bounded batches. Partition or index by expiration bucket to avoid full scans.

For immediate abuse disable:

1. Commit status change with version check.
2. Purge/invalidate CDN and cache.
3. Record an audit event.
4. Accept that already cached permanent redirects may be uncontrollable.

## 22. Analytics Pipeline

~~~mermaid
flowchart LR
    R["Redirect services"] --> S["Partitioned event stream"]
    S --> RT["Near-real-time counters"]
    S --> RAW["Object storage raw events"]
    RT --> TS[("Time-bucket aggregate store")]
    RAW --> B["Batch correction / bot filtering"]
    B --> TS
    Q["Analytics API"] --> TS
~~~

Partition stream by `short_code` only if per-link ordering is needed. A single viral code can then become a hot partition, so counters may need `(short_code, time_bucket, salt)` and later aggregation.

Analytics semantics should be named:

- Redirect serving: durable mapping, high availability
- Raw click ingestion: at least once is acceptable
- Display count: approximate and delayed
- Billing count, if introduced: deduplicated and reconciled separately

## 23. Consistency Contracts

| Operation | Required behavior |
|---|---|
| Create generated code | Unique committed mapping |
| Create custom alias | Conditional global uniqueness within namespace |
| Read immediately after create | Must resolve; route to write region or wait for propagation |
| Redirect ordinary link | Eventual replica/cache consistency acceptable for immutable mapping |
| Disable abusive link | Bounded propagation target; purge caches |
| Click count | Eventual/approximate unless business says otherwise |

Never say the entire system is "eventually consistent." Consistency is defined per operation.

## 24. Multi-Region Design

### Initial design: one write region, global reads

- Creation routes to write region.
- Mapping changes replicate to read regions.
- Redirects use nearest healthy region.
- Create response can include a token or temporarily route that code to its home/write region until replicated.

This keeps uniqueness simple but adds creation latency for distant users.

### Multi-region writes

Generated codes can include region/worker entropy to avoid coordination. Custom aliases still need one owner or global conditional-write semantics.

Conflict policy must not silently choose one of two destinations for the same code. Prefer rejecting/forwarding writes during uncertainty over violating uniqueness.

## 25. Reliability and Disaster Recovery

- Replicate mappings across zones.
- Back up authoritative mapping and test restore.
- Keep redirect services stateless and horizontally scalable.
- Use health-based regional routing.
- Bound cache/database connections and queues.
- Retain analytics stream/object data for replay.
- Define RPO/RTO separately for mappings and analytics.

Replication is not backup. Accidental deletion or bad software can replicate immediately.

Graceful degradation order:

1. Drop detailed analytics dimensions.
2. Drop click events if policy permits.
3. Serve from stale/local cache.
4. Protect mapping database with load shedding.
5. Preserve redirects before creation/management APIs.

## 26. Security and Abuse Prevention

- Permit only `http` and `https` destinations unless requirements say otherwise.
- Limit URL/alias length and normalize international domains carefully.
- Block control characters and response-header injection.
- Do not server-fetch destination during redirect.
- If a scanner fetches URLs, isolate it from internal networks to prevent SSRF.
- Apply creation quotas by account, API key, device/IP signals, and risk score.
- Detect phishing/malware using asynchronous reputation checks and rapid disable.
- Prevent alias impersonation and reserve brand/system namespaces.
- Treat analytics IP/user-agent/referrer as privacy-sensitive; minimize and retain briefly.
- Use opaque management IDs/authorization; short-code knowledge does not prove ownership.

Sequential codes make enumeration easy. Random codes reduce casual enumeration but do not turn a public URL into an authorization secret.

## 27. Observability and SLOs

### Redirect SLO

Example: 99.99% of valid active-link redirects complete successfully per month, excluding explicitly defined client errors.

Measure:

- p50/p95/p99 redirect latency by region and cache tier
- Valid redirect success rate
- Cache hit ratio and miss amplification
- Mapping-store latency/error/throttle
- Hot-key concentration
- Replication lag and read-after-create failures
- Event publish loss/backlog
- CDN purge time for disabled links

Use synthetic probes with known active, expired, disabled, and missing codes. Business metric: successful redirect rate, not merely HTTP process health.

## 28. Capacity and Cost Controls

Major cost drivers:

- Global request/egress volume
- CDN request charges
- Mapping reads on cache misses
- Cache memory for URL values
- Click event retention and analytics queries
- Cross-region replication

Controls:

- High cache hit ratio for immutable mappings
- Compact values and compression where useful
- Sample or aggregate noncritical analytics
- Lifecycle raw click events
- Prevent bot traffic from multiplying downstream analytics
- Separate premium exact analytics from free approximate analytics

## 29. Evolution Under Scale

### Stage 1

Stateless service, SQL primary, unique code index, asynchronous click queue.

### Stage 2

Distributed cache and read replicas. Mapping stays authoritative in SQL.

### Stage 3

Hash-partition mapping store, owner-listing index, CDN for redirects, hot-key controls.

### Stage 4

Global read regions, one write authority, stream-based analytics and lifecycle storage.

### Stage 5

Multi-region generated-code writes with region-safe IDs; custom alias ownership remains coordinated.

At every stage, state which measured bottleneck justifies the new component.

## 30. AWS Mapping Example

One possible implementation:

- Route 53 and CloudFront for global routing/edge caching
- API Gateway or an Application Load Balancer in front of stateless services
- DynamoDB keyed by short code, or Aurora with a unique index
- ElastiCache for Redis for cache-aside and hot entries
- Kinesis Data Streams for click events
- S3 for durable raw analytics; Athena/EMR/Redshift for analysis
- WAF for abusive request controls
- CloudWatch and OpenTelemetry-compatible tracing/metrics

These are examples, not the design itself. Explain the required behavior before naming services.

## 31. Failure Walkthrough

| Failure | Correct response |
|---|---|
| Two creators request same alias | Conditional insert lets one succeed; other gets conflict |
| Create response is lost after commit | Same idempotency key returns original code |
| Cache node fails | Rehash/fallback under bounded database protection; hot entries refill safely |
| Database read is slow | Deadline, local/stale cache where valid, shed excess traffic |
| Analytics stream is down | Buffer briefly or drop noncritical event; redirect remains fast |
| Read region has not received new code | Route by home token/write region or retry authoritative path |
| Viral link expires | Logical expiration checked; cache TTL/version prevents stale redirect |
| Region fails | Global routing sends redirect traffic to replicated healthy region |
| Bad delete is issued | Authorization/version/audit reduce risk; backup/PITR supports recovery |

## 32. Common Interview Mistakes

- Starting with dozens of microservices before estimating traffic
- Saying Base62 guarantees uniqueness
- Performing check-then-insert for custom aliases without atomicity
- Storing the only mapping in Redis
- Updating one click counter synchronously per redirect
- Ignoring viral hot keys because hash sharding is even overall
- Using `301` without discussing disable/analytics consequences
- Calling all data eventually consistent
- Treating random public codes as access control
- Forgetting cache failure protection and read-after-create
- Naming AWS services without explaining data flow

## 33. Five-Minute Interview Answer

> I will optimize for a highly available, low-latency redirect path and keep creation and analytics secondary. At the stated scale, redirects are about 100 times creations. The authoritative mapping is keyed by short code and conditionally created so custom aliases cannot collide. Generated codes can use random Base62 plus conditional insert or range-allocated unique IDs plus Base62.
>
> Redirect services first use CDN/distributed cache and fall back to a hash-partitioned durable store. Mappings are immutable, which makes positive caching simple; disable and expiration carry status/version and require bounded TTL or purge. A viral code is a hot key, so I use edge caching, local hot cache, replicated cache keys, and request coalescing.
>
> Redirects emit click events asynchronously to a partitioned stream. Aggregation and raw object storage are separate, so analytics lag or failure does not block redirects. I begin with one write region and global read replicas. Read-after-create routes to the write/home region until replication catches up; globally unique custom aliases retain a single owner. I would monitor redirect success/tail latency, cache hit rate, hot-key load, store latency, propagation lag, and analytics backlog.

## 34. Design Checklist

- Scope and redirect/creation priority clarified
- QPS, peak, storage, and code-space estimates shown
- Code uniqueness and custom alias atomicity explained
- Idempotent creation supported
- Redirect and create flows traced
- Storage access patterns and partition key justified
- Cache expiration, negative cache, stampede, and failure handled
- Hot URL strategy included
- Analytics removed from critical redirect path
- Read-after-create and disable consistency defined
- Global routing and alias write ownership explained
- Abuse, privacy, observability, DR, and cost covered
- Evolution begins simple and follows bottlenecks

## 35. Popular Interview Questions

1. **How do you guarantee that short codes are unique?**  
   Expected answer points: unique/conditional insert is authority; sequence/distributed ID or random generation; collision retry; custom aliases need atomic global ownership.
2. **How long should the code be?**  
   Expected answer points: retained-object forecast, alphabet size, reserved space/headroom, enumeration/security trade-off, backward-compatible length growth.
3. **Random code or Base62 of an integer ID?**  
   Expected answer points: decentralized/unpredictable with collisions versus collision-free after ID assignment but predictable/ID-service needs; conditional store remains final check.
4. **Why might you choose `302` instead of `301`?**  
   Expected answer points: retain control, observe requests, support rapid disable; trade against browser/CDN offload and cost.
5. **What database would you use?**  
   Expected answer points: access patterns first; exact key lookup and conditional create; SQL works initially, distributed KV/hash-sharded SQL at scale; owner index separate.
6. **How do you handle a celebrity or viral URL?**  
   Expected answer points: edge cache, replicated/local hot cache, request coalescing, prewarm, bounded source fallback; hash sharding alone does not split one key.
7. **How do you avoid cache stampede?**  
   Expected answer points: jitter, single-flight, refresh-ahead, stale-while-revalidate, database admission control.
8. **How do you provide read-after-write globally?**  
   Expected answer points: write/home-region routing token, wait for replica position, authoritative fallback, or synchronous propagation trade-off.
9. **How do you count clicks without slowing redirect?**  
   Expected answer points: asynchronous stream, at-least-once ingestion, idempotent/approximate aggregation, time buckets/salting for hot links, raw replay store.
10. **What happens if the analytics broker is down?**  
    Expected answer points: redirect remains available; bounded durable local buffer or explicit acceptable loss; alert/recover backlog without overload.
11. **How do expiration and cache interact?**  
    Expected answer points: cache value contains expiration; TTL no later than expiry or resolver checks it; lifecycle deletion is separate; invalidate disable.
12. **Can a random short URL be treated as private?**  
    Expected answer points: no; public bearer-like link can leak/enumerate; use authentication/authorization or a signed expiring capability for private access.
13. **How would you support multi-region writes?**  
    Expected answer points: region-safe generated IDs; alias home region/global conditional write; conflict policy; replication and partition behavior.
14. **What should be backed up?**  
    Expected answer points: authoritative mappings and policy/audit data; analytics according to business need; replication is not backup; restore/PITR tested.
15. **What would you monitor?**  
    Expected answer points: redirect success and p99, cache tiers/hot keys, mapping store, propagation lag, create conflicts, analytics loss/backlog, purge time.
