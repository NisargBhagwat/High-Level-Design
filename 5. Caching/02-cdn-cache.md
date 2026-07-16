# CDN Cache

## 1. What a CDN Cache Is

A Content Delivery Network (CDN) stores eligible content at geographically distributed edge locations close to users.

```mermaid
flowchart LR
    U1["User in Mumbai"] --> E1[("Nearby CDN edge")]
    U2["User in London"] --> E2[("Nearby CDN edge")]
    E1 --> O[("Origin")]
    E2 --> O
```

The origin may be:

- Web server
- Object storage
- API/load balancer
- Image/video service
- Another cache tier

A CDN is a shared distributed cache and delivery network, not only a static-file host.

## 2. The Problem Before a CDN

If every user reaches one origin region:

- Distant users experience high round-trip latency.
- Origin serves the same bytes repeatedly.
- Traffic spikes overload the origin.
- Bandwidth cost and connection count increase.
- Large media crosses long-distance links repeatedly.
- Origin IP/infrastructure is exposed more directly.

A CDN serves reusable responses from nearby edge locations and absorbs much of the read traffic.

## 3. Cache Hit Flow

```mermaid
sequenceDiagram
    participant U as User
    participant E as CDN edge
    participant O as Origin

    U->>E: GET /images/product-42.webp
    Note over E: Fresh cached object
    E-->>U: 200 from edge
    Note over O: No origin request
```

Benefits:

- Lower latency
- Lower origin load
- Reduced long-haul transfer
- Better traffic-spike absorption

## 4. Cache Miss Flow

```mermaid
sequenceDiagram
    participant U as User
    participant E as CDN edge
    participant O as Origin

    U->>E: GET /images/product-42.webp
    Note over E: Cache miss
    E->>O: Fetch object
    O-->>E: Response + cache headers
    E-->>U: Response
    Note over E: Store if eligible
```

The first request in an edge region pays origin latency. Later requests benefit until expiry/eviction/invalidation.

## 5. CDN Cache Key

Typical base key includes:

```text
scheme + host + path + selected query strings + selected headers/cookies
```

Key design is both a correctness and hit-rate decision.

Too narrow:

- One user's personalized response can be served to another.
- Wrong language/format may be returned.

Too broad:

- Every unique tracking parameter creates a miss.
- Cookies make public assets uncacheable in practice.
- Hit ratio collapses.

Normalize or exclude irrelevant parameters such as marketing tracking IDs while retaining parameters that change content.

## 6. Origin Cache Headers

Example:

```http
Cache-Control: public, max-age=300, s-maxage=3600
```

- Browser considers `max-age=300`.
- Shared CDN considers `s-maxage=3600`.

This allows a short browser freshness window but longer shared caching with centralized purge/control.

Managed CDNs can override origin headers, but hidden overrides make behavior harder to reason about. Keep policy explicit and documented.

## 7. TTL

TTL determines freshness at the edge.

Long TTL:

- Higher hit ratio
- Lower origin traffic
- Longer stale window after change

Short TTL:

- Fresher content
- More origin requests
- Greater stampede risk at expiration

Use long TTL for immutable/versioned content, short or revalidated TTL for mutable content.

## 8. Revalidation

When an object is stale, the edge can send a conditional request:

```http
If-None-Match: "asset-v7"
```

Origin returns:

- `304` to refresh freshness without body transfer
- `200` with changed object

Revalidation still consumes origin requests but reduces transfer.

## 9. Versioned URLs

Best strategy for static content:

```text
/assets/app.92d1ab.js
/images/product-42.v8.webp
```

Use long immutable TTL. A content change creates a new URL.

Advantages:

- No stale-content ambiguity
- No mass invalidation required
- Rollback can reference old URL
- Edge and browser cache safely

## 10. Purge or Invalidation

CDNs often support invalidating:

- Exact path
- Path prefix/wildcard
- Cache tag/surrogate key
- Entire distribution, usually expensive and disruptive

Purge is asynchronous across edge locations. During propagation, some users may still see old content.

Use purge for urgent mutable content; use versioned URLs for normal deployments.

## 11. Cache Tags

A response can be associated conceptually with tags:

```text
product:42
category:shoes
tenant:9
```

Updating product 42 invalidates all cached pages carrying `product:42` without knowing every URL.

New problems:

- Tag support is CDN-specific.
- Tag cardinality and limits matter.
- Incorrect tagging leaves stale pages or purges too broadly.

## 12. Origin Shield and Multi-Tier Caching

Without shielding, many edge locations can miss and hit origin independently.

```mermaid
flowchart LR
    E1[("Edge 1")] --> S[("Regional shield cache")]
    E2[("Edge 2")] --> S
    E3[("Edge 3")] --> S
    S --> O[("Origin")]
```

The shield consolidates misses and improves origin hit ratio.

Trade-off: an extra hop on shield misses and another critical cache tier.

## 13. Request Coalescing

When many requests miss the same key, the edge can allow one origin fetch while others wait.

```text
1,000 edge requests -> 1 origin request -> shared response
```

This prevents cache stampede at an edge. Coalescing behavior and wait limits depend on implementation.

## 14. Stale-While-Revalidate

The CDN serves stale content immediately while one background request refreshes it.

```http
Cache-Control: public, max-age=60, stale-while-revalidate=300
```

Benefits:

- Low latency during refresh
- Fewer synchronized misses

Cost:

- Users may receive stale data during the allowed window.

Use only where this staleness is acceptable.

## 15. Stale-If-Error

```http
Cache-Control: public, max-age=60, stale-if-error=86400
```

The edge may serve stale content when origin fails.

This can dramatically improve availability for catalog pages and static content.

It can be unsafe for:

- Revoked permissions
- Current inventory decision
- Live price authorization
- Security-sensitive configuration

State whether stale fallback is allowed per endpoint.

## 16. Dynamic API Caching

CDNs can cache API responses when:

- Requests are read-only.
- Response is shared/public or safely partitioned.
- Cache key includes all representation inputs.
- Freshness requirement is defined.
- Invalidation or short TTL is available.

Good examples:

- Public product details
- Weather snapshots
- Public article pages
- Configuration with bounded staleness

Poor examples:

- Personalized account balance
- Authorization decisions
- Shopping cart without user-specific key/security
- Non-idempotent mutation responses

## 17. Personalization

Personalized pages reduce sharing because each user/segment produces a variant.

Strategies:

- Cache public shell, fetch private data separately.
- Cache by low-cardinality segment, not unique user, where business-safe.
- Perform limited edge-side composition.
- Mark private response uncacheable at shared edge.

Never vary public cached content by an untrusted header unless the CDN removes/controls spoofing.

## 18. Cookies and Authorization Headers

Forwarding all cookies to origin can:

- Make every request key unique
- Prevent caching
- Leak personalization if key omits relevant cookie

Whitelist only cookies/headers required to select content.

Authenticated responses need explicit shared-cache semantics. The safest default is not to share them unless architecture deliberately partitions and protects the cache key.

## 19. Signed URLs and Signed Cookies

Private media can be cached at edge while access is controlled by time-bounded signed requests.

Flow:

1. Authorized application issues signed URL/cookie.
2. CDN validates signature and expiry.
3. Edge serves cached object if authorized.

Questions:

- Is signature part of cache key or validated separately?
- How is revocation handled before expiry?
- Can users share URL?
- Is origin directly accessible?

Short expiry limits exposure but increases refresh calls.

## 20. Origin Protection

Configure origin to accept only trusted CDN traffic where possible.

Otherwise users can:

- Bypass edge access control
- Avoid rate limits/WAF
- Overload origin directly
- Fetch private objects

Use authenticated origin requests, network restrictions, private storage access, and origin validation.

## 21. Negative Caching

Caching `404`, `403`, or `5xx` responses can protect origin from repeated invalid requests, but creates risk:

- Newly created content remains hidden by cached `404`.
- Temporary authorization failure persists.
- A brief origin failure becomes a cached outage.

Use short, error-specific TTL and avoid caching transient errors broadly unless intentionally using stale/failure policy.

## 22. Compression and Content Negotiation

CDNs may cache compressed variants or compress at edge.

Correct variant selection uses headers such as:

```http
Vary: Accept-Encoding
```

Modern image format negotiation may vary by controlled `Accept` handling or explicit URL transformation parameters.

Unbounded query-based image transformations can be abused to generate infinite variants. Whitelist sizes/formats and rate-limit misses.

## 23. Large Files and Range Requests

CDNs support byte-range caching for video and downloads.

Benefits:

- Seek/resume without full transfer
- Edge delivery of popular segments

Requirements:

- Stable object version/ETag
- Correct range semantics
- Immutable/versioned content where possible
- Origin support for partial content

## 24. Cache Warming

Pre-fetching important URLs after deployment can reduce cold misses.

Useful for:

- Critical static assets
- Expected launch traffic
- Popular regional content

Costs:

- Warming every edge/URL can be expensive or impossible.
- Predicted content may never be requested.
- Warm traffic can overload origin after deployment.

Prefer organic demand plus shielding/coalescing, and warm only known critical paths.

## 25. Failure Scenarios

### Origin Is Down

Fresh edge hits continue. Stale-if-error may extend service. Misses fail.

### Bad Content Cached

One incorrect origin response spreads globally.

Mitigation: versioning, validation before release, targeted purge, fast rollback.

### Cache Key Omits User Dimension

User A's data leaks to user B.

Mitigation: do not shared-cache private data by default; audit key and headers.

### Simultaneous TTL Expiry

Edges hit origin together.

Mitigation: TTL jitter, shield, stale-while-revalidate, request coalescing.

### Purge Is Slow

Some regions remain stale.

Mitigation: version URL for correctness-critical changes and treat purge as best-effort propagation.

## 26. Metrics

Track:

- Cache hit ratio by status/path/region
- Byte hit ratio
- Origin request rate
- Edge and origin latency
- Miss reason: cold, expired, invalidated, bypass
- `Age` distribution
- Error rate at edge and origin
- Purge propagation time
- Shield hit ratio
- Top cache keys and variants
- Stale response rate
- Egress cost

High request hit ratio with low byte hit ratio may mean large objects still miss.

## 27. Benefits

- Global read latency reduction
- Origin load and bandwidth reduction
- Traffic-spike absorption
- Better static/media delivery
- Availability from fresh/stale edge content during origin incidents
- Centralized TLS, access control, WAF, and request filtering capabilities

## 28. Costs and New Problems

- Stale content across many edge locations
- Cache-key correctness/security risk
- Purge propagation and vendor limits
- Cold misses from many regions
- Debugging multiple cache tiers
- Additional cost and provider dependency
- Inconsistent edge/origin behavior
- Personalized content reduces hit rate

## 29. Common Misconceptions

### "A CDN is only for static files"

It can cache safe dynamic/API responses and provide delivery/security features.

### "Purge is immediate everywhere"

It propagates and may take time; versioned URLs are stronger.

### "A high TTL always improves performance"

It can create unacceptable staleness and painful rollback.

### "Authorization header automatically prevents caching"

HTTP/shared-cache behavior and CDN configuration must be examined explicitly.

### "CDN hides the origin automatically"

Origin must be restricted; otherwise it may be bypassed.

### "Hit ratio alone proves success"

Measure byte hit ratio, latency, freshness, origin load, and correctness.

## 30. Design Checklist

- What content is public and shareable?
- What is the cache key?
- Which query parameters, headers, and cookies vary content?
- What freshness/staleness is acceptable?
- Can URLs be versioned?
- What is purge strategy and propagation expectation?
- Are stale-while-revalidate or stale-if-error allowed?
- Is origin protected from direct access?
- How are private objects authorized?
- Are error responses cached?
- Is origin shield/request coalescing available?
- How will hit ratio and correctness be monitored?

## 31. AWS Example Without Product Dependence

Amazon CloudFront can cache public content from S3 or an application origin, use an origin access mechanism, and separate cache policy from origin request policy. Versioned assets use long TTL; mutable API responses use explicit keys and short freshness. The core design remains standard HTTP caching and origin protection.

## 32. Interview Summary

- CDN is a geographically distributed shared edge cache.
- A hit serves near the user; a miss fetches from origin and may store the response.
- Cache-key design determines both correctness and hit ratio.
- Use versioned immutable URLs for static assets.
- Purges propagate asynchronously and should not be the primary deployment mechanism.
- Origin shield, coalescing, stale-while-revalidate, and TTL jitter protect origin.
- Personalized/authenticated data requires explicit safe keying or bypass.
- Measure request hit ratio, byte hit ratio, latency, origin load, and staleness.

## 33. Popular Interview Questions

### 1. How does a CDN work?

Expected answer points:

- DNS/routing sends user to nearby edge.
- Edge serves fresh cache hit or fetches origin on miss.
- Response is cached according to policy/key.

### 2. What is a CDN cache key?

Expected answer points:

- Host/path plus selected query/header/cookie dimensions.
- Too narrow leaks/wrong content; too broad lowers hit ratio.

### 3. How do you invalidate CDN content?

Expected answer points:

- Prefer versioned URLs.
- Purge exact paths/tags for urgent mutable content.
- Purge is asynchronous and may have limits/cost.

### 4. What is origin shielding?

Expected answer points:

- Regional cache between many edges and origin.
- Consolidates misses and protects origin.
- Adds another hop/tier.

### 5. What is stale-while-revalidate?

Expected answer points:

- Serve stale immediately while refreshing in background.
- Reduces latency/stampede.
- Only safe within accepted staleness window.

### 6. How do you cache personalized content?

Expected answer points:

- Prefer public shell plus private API.
- If shared caching, include safe identity/segment and authorization semantics.
- Avoid user data leakage.

### 7. How does CDN prevent cache stampede?

Expected answer points:

- Request coalescing, shield cache, TTL jitter, refresh-ahead/stale-while-revalidate.

### 8. Request hit ratio versus byte hit ratio?

Expected answer points:

- Request ratio counts requests served from cache.
- Byte ratio measures bytes served from cache.
- Large misses can make byte ratio poor despite high request ratio.

### 9. How do you protect the origin?

Expected answer points:

- Restrict to CDN-authenticated/network paths.
- Prevent direct public access.
- Use rate limiting, WAF, shield, and capacity protection.

### 10. Can APIs be cached at CDN?

Expected answer points:

- Yes for safe reads with explicit key/freshness.
- Do not cache mutations or sensitive personalized data carelessly.
- Validate critical data at source.

