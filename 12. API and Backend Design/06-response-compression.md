# Response Compression

## 1. What Response Compression Is

Response compression encodes an HTTP representation into fewer bytes before network transfer. The client advertises supported content codings and the server selects one.

~~~http
GET /products
Accept-Encoding: br, gzip
~~~

~~~http
200 OK
Content-Type: application/json
Content-Encoding: gzip
Vary: Accept-Encoding
~~~

The client decompresses the representation before using it.

## 2. The Problem Before Compression

Text-heavy responses such as JSON, HTML, CSS, and JavaScript often contain repetition. Sending raw bytes causes:

- Higher network transfer time
- More bandwidth and egress cost
- Slower users on constrained networks
- Longer large-list/API responses

Compression trades CPU and some buffering/latency for fewer transferred bytes.

## 3. Content Negotiation

`Accept-Encoding` means the client can decode listed codings.

The server may:

- Choose a supported encoding
- Return identity/uncompressed content
- Respect quality values
- Reject only when identity is unacceptable and no supported coding exists

`Content-Encoding` states what was actually applied.

Never send compressed bytes without the correct header, and never assume every client supports the same algorithm.

## 4. Common Algorithms

### gzip

- Very widely supported
- Good general compression for text
- Moderate CPU and mature tooling

### Brotli (`br`)

- Often produces smaller text assets, especially at higher quality
- High compression levels can be expensive
- Common for static web assets and supported HTTP clients

### Identity

- No compression
- Appropriate for small or already-compressed content

Algorithm choice depends on client support, payload, CPU budget, latency, and whether content is static or dynamic.

## 5. Compressible vs Already Compressed Data

Usually compress:

- JSON
- XML
- HTML
- CSS
- JavaScript
- CSV/text
- SVG/text-based formats

Usually avoid recompressing:

- JPEG/WebP/AVIF images
- MP4/video/audio
- ZIP/gzip archives
- Many PDFs
- Encrypted payloads

Recompressing already-compressed data often saves little and consumes CPU; in some cases size increases.

Use actual content type and measured compression ratio, not only file extension.

## 6. Minimum Size Threshold

Small payloads may become slower or slightly larger because of:

- Compression headers
- Algorithm setup
- Buffering
- CPU work

Configure a measured threshold, for example:

~~~text
compress eligible responses only when size >= 1 KB
~~~

The correct value depends on network, runtime, algorithm, payload, and user geography. Benchmark rather than copying one number.

## 7. Static vs Dynamic Compression

### Static precompression

Build and store:

~~~text
app.js
app.js.gz
app.js.br
~~~

**Pros:** no request-time compression CPU; high compression level affordable.  
**Cons:** extra storage/build/cache variants; best for immutable assets.

### Dynamic compression

Compress generated JSON/HTML for each response.

**Pros:** works for personalized/dynamic content.  
**Cons:** CPU, memory, buffering, and tail-latency cost.

CDNs/reverse proxies can precompress or cache variants, but personalized private data requires correct cache policy.

## 8. Compression Level Trade-off

Higher level usually:

- Uses more CPU/time
- May use more memory
- Produces somewhat smaller output

For dynamic APIs, a moderate level often gives better total latency than maximum compression.

Measure:

~~~text
uncompressed bytes
compressed bytes
compression time
CPU per request
end-to-end latency by geography/network
~~~

Optimizing compression ratio alone can worsen user latency and reduce throughput.

## 9. Cache Variants and `Vary`

Compressed and uncompressed responses are different representations.

~~~http
Vary: Accept-Encoding
~~~

tells compatible caches to include the request encoding capability in variant selection.

Without correct variation:

- A client without gzip support may receive gzip bytes.
- Cache can serve identity content when compressed was expected.

Also consider:

- API version
- Authorization/personalization
- Content type/language
- CDN cache-key configuration

Too many negotiation dimensions fragment the cache and reduce hit ratio.

## 10. ETags and Conditional Requests

A strong entity tag for gzip bytes should not be blindly reused for different encoded bytes.

Options:

- Generate representation-specific strong ETags.
- Use weak validators when only semantic equivalence is promised.
- Let an edge layer own encoding and validators consistently.

Test:

~~~text
identity -> ETag A
gzip     -> ETag B or correct weak strategy
br       -> ETag C or correct weak strategy
~~~

Incorrect validators can corrupt cache/range behavior.

## 11. Streaming

Compression can stream incrementally, but algorithms buffer some data and may delay first bytes.

For:

- Server-sent events
- Interactive streaming
- Tiny chunks
- Low-latency logs

compression buffering can delay delivery. Configure flush behavior or disable compression for latency-sensitive streams.

For large downloadable JSON/CSV, streaming compression prevents holding the entire uncompressed and compressed payload in memory.

## 12. Range Requests

Byte ranges apply to the selected representation. Compressed bytes do not map directly to uncompressed positions.

For large downloadable objects:

- Store and serve known encoded variants consistently.
- Ensure CDN/object store handles validators and ranges.
- Avoid dynamically changing encoding during resumable download.

This is another reason to use object storage/CDN for large static files instead of application-generated responses.

## 13. CPU Saturation and Backpressure

At scale, compression can become the bottleneck:

~~~text
more RPS -> more compression CPU -> event-loop/worker saturation
-> queueing -> p99 rises
~~~

Mitigations:

- Precompress static assets.
- Move compression to proxy/CDN with measured capacity.
- Use moderate levels.
- Disable for small/already-compressed content.
- Bound concurrent compression.
- Scale CPU capacity.
- Shed optional large responses under overload.

Observe compression CPU separately where tooling permits.

## 14. Security: Compression Side Channels

Compression ratio can reveal information when:

- A response includes a secret.
- Attacker-controlled text appears in the same compressed context.
- Attacker can make many requests and observe sizes.

Historical attacks such as BREACH exploit this pattern for secrets in compressed HTTPS responses.

Mitigations depend on threat model:

- Do not reflect attacker input next to secrets.
- Avoid compressing highly sensitive mixed responses.
- Use anti-CSRF and secret-rotation practices.
- Separate secret-bearing content.
- Add randomness/padding only with careful analysis.

TLS encryption does not hide total compressed response size.

## 15. Incoming Compressed Requests

Request decompression is a separate feature and risk.

A tiny compressed body can expand massively:

~~~text
100 KB compressed -> many GB decompressed
~~~

Apply:

- Compressed-byte limit
- Decompressed-byte limit
- Expansion-ratio limit
- CPU/time limit
- Supported-encoding allowlist
- Streaming safe decompression

Do not validate only `Content-Length`; it describes encoded content length.

## 16. Node.js Example

This simplified native HTTP example chooses gzip only for an eligible JSON body. Production systems normally use a well-tested framework/proxy implementation with streaming, errors, negotiation, and limits.

~~~javascript
import http from "node:http";
import zlib from "node:zlib";

const server = http.createServer((request, response) => {
  const body = Buffer.from(
    JSON.stringify({ items: buildProductResponse() }),
    "utf8"
  );

  const acceptsGzip = /\bgzip\b/.test(
    request.headers["accept-encoding"] || ""
  );
  const shouldCompress = acceptsGzip && body.length >= 1024;

  response.setHeader("Content-Type", "application/json");
  response.setHeader("Vary", "Accept-Encoding");

  if (!shouldCompress) {
    response.setHeader("Content-Length", body.length);
    response.end(body);
    return;
  }

  zlib.gzip(body, { level: 5 }, (error, compressed) => {
    if (error) {
      response.destroy(error);
      return;
    }

    response.setHeader("Content-Encoding", "gzip");
    response.setHeader("Content-Length", compressed.length);
    response.end(compressed);
  });
});

server.listen(3000);
~~~

The regex is illustrative, not a complete `Accept-Encoding` parser. Production negotiation must handle quality values and identity correctly.

## 17. Placement

### Application

Good when response semantics/control are application-specific. Adds per-instance CPU and implementation work.

### Reverse proxy/API gateway

Centralizes policy and removes code duplication. Must understand streaming, content type, cache, and load.

### CDN

Excellent for cacheable content close to users. Personalized/private API responses may not be cacheable.

### Object storage

Store precompressed immutable variants for large/static artifacts.

Avoid compressing the same response independently at multiple layers.

## 18. Observability

Track:

- Original and transferred bytes
- Compression ratio by content type/route
- Encoding selected
- Compression CPU/time
- p50/p95/p99 latency
- Throughput and CPU saturation
- Cache hit by variant
- Compression errors
- Incoming expansion-limit rejections

Do not use raw `Accept-Encoding` strings as unbounded metric labels.

## 19. Testing

Test:

- Clients with gzip, Brotli, identity, and quality values
- Small/large and compressible/incompressible payloads
- Correct Content-Encoding and Vary
- ETag/304/cache behavior per variant
- Streaming first-byte/chunk behavior
- CPU under load
- Proxy/CDN double-compression
- Corrupt compressed data
- Incoming decompression limits
- Sensitive mixed-response threat model

Use real payloads. Repeated artificial text can produce unrealistic ratios.

## 20. Real-World Example

A product-search response averages 400 KB JSON.

Before:

- High mobile transfer time
- 4 GB/s egress at peak
- Application CPU has 60% headroom

After gzip:

- Average transfer becomes 70 KB
- Network and user latency improve
- CPU rises and p99 worsens at peak due to maximum compression level

Final design:

1. Use moderate dynamic gzip/Brotli level.
2. Compress only JSON above measured threshold.
3. Precompress static assets at build time.
4. Set Vary/cache variants correctly.
5. Disable buffering for SSE.
6. Scale/limit compression workers.
7. Re-test end-to-end, not only ratio.

## 21. AWS Example

Amazon API Gateway can compress REST API responses above a configured minimum size. CloudFront can serve/cache encoded variants for eligible content, while S3 can store precompressed static objects with correct metadata.

The service setting does not choose the business-safe threshold or solve CPU, caching, streaming, and side-channel analysis automatically.

## 22. Compression Checklist

- Client capability is negotiated correctly.
- Content-Encoding and Vary are correct.
- Only measured compressible content types are eligible.
- Small and already-compressed payloads are skipped.
- Dynamic level balances CPU and bytes.
- Static assets are precompressed where useful.
- Cache keys and validators are representation-safe.
- Streaming/range behavior is tested.
- Sensitive reflected responses are threat-modeled.
- Incoming compressed data has decompressed-size limits.
- Compression is applied at one intended layer.
- End-to-end latency, throughput, ratio, and cost are measured.

## 23. Popular Interview Questions

1. **How does HTTP response compression work?**  
   Expected answer points: Accept-Encoding negotiation; server chooses; Content-Encoding; client decodes; identity fallback.
2. **What content should not usually be compressed again?**  
   Expected answer points: compressed images/video/archives/encrypted data; low savings, CPU, possible size growth.
3. **Why use a minimum compression size?**  
   Expected answer points: setup/header/buffering overhead; tiny response can be slower/larger; benchmark threshold.
4. **gzip versus Brotli?**  
   Expected answer points: client support, ratio, CPU/level, static versus dynamic; measure rather than universal winner.
5. **Why is `Vary: Accept-Encoding` important?**  
   Expected answer points: cache variant selection; prevent compressed bytes to unsupported client or wrong representation.
6. **How does compression affect ETags?**  
   Expected answer points: encoded representations differ; representation-specific strong tag or correct weak strategy.
7. **Can compression worsen performance?**  
   Expected answer points: CPU, memory, buffering, event-loop/worker saturation, p99; moderate level/precompress/offload.
8. **Why might you disable compression for SSE?**  
   Expected answer points: buffering delays chunks/first byte; flush complexity; low-latency stream.
9. **What is a compression side channel?**  
   Expected answer points: secret plus attacker-controlled text; observe compressed size; TLS does not hide length; separate/disable.
10. **What is a decompression bomb?**  
    Expected answer points: small encoded request expands huge; compressed/decompressed/ratio/time limits and streaming.
11. **Where should compression occur?**  
    Expected answer points: app, proxy/gateway, CDN, precompressed storage; content/cache/control trade-offs; avoid duplicate layers.
12. **What metrics prove compression helps?**  
    Expected answer points: original/transferred bytes, ratio, CPU/time, latency percentiles, throughput, cache, cost.

