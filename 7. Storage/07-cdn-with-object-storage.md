# CDN With Object Storage

## 1. The Problem Without a CDN

Suppose a video/image application stores objects in one region and serves every download directly from the origin.

```mermaid
flowchart LR
    U1["User in India"] --> O["Object storage origin"]
    U2["User in Europe"] --> O
    U3["User in America"] --> O
```

At scale:

- Distant users experience network latency.
- The origin serves the same popular bytes repeatedly.
- Traffic spikes hit one origin path.
- Origin egress/request load increases.
- TLS/DDoS/access controls must be handled at origin scale.

## 2. What a CDN Is

A Content Delivery Network caches content at geographically distributed edge locations close to users.

```mermaid
flowchart LR
    U["User"] --> E["Nearby CDN edge"]
    E -->|"cache miss"| O["Private object storage origin"]
    O --> E
    E --> U
```

On a cache hit, the edge serves the object without fetching it from the origin.

AWS example: Amazon CloudFront with Amazon S3 as origin.

## 3. Why Object Storage Is a Good Origin

Object storage provides:

- Durable scalable blob storage
- HTTP/API retrieval
- Immutable/versioned object keys
- Large-object and range support
- Low operational overhead

The CDN adds:

- Geographic edge caching
- TLS and domain handling
- Request filtering/security integration
- Signed private delivery
- Origin protection/offload

Together they form a common architecture for images, video, software, documents, and static web assets.

## 4. Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant E as CDN edge
    participant O as Object origin
    C->>E: GET /assets/app.3fa91.js
    alt Fresh cache hit
        E-->>C: Cached object
    else Cache miss/expired
        E->>O: Origin GET
        O-->>E: Object + cache headers
        E->>E: Store according to policy
        E-->>C: Object
    end
```

The first request in an edge region may be slower; later requests are served near users until expiry/eviction.

## 5. Cache Hit Ratio

```text
cache hit ratio = edge cache hits / cacheable requests
```

Higher hit ratio usually means:

- Lower user latency
- Fewer origin requests
- Lower origin transfer/load

But do not cache private or dynamic variants under an overly broad shared key. Correctness and security are more important than hit ratio.

## 6. Cache Key

The cache key determines which requests share a cached response.

It may include selected:

- Host/path
- Query parameters
- Headers
- Cookies
- Device/language variants

Too broad:

- One user's private response can be served to another.

Too narrow:

- Every request becomes a unique cache entry and hit ratio collapses.

Forward only request attributes the origin needs, and include in the cache key every attribute that changes the response.

## 7. TTL and Freshness

Freshness can be controlled by:

- Origin `Cache-Control`
- `Expires`
- CDN minimum/default/maximum TTL policy
- Cache behavior overrides

Example:

```http
Cache-Control: public, max-age=31536000, immutable
```

This is safe for content-hashed immutable names because a changed file receives a new URL.

## 8. Immutable Versioned Keys

Prefer:

```text
/images/product-42/hero-v8.webp
/assets/app.3fa91c.js
```

over overwriting:

```text
/images/product-42/hero.webp
/assets/app.js
```

Deployment flow:

1. Upload new version under new key.
2. Verify availability.
3. Update database/HTML manifest pointer.
4. Old clients continue reading old valid object.
5. Remove old versions after safety/rollback window.

This avoids invalidation races and allows long TTLs.

## 9. Cache Invalidation

Invalidation asks CDN edges to remove/expire cached paths before normal TTL.

Use when:

- A sensitive object was published incorrectly.
- A non-versioned object must change urgently.
- Legal/security removal is required.

Costs/problems:

- Propagation is not instantaneous everywhere.
- Requests return to origin after invalidation.
- Broad wildcard invalidation can create an origin traffic spike.
- It may cost money beyond included quotas.

Versioned URLs are the normal update mechanism; invalidation is an exception/control.

## 10. Revalidation

When cached content expires, the CDN can conditionally ask the origin whether it changed using validators such as ETag or last-modified time.

If unchanged, origin can return `304 Not Modified`, avoiding full object transfer while refreshing freshness.

With immutable hashed objects, long freshness often removes the need for frequent revalidation.

## 11. Edge Eviction

A TTL is an upper freshness rule, not a promise that every edge retains the object that long. Edges can evict less-popular objects under cache pressure.

The origin must remain available and scalable for cache misses. A CDN improves origin load but does not eliminate the origin dependency.

## 12. Private S3 Origin

Modern CloudFront + S3 architecture keeps the bucket private and grants CloudFront origin access.

```mermaid
flowchart LR
    U["Internet client"] --> C["CloudFront"]
    C -->|"signed origin request via OAC"| S["Private S3 bucket"]
    U -. "denied" .-> S
```

Use CloudFront Origin Access Control (OAC) and a bucket policy scoped to the distribution/origin access. Do not make S3 public merely because content is publicly readable through the CDN.

## 13. OAC Versus OAI

Origin Access Identity (OAI) is the older CloudFront mechanism. AWS recommends Origin Access Control for modern supported S3 origins because it supports newer signing/security capabilities.

Migration must update:

- Distribution origin configuration
- Bucket policy
- Encryption/KMS permissions if applicable
- Object ownership settings
- Testing before removing old access

## 14. Website Endpoint Caveat

An S3 website endpoint is configured in CloudFront as a custom origin and does not use OAC/OAI in the same way as a normal S3 bucket origin.

Choose:

- Private S3 bucket origin + OAC for secure object delivery.
- Website endpoint only when its redirect/index/error behavior is specifically required and the public-origin implications are accepted.

## 15. Public Content

For public images/static assets:

- Bucket remains private.
- CloudFront is publicly reachable.
- Objects use immutable keys.
- Long cache TTLs are safe.
- Response headers specify content type and security/cache policy.

Public at CDN does not require public at origin.

## 16. Private Content

For paid videos/private documents:

```mermaid
sequenceDiagram
    participant U as User
    participant A as Auth API
    participant C as CloudFront
    participant S as Private S3
    U->>A: Request asset
    A->>A: Authenticate + authorize entitlement
    A-->>U: Short-lived signed CDN URL/cookie
    U->>C: GET with signed authorization
    C->>C: Verify signature, expiry, policy
    C->>S: Fetch on miss through OAC
    S-->>C: Object
    C-->>U: Content
```

Signed URLs commonly authorize one object/path. Signed cookies can authorize a group of paths for a session.

## 17. Signed CDN URL Versus Presigned S3 URL

### Signed CloudFront URL/cookie

- Uses CDN edge/cache.
- Can protect path groups and distribution policy.
- Good for repeated global private delivery.

### Presigned S3 GET

- Direct time-limited origin access.
- Simpler for occasional private download.
- Usually does not benefit from normal shared CDN caching.

Choose from request reuse, geography, security policy, operational complexity, and cost.

## 18. Authorization and Caching

Private content can still be cached safely if:

- Edge verifies entitlement token/signature.
- Cache key identifies the object representation, not each user's signature unnecessarily.
- Origin remains private.
- Responses do not leak user-specific data under shared object key.

Do not include every signed query parameter in cache key if it destroys reuse and is not needed to distinguish content, but configure forwarding/security according to CloudFront capabilities.

## 19. Query Strings, Headers, and Cookies

Only include dimensions that change representation.

Example image transformation:

```text
/image/product-42?width=400&format=webp
```

Canonicalize/allow-list sizes and formats. Unbounded arbitrary parameters create a cache-key explosion and can become a denial-of-service/cost vector.

## 20. Content Negotiation

If output varies by `Accept-Encoding`, image format, language, or device:

- Include required normalized dimension in cache key.
- Avoid forwarding all headers.
- Set correct `Vary`/CDN policy.
- Limit supported variants.

An edge function or image service can normalize requests before cache lookup.

## 21. Range Requests and Video

CDNs and S3 support byte-range requests useful for:

- Video seeking
- Resume download
- Parallel segments

Video streaming often uses segmented formats (HLS/DASH), where manifests reference immutable short media segments. CDN caches segments independently and users fetch only required quality/time ranges.

## 22. Origin Shield and Request Collapsing

A shield/mid-tier cache can consolidate misses from many edges before origin.

Conceptually:

```mermaid
flowchart LR
    E1["Edge 1"] --> SH["Regional shield"]
    E2["Edge 2"] --> SH
    E3["Edge 3"] --> SH
    SH --> O["S3 origin"]
```

This improves hit ratio at an upper layer and reduces origin requests, especially for globally distributed but moderately popular objects. It adds cost/another path to analyze.

## 23. Cache Stampede on Expiry

If a very popular object expires simultaneously across edges, many misses can reach origin.

Mitigations:

- Immutable long-lived objects
- TTL jitter where controlled
- Stale-while-revalidate/stale-on-error behavior where supported/appropriate
- Origin shield/request collapsing
- Pre-warming only for known critical content
- Scalable origin and rate protection

## 24. Error Caching

CDNs can cache errors such as `404` for a configured time.

Benefits:

- Protects origin from repeated requests for missing objects.

Risks:

- Upload completes shortly after a cached `404`, but users continue seeing not found.
- Temporary `5xx` persists too long.

Use shorter negative TTLs for eventually published paths or immutable publication flow that uploads before exposing URL.

## 25. Stale Content During Origin Failure

Serving stale cached content can improve availability for non-sensitive immutable/static content when origin is unavailable.

Trade-off:

- Availability improves.
- Freshness decreases.

Do not serve stale authorization, revoked private content, or rapidly changing safety-critical data without explicit policy.

## 26. Multi-Origin and Failover

A CDN can route different paths to different origins or fail over for configured errors.

Examples:

```text
/assets/* -> S3
/api/*    -> API load balancer
/images/* -> image transformation service
```

For S3 regional failover, destination bucket must contain the required objects, use correct keys/KMS/policies, and have understood replication RPO. CDN failover cannot recover objects never replicated.

## 27. Uploads Through CDN

CDNs are primarily used for delivery, but CloudFront can forward supported write methods to configured origins and OAC can sign dynamic S3 requests when configured.

For most user uploads, direct presigned S3 multipart upload is simpler and avoids edge cache semantics. Use CDN/acceleration for upload only when global network performance and security/feature requirements justify it.

## 28. CORS

Browser upload/download across origins requires correct CORS behavior.

Configure:

- Allowed origins, methods, and headers narrowly
- Exposed headers needed by client, such as checksums/ETag where appropriate
- Preflight cache behavior
- CDN forwarding/cache key for origin/preflight headers

CORS is a browser policy, not authentication. A server/client outside the browser can still call a publicly permitted endpoint.

## 29. Security Controls

Use:

- Private S3 origin + OAC
- TLS and modern security policy
- AWS WAF/rate controls where needed
- Signed URLs/cookies for private content
- Geographic restrictions only when business requires them
- Response security headers
- Least-privilege S3/KMS policy
- Access logs and anomaly alerts
- No sensitive data in public cache key/URL

Protect against cache poisoning by allow-listing forwarded headers/query parameters and validating origin responses.

## 30. Cache Poisoning

Cache poisoning occurs when an attacker causes a harmful/incorrect response to be stored under a key later served to others.

Prevent with:

- Normalize paths/query parameters.
- Include every response-varying input in key.
- Do not forward untrusted headers that alter response but are absent from key.
- Validate transformed content.
- Separate user-specific dynamic responses from public caches.
- Restrict origin access so attackers cannot replace objects.

## 31. Logging and Observability

Monitor:

- Cache hit/miss ratio
- Edge and origin latency
- Requests/bytes by status/path/region
- `4xx` and `5xx` rates
- Origin request/transfer volume
- Invalidation count/status
- Signed URL failures
- WAF blocks/rate limits
- S3/KMS access-denied errors
- Top objects and low-hit query variants
- Data transfer and request cost

Sample/partition access logs and protect privacy; URLs can contain identifiers/tokens if poorly designed.

## 32. Cost Model

Costs can include:

- CDN data transfer to users
- CDN requests
- Origin-to-CDN transfer according to current pricing
- S3 GET requests
- Invalidations
- Edge/shield/functions/security features
- Log delivery/storage/analytics
- Poor hit ratio due to cache-key fragmentation

Higher hit ratio is often cost-efficient, but large cold objects requested once may gain less caching value.

## 33. Deployment Example: Static Web Assets

```mermaid
flowchart LR
    CI["CI build"] -->|"upload hashed assets"| S["Private S3 bucket"]
    CI -->|"publish HTML/manifest"| S
    U["Browser"] --> C["CloudFront"]
    C --> S
```

Policy:

- Hashed JS/CSS/images: one-year immutable cache.
- HTML/manifest: short TTL/revalidation because it points to latest hashes.
- Deploy assets first, manifest second.
- Retain old assets through rollback/browser-cache window.

## 34. Example: Private Video Platform

- Source/renditions stored under immutable S3 keys.
- Private bucket accessible only by CloudFront OAC and processing roles.
- Entitlement API issues short signed cookie for video path.
- HLS/DASH segments use long edge TTL.
- Manifest can have shorter TTL.
- Revocation policy defines maximum signed-cookie duration and cache behavior.
- Access logs feed security/analytics pipeline.

## 35. Failure Scenarios

### Old asset remains after deployment

Mutable URL had long TTL. Move to content-hashed versioned URLs; invalidate only as emergency.

### Private content leaks between users

Authorization-varying response was shared under same cache key or origin was public. Separate/correct cache policy and signed access.

### S3 is private but CloudFront gets 403

Check OAC/distribution bucket policy, object ownership, KMS key policy, origin type/path, and request signing behavior.

### Origin traffic spikes after invalidation

Broad invalidation emptied caches. Use versioned deployment, shield, controlled warming, and origin protection.

### New upload returns cached 404

Negative cache TTL is too long or URL was exposed before object. Publish object first and use controlled error TTL.

### Regional replica serves stale object

Replication is asynchronous. Failover needs known RPO/version/current-pointer strategy.

## 36. Advantages

- Lower global latency
- Origin offload and burst absorption
- Reduced repeated origin data transfer/requests
- Private-origin security boundary
- Scalable public/private delivery
- TLS, WAF, signed access, and edge features

## 37. Limitations and New Problems

- Stale content and invalidation complexity
- Cache-key/security mistakes can leak data
- First-request cache misses
- Multi-layer debugging
- Additional cost and configuration
- Regional failover still depends on replicated origin data
- Edge eviction means origin remains necessary

## 38. Common Misconceptions

### "CDN stores the permanent source"

No. Edge copies are caches and can be evicted; object storage remains origin/source.

### "Long TTL means the object stays at every edge"

TTL controls freshness, not guaranteed retention.

### "Make S3 public so CloudFront can read it"

No. Use private S3 origin and OAC in modern designs.

### "Invalidation is the normal deployment mechanism"

Immutable versioned keys are safer and more cache-efficient.

### "CORS secures the object"

CORS restricts browser behavior; authorization and origin policy secure data.

## 39. Design Checklist

- Public or private content?
- Object origin private and CDN-only access?
- Immutable/versioned keys and deployment order?
- Cache key: path/query/header/cookie dimensions?
- TTL/revalidation/error-cache policy?
- Invalidation emergency process?
- Signed URL or cookie scope and expiry?
- Revocation/freshness requirement for private content?
- Range/segment/video support?
- Origin shield/stale-on-error needs?
- Multi-region replica and known RPO?
- CORS and browser upload/download behavior?
- WAF/rate limit/cache-poisoning protection?
- Hit ratio, origin load, latency, errors, and cost metrics?

## 40. Official References

- [Restrict access to an S3 origin with CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [CloudFront request and response behavior for S3 origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RequestAndResponseBehaviorS3Origin.html)

## 41. Interview Summary

A CDN caches object-storage content near users, reducing latency and repeated origin load. Keep S3 private and grant CloudFront access through OAC. Use immutable versioned keys and long TTLs; update a manifest/database pointer rather than overwriting cached paths. The cache key must include every input that changes the response while excluding unnecessary high-cardinality values. Use signed CloudFront URLs/cookies for private delivery, short negative caching for newly published paths, range/segments for video, and replication-aware origin failover. Monitor hit ratio, origin requests, errors, latency, security, and cost.

## 42. Popular Interview Questions

### 1. Why put a CDN in front of object storage?

Expected answer points:

- Lower global latency, cache repeated bytes, absorb bursts, reduce origin load.
- Add private delivery/security and edge features.

### 2. What is a cache key?

Expected answer points:

- Request attributes defining one cached representation.
- Include all response-varying dimensions, exclude unnecessary values to preserve reuse.

### 3. How do you update cached static assets safely?

Expected answer points:

- Immutable content-hashed/versioned key, upload first, update manifest pointer.
- Long TTL; invalidation only urgent exception.

### 4. How does CloudFront access private S3?

Expected answer points:

- Origin Access Control signs origin request; scoped bucket/KMS policy permits distribution.
- Internet users cannot access bucket directly.

### 5. Signed CloudFront URL versus presigned S3 URL?

Expected answer points:

- CloudFront signed access retains edge delivery/cache and path policies.
- S3 presign is simpler direct temporary origin access.

### 6. What causes low cache hit ratio?

Expected answer points:

- Short TTL, unique query/cookies/headers, unpopular objects, eviction, uncacheable responses.
- Normalize/allow-list cache key and use immutable content.

### 7. What is cache invalidation?

Expected answer points:

- Force cached path stale/removal before TTL.
- Propagation/origin spike/cost; versioned URLs preferred.

### 8. How can a CDN leak private data?

Expected answer points:

- User-specific response cached under shared key or public origin/access mistake.
- Signed authorization, correct cache variation, private OAC origin, no personal shared response.

### 9. How do CDNs support video?

Expected answer points:

- Range requests or HLS/DASH immutable segments/manifests.
- Edge caches segments, signed access for private streams.

### 10. How do you design CDN origin failover?

Expected answer points:

- Replicated alternate origin with KMS/policy/key parity and health/error rules.
- Understand async replication RPO and stale/current-version selection.

