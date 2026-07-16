# Browser Cache

## 1. What a Browser Cache Is

A browser cache stores previously downloaded HTTP responses on the user's device so later requests can reuse them without downloading the full content again.

It commonly stores:

- JavaScript and CSS bundles
- Images, fonts, and icons
- HTML when explicitly cacheable
- API responses when headers permit it
- Redirects and error responses in some cases

The browser, not the application server, performs the final caching decision according to HTTP rules, response headers, request mode, and browser policy.

## 2. The Problem Before Browser Caching

Without caching, every page visit downloads the same assets again:

```mermaid
sequenceDiagram
    participant U as Browser
    participant O as Origin server

    U->>O: GET /app.js
    O-->>U: 2 MB JavaScript
    U->>O: GET /logo.png
    O-->>U: 200 KB image
    Note over U,O: Repeated again on the next page load
```

This causes:

- Slower page loads
- More user bandwidth consumption
- More server and CDN traffic
- Higher cost
- Poor performance on slow or high-latency networks

Browser caching moves reusable bytes close to the user.

## 3. Fresh Cache Hit

If a stored response is still fresh, the browser may reuse it without contacting the network.

```mermaid
sequenceDiagram
    participant P as Page
    participant B as Browser cache
    participant O as Origin

    P->>B: Need /assets/app.abc123.js
    B-->>P: Fresh cached response
    Note over O: No request reaches origin
```

This provides the lowest latency and removes origin work entirely.

## 4. Stale Entry and Revalidation

A stale response does not always require a full download. The browser can ask whether it changed.

```mermaid
sequenceDiagram
    participant B as Browser
    participant O as Origin

    B->>O: GET /profile, If-None-Match: "v7"
    O-->>B: 304 Not Modified
    Note over B: Reuse cached body
```

If changed, the server returns `200` with the new representation and validator.

## 5. `Cache-Control`

`Cache-Control` is the main HTTP caching header.

Example:

```http
Cache-Control: public, max-age=31536000, immutable
```

Important directives:

| Directive | Meaning |
|---|---|
| `max-age=N` | Response is fresh for `N` seconds in the receiving cache |
| `s-maxage=N` | Freshness for shared caches such as CDN; overrides `max-age` there |
| `public` | Shared caches may store it even when it might otherwise be restricted |
| `private` | Only a private cache such as the user's browser should store it |
| `no-cache` | May store, but must revalidate before reuse |
| `no-store` | Do not intentionally store the response in HTTP caches |
| `must-revalidate` | Once stale, do not reuse without successful validation |
| `immutable` | Content will not change during freshness lifetime |
| `stale-while-revalidate=N` | May serve stale while refreshing in background for a window |
| `stale-if-error=N` | May serve stale during origin error for a window |

`no-cache` does **not** mean "do not cache." That is `no-store`.

## 6. Freshness Lifetime

With:

```http
Cache-Control: max-age=600
```

the browser can reuse the response for roughly ten minutes without validation.

The effective age considers headers such as `Date`, stored time, and `Age` when a shared cache was involved.

Long TTL improves performance but increases how long changed content can remain visible unless the URL changes.

## 7. ETag Validator

An ETag identifies a representation version.

Response:

```http
HTTP/1.1 200 OK
ETag: "profile-42-v7"
Cache-Control: private, no-cache
```

Revalidation:

```http
GET /profiles/42
If-None-Match: "profile-42-v7"
```

Server returns:

- `304 Not Modified` if representation is unchanged
- `200 OK` with new content and ETag if changed

ETags should change whenever the selected representation changes.

## 8. Strong and Weak ETags

- Strong ETag: byte-for-byte representation identity.
- Weak ETag, prefixed `W/`: semantically equivalent but not necessarily byte-identical.

```http
ETag: W/"article-v12"
```

Weak validators are useful for revalidation but unsuitable for operations requiring byte-range identity in some HTTP semantics.

## 9. `Last-Modified`

The server can provide:

```http
Last-Modified: Tue, 14 Jul 2026 08:00:00 GMT
```

Browser validates using:

```http
If-Modified-Since: Tue, 14 Jul 2026 08:00:00 GMT
```

Limitations:

- Timestamp precision may be coarse.
- Clock/metadata behavior can be misleading.
- Multiple changes within one timestamp unit may be missed.

ETags are usually more precise for generated/API resources.

## 10. Cache Key

The browser normally keys HTTP cache by request URI plus method and selected request properties according to HTTP rules.

Responses may vary by header:

```http
Vary: Accept-Encoding, Accept-Language
```

This tells caches that compressed/uncompressed or language-specific representations are different variants.

Using `Vary: *` effectively prevents normal reuse. Varying on high-cardinality headers such as the full `User-Agent` can destroy cache efficiency.

## 11. Versioned Static Assets

Best practice for immutable assets:

```text
/assets/app.4f8c1a.js
/assets/styles.91ad20.css
```

Headers:

```http
Cache-Control: public, max-age=31536000, immutable
```

When content changes, the build emits a new filename. The old cached URL remains correct forever, and HTML references the new URL.

This avoids trying to purge millions of browser caches.

## 12. HTML Caching Strategy

HTML often references versioned assets, so it must discover new asset names reasonably quickly.

Common strategy:

```http
Cache-Control: no-cache
ETag: "home-v108"
```

The browser stores HTML but revalidates it. A fully static site may use a short `max-age` or versioned document URLs.

Using one-year immutable caching for mutable HTML can lock users onto an old application shell.

## 13. API Response Caching

Public product metadata:

```http
Cache-Control: public, max-age=60
ETag: "product-42-v18"
```

Private profile:

```http
Cache-Control: private, no-cache
ETag: "user-9-v6"
```

Sensitive response:

```http
Cache-Control: no-store
```

Select policy by confidentiality and freshness, not by whether the URL is an API.

## 14. Authenticated Responses

Risks include:

- Shared device exposes data after logout.
- Shared proxy/CDN caches one user's response for another.
- Back button reveals sensitive pages.

Guidelines:

- Use `private` for user-specific cacheable responses.
- Use `no-store` for highly sensitive information.
- Never mark personalized content `public` without a safe user-specific key and explicit design.
- Logout should clear application state, but it cannot recall data already exposed or downloaded.
- Authorization must always be checked at the server; cache control is not access control.

## 15. Browser Reload Behavior

Normal navigation, reload, hard reload, and developer-tool settings can send different cache-control request directives.

Do not use a manual hard reload as evidence that production cache headers are correct. Test ordinary navigation and repeat visits.

## 16. HTTP Cache Versus Memory/Disk Cache

Browsers may store entries in:

- Memory cache for fast current-session reuse
- Disk cache across restarts
- Back-forward cache for entire page snapshots
- Service worker-managed Cache Storage

These are distinct mechanisms. Developer tools may label them differently.

## 17. Service Worker Cache

A service worker can intercept requests and implement application-controlled strategies:

- Cache first
- Network first
- Stale-while-revalidate
- Offline fallback

Benefits:

- Offline support
- Fine control over assets and API responses

New problems:

- Version and activation complexity
- Old service worker can keep serving stale application code
- Security scope
- Manual cleanup/migration of cache names
- More difficult debugging

Use service workers when offline/application behavior needs them, not as a default replacement for correct HTTP headers.

## 18. Example: Web Application Deployment

Assets:

```text
index.html                 -> no-cache with ETag
app.a81f4d.js              -> 1 year, immutable
styles.790c2e.css          -> 1 year, immutable
logo.4310ac.png            -> 1 year, immutable
```

Deployment sequence:

1. Upload new hashed assets.
2. Verify they are reachable.
3. Publish new HTML referencing them.
4. Keep old assets available while old HTML may exist.
5. Delete old assets only after a safe retention period.

Deleting old assets immediately can break users with cached old HTML.

## 19. Example: User Updates Profile

If profile GET is cached:

1. `PUT /me` commits version `v12`.
2. Response returns updated profile and ETag `v12`.
3. Client updates its local state.
4. Subsequent GET uses `If-None-Match` or bypasses old entry.
5. Server returns `v12` or newer.

For read-your-writes behavior, do not rely only on an old browser cache entry. Use returned representation/version and correct revalidation.

## 20. Negative Caching

Browsers may cache redirect and error responses when allowed.

Caching a `404` can reduce repeated requests, but if the resource is created shortly afterward, users may continue seeing not found.

Use short TTLs for mutable negative results and avoid long permanent redirects until migration is certain.

## 21. Range and Partial Responses

Media/download clients may request byte ranges. Validators help ensure ranges belong to the same representation.

Changing content at one URL while old ranges are cached can corrupt assembly. Version immutable media URLs and provide stable validators.

## 22. Benefits

- Lowest possible network latency on fresh hit
- Reduced user bandwidth
- Lower origin/CDN load
- Faster repeat navigation
- Better resilience to transient network problems
- Potential offline behavior with service worker

## 23. Costs and New Problems

- Stale content on user devices
- Hard to invalidate already cached responses
- Security risk for personalized data
- Incorrect `Vary` causes wrong variant or low hit rate
- Deployment ordering problems
- Multiple browser cache layers complicate debugging
- Service worker lifecycle can preserve old code

## 24. Observability and Testing

Inspect:

- `Cache-Control`, `ETag`, `Last-Modified`, `Vary`, `Age`
- Network request status `200` versus `304`
- Transfer size versus resource size
- Repeat-navigation load time
- Asset URL changes between releases
- CDN and origin request counts

Test:

- First visit and repeat visit
- Normal reload
- Login/logout on shared browser profile
- Deployment while old page is open
- Offline/poor network if supported
- Language and compression variants

Browser hit rate is difficult to observe centrally because a fresh hit may make no request. Use real-user monitoring and compare resource timing/transfer sizes where available.

## 25. Common Misconceptions

### "`no-cache` disables caching"

It allows storage but requires validation before reuse.

### "`no-store` clears every previous copy"

It instructs caches not to store the current response; it does not guarantee erasure of all previously stored or downloaded data.

### "Changing a file on the server updates cached users"

Not while a fresh cached response is valid at the same URL.

### "ETag removes all network traffic"

Revalidation still needs a request/response, though `304` avoids the body.

### "Query strings are never cached"

Modern HTTP caches can cache them; policy and cache key determine behavior.

### "Browser caching is enough for global performance"

It helps repeat users. First visits still benefit from CDN and optimized origin delivery.

## 26. Design Checklist

- Is the resource public, private, or sensitive?
- How long can it remain stale?
- Can its URL change when content changes?
- Should it use immutable versioned naming?
- Is revalidation supported with ETag?
- Which request headers change representation?
- Is `Vary` minimal and correct?
- What happens after deployment or rollback?
- Can old HTML still reference old assets?
- Does logout/private-device behavior meet security needs?
- Is a service worker truly required?
- How will repeat-visit behavior be tested?

## 27. AWS Example Without Product Dependence

A static application may serve versioned JavaScript/images through Amazon CloudFront and S3. The HTML revalidates frequently while hashed assets use a long immutable lifetime. The browser behavior comes from HTTP headers and URLs; the AWS services are only delivery implementations.

## 28. Interview Summary

- Browser cache stores HTTP responses close to the user.
- Fresh hits avoid the network; stale entries can revalidate with ETag or `Last-Modified`.
- `max-age` controls freshness, `no-cache` requires revalidation, and `no-store` prevents intentional storage.
- Use content-hashed URLs with long immutable TTL for static assets.
- Keep mutable HTML/API resources short-lived or revalidated.
- `Vary` defines representation variants and can affect correctness/hit rate.
- Personalized data should use private/no-store policies according to sensitivity.
- Browser cache cannot be reliably purged globally, so versioning is the strongest invalidation method.

## 29. Popular Interview Questions

### 1. How does browser caching work?

Expected answer points:

- Browser stores eligible HTTP responses keyed by request/variant.
- Fresh response is reused locally.
- Stale response may be conditionally revalidated.

### 2. Difference between `no-cache` and `no-store`?

Expected answer points:

- `no-cache`: store but validate before reuse.
- `no-store`: do not intentionally store.
- Neither is an authorization mechanism.

### 3. What is an ETag?

Expected answer points:

- Representation version validator.
- Client sends `If-None-Match`.
- Server returns `304` if unchanged or `200` with new body.

### 4. Why use hashed asset filenames?

Expected answer points:

- New content gets new URL.
- Old content remains correct under long immutable cache.
- Avoids impossible mass browser invalidation.

### 5. How should HTML and JavaScript be cached?

Expected answer points:

- HTML short TTL or `no-cache` revalidation.
- Hashed JS/CSS long `max-age, immutable`.
- Deploy assets before HTML and retain old assets safely.

### 6. What does `Vary` do?

Expected answer points:

- Adds selected request headers to representation selection/cache variant.
- Prevents serving wrong encoding/language.
- High-cardinality vary reduces hit rate.

### 7. Can authenticated API responses be cached?

Expected answer points:

- Yes in private browser cache when safe.
- Sensitive data may need `no-store`.
- Shared cache requires explicit safe keying and authorization design.

### 8. Browser cache versus CDN cache?

Expected answer points:

- Browser cache is private per user/device.
- CDN is shared edge cache serving many users.
- Headers such as `private` and `s-maxage` distinguish behavior.

### 9. What is `304 Not Modified`?

Expected answer points:

- Validator matched current representation.
- Browser reuses stored body.
- Network round trip remains but body transfer is avoided.

### 10. How do you invalidate browser cache?

Expected answer points:

- Prefer new versioned URL.
- Mutable resources use short TTL or revalidation.
- Cannot reliably recall every fresh response already on devices.

