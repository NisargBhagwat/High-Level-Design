# HTTP/1.1 vs HTTP/2 vs HTTP/3

## 1. What Changes Between HTTP Versions

HTTP versions preserve the main application semantics:

- Methods such as `GET`, `POST`, `PUT`, and `DELETE`
- Status codes such as `200`, `404`, and `503`
- Headers
- Request and response bodies
- Caching rules
- Resource URLs

What changes significantly is **how those messages are encoded, transported, multiplexed, secured, and recovered from network loss**.

```text
Same application meaning
Different wire and connection behavior
```

Understanding this distinction prevents a common mistake: HTTP/3 does not redesign a REST API. It changes how HTTP messages travel.

## 2. Why HTTP Had to Evolve

Early web pages had a small number of resources. Modern applications may load:

- HTML
- Many JavaScript bundles
- Stylesheets
- Fonts
- Images
- API responses
- Analytics and advertisements

Using one strictly sequential request stream causes waiting. Creating many connections adds handshakes, congestion-control state, server resources, and network overhead.

The evolution can be summarized as:

```text
HTTP/1.1: reuse connections, but practical request concurrency needs several connections
HTTP/2: multiplex many HTTP streams over one TCP connection
HTTP/3: multiplex HTTP streams over QUIC to reduce cross-stream blocking under packet loss
```

## 3. Protocol Stack Comparison

```mermaid
flowchart TB
    subgraph H1["HTTP/1.1 or HTTP/2"]
        A1["HTTP semantics"] --> T1["HTTP/1.1 text or HTTP/2 frames"]
        T1 --> TLS1["TLS for HTTPS"]
        TLS1 --> TCP["TCP"]
        TCP --> IP1["IP"]
    end

    subgraph H3["HTTP/3"]
        A3["HTTP semantics"] --> F3["HTTP/3 frames"]
        F3 --> Q["QUIC with integrated TLS"]
        Q --> UDP["UDP"]
        UDP --> IP3["IP"]
    end
```

HTTP/1.1 and HTTP/2 normally use TCP. HTTP/3 uses QUIC over UDP.

## 4. HTTP/1.1

HTTP/1.1 uses a text-oriented message format.

```http
GET /products/42 HTTP/1.1
Host: api.example.com
Accept: application/json
```

Important features include:

- Persistent connections by default
- Required host identification, enabling many domains on one server address
- Chunked transfer for responses whose final size is not known initially
- Standard caching and range semantics
- Broad compatibility and easy inspection

## 5. HTTP/1.1 Persistent Connections

Before connection reuse, every resource could require a new TCP connection. HTTP/1.1 keeps a connection open for multiple requests.

```text
Connect once
Request A -> Response A
Request B -> Response B
Request C -> Response C
```

Benefits:

- Fewer TCP handshakes
- Fewer TLS handshakes
- Reuse of congestion-control learning
- Lower CPU and latency

Connections still need idle timeouts, maximum lifetimes, bounded pools, and graceful close behavior.

## 6. HTTP/1.1 Concurrency Problem

With ordinary HTTP/1.1 use, a connection processes request-response exchanges in sequence. If response A is slow, later work on that connection waits.

```text
Connection 1: [slow A----------------][B][C]
```

HTTP/1.1 pipelining allowed multiple requests without waiting for each response, but responses still had to be returned in request order and deployment support was problematic. It was not broadly relied upon.

Browsers therefore commonly opened several parallel connections per origin:

```text
Connection 1: resource A
Connection 2: resource B
Connection 3: resource C
...
```

This improves concurrency but creates:

- More handshakes
- More sockets and server state
- Competing congestion windows
- Uneven connection use
- Motivation for domain sharding, which adds DNS and connection overhead

## 7. HTTP/1.1 Advantages

- Universal support
- Simple textual messages
- Easy debugging with basic tools
- Mature proxies and server implementations
- Good enough for many simple or low-concurrency APIs
- Independent TCP connections can isolate some loss effects

## 8. HTTP/1.1 Disadvantages

- Limited practical concurrency per connection
- Repeated text headers
- Several connections often needed for parallel work
- Slow responses can block later work on a connection
- More handshakes and connection state under high parallelism

These limitations motivated a binary, multiplexed HTTP representation.

## 9. HTTP/2

HTTP/2 keeps HTTP semantics but introduces a binary framing layer.

Key concepts:

- One connection can carry many concurrent streams.
- Each request-response exchange uses a stream identifier.
- Messages are divided into frames.
- Frames from different streams can be interleaved.
- Headers are compressed.
- Flow control operates at connection and stream levels.

```mermaid
flowchart LR
    A["HTTP request A"] --> S1["Stream 1 frames"]
    B["HTTP request B"] --> S3["Stream 3 frames"]
    C["HTTP request C"] --> S5["Stream 5 frames"]
    S1 --> T["One TCP connection"]
    S3 --> T
    S5 --> T
```

## 10. HTTP/2 Multiplexing

Frames from several streams share one connection:

```text
TCP connection: A1 B1 C1 A2 C2 B2 ...
```

If application response A is slow, response B can still make progress because the protocol does not require complete HTTP response ordering across streams.

Benefits:

- Fewer connections
- Concurrent requests and responses
- Better reuse of one warm connection
- Lower repeated setup cost
- Reduced need for domain sharding

Multiplexing does not eliminate server-side bottlenecks. Database pools, CPU, worker concurrency, and downstream capacity still need limits.

## 11. HTTP/2 Header Compression

HTTP requests repeat headers such as cookies, user agent, accepted formats, and host information. HTTP/2 uses HPACK compression with indexed header tables.

Benefits:

- Fewer bytes for repeated headers
- Particularly useful for many small API requests

Risks and constraints:

- Decoder state and memory must be bounded.
- Sensitive compression contexts require secure implementation.
- Large cookies and unnecessary headers still waste resources.

Compression improves encoding efficiency; it does not justify unbounded metadata.

## 12. HTTP/2 Flow Control

One fast producer must not overwhelm a receiver or starve every other stream. HTTP/2 provides flow-control windows at:

- Connection level
- Individual stream level

The receiver grants permission for more bytes. Implementations must tune buffers and read behavior so one slow consumer does not consume unbounded memory.

Transport flow control is not application backpressure. An application can receive frames while its database or workers remain overloaded.

## 13. HTTP/2 Stream Prioritization

HTTP/2 includes mechanisms for indicating relative stream importance. In theory, a browser can prioritize critical resources over less important ones.

In practice, prioritization behavior depends on clients, servers, and intermediaries. Designers should optimize resource loading and avoid relying on one perfect priority implementation for correctness.

Priority affects scheduling, not authorization or business importance.

## 14. HTTP/2 Server Push

The protocol can allow a server to send a resource before the client explicitly requests it.

Potential benefit:

- Avoid a request round trip for predictable dependencies.

Problems:

- The client may already have the resource cached.
- Incorrect predictions waste bandwidth.
- Cache and prioritization behavior are complex.
- Operational benefit is often smaller than expected.

Modern systems should not depend on server push as a primary optimization. Explicit resource hints, good caching, and efficient bundling are often easier to reason about.

## 15. HTTP/2's Remaining TCP Problem

HTTP/2 removes application-level response ordering across streams, but all streams still share one ordered TCP byte stream.

If a TCP segment is lost:

1. Later TCP bytes may arrive.
2. TCP waits for the missing bytes.
3. HTTP/2 cannot receive complete later frames until the gap is repaired.
4. Multiple HTTP/2 streams can pause temporarily.

This is cross-stream transport head-of-line blocking.

On stable low-loss networks, HTTP/2 performs very well. On lossy mobile or long-distance paths, one shared TCP loss event can affect unrelated requests.

## 16. HTTP/2 Advantages

- Multiplexed streams over one connection
- Binary framing
- Header compression
- Fewer TCP and TLS handshakes
- Efficient for many concurrent requests
- First-class long-lived streams
- Broad support in modern web and service infrastructure

## 17. HTTP/2 Disadvantages

- TCP loss can pause all streams on the connection.
- One connection can become a concentrated failure point.
- Binary traffic needs protocol-aware debugging tools.
- Flow-control and stream limits require careful implementation.
- Long-lived connections can create load-balancing imbalance.
- A misbehaving stream or endpoint can consume shared connection resources.

## 18. HTTP/3 and QUIC

HTTP/3 maps HTTP semantics onto QUIC rather than TCP.

QUIC runs over UDP but provides:

- Reliable delivery for streams
- Encryption using TLS 1.3 concepts
- Flow control
- Congestion control
- Connection establishment
- Independent streams
- Connection migration support

UDP provides the basic datagram carrier. QUIC supplies the reliable secure transport behavior required by HTTP.

## 19. Independent QUIC Streams

QUIC tracks loss and ordering within independent streams.

```text
Stream A loses data -> Stream A waits for recovery
Stream B has complete data -> Stream B can continue
Stream C has complete data -> Stream C can continue
```

This reduces cross-stream head-of-line blocking. A packet carrying data from several streams or severe congestion can still affect overall progress, but one lost stream fragment does not impose TCP's single-byte-stream ordering on every other stream.

## 20. HTTP/3 Connection Establishment

QUIC combines secure transport setup rather than performing a separate TCP handshake followed by TLS in the traditional stack.

Benefits:

- Fewer sequential setup steps
- Faster repeat connections with session resumption
- Lower cost on high-latency networks

Exact timing depends on version, session history, network, and implementation. Avoid promising a fixed number without stating assumptions.

## 21. Zero-RTT Resumption

For a previously contacted server, QUIC/TLS can allow selected application data to be sent very early using remembered session information.

Benefit:

- Lower reconnect latency

Risk:

- Early data may be replayed by an attacker under the protocol threat model.

Only safe, idempotent, explicitly allowed operations should use early data. Do not process a payment or other non-idempotent command through 0-RTT without robust replay protection.

## 22. Connection Migration

TCP connections are closely tied to source and destination address/port tuples. A mobile client switching from Wi-Fi to cellular often changes address and may lose the TCP connection.

QUIC uses connection identifiers so an established connection can potentially continue across a network-path change after validation.

This improves mobile resilience, but:

- The new path must be validated.
- Server and network infrastructure must support it.
- Application authentication and authorization remain unchanged.
- Migration does not protect against server failure.

## 23. HTTP/3 Advantages

- Reduces cross-stream blocking caused by TCP loss
- Combines secure transport setup
- Better behavior on lossy and changing networks
- Supports connection migration
- Evolves transport behavior in user space more rapidly than operating-system TCP stacks
- Preserves familiar HTTP application semantics

## 24. HTTP/3 Disadvantages and New Problems

- More CPU can be required depending on implementation and hardware support.
- UDP may be blocked, rate-limited, or handled poorly by some networks.
- Operational tools and monitoring need QUIC awareness.
- Servers and load balancers need compatible UDP and connection-ID handling.
- Connection migration complicates flow tracking.
- HTTP/3 does not fix slow application code or databases.
- Deployments need fallback to HTTP/2 or HTTP/1.1.

## 25. Protocol Negotiation

For HTTPS over TCP, the TLS handshake can use **Application-Layer Protocol Negotiation (ALPN)** to select HTTP/2 or HTTP/1.1.

A client may learn HTTP/3 availability through prior knowledge, DNS/service metadata, or an HTTP response advertising an alternative service. If QUIC cannot be used, it falls back to HTTP/2 or HTTP/1.1.

Fallback is essential because not every network path treats UDP consistently.

## 26. Connection Management at Scale

### HTTP/1.1

Clients commonly maintain pools with several connections per origin. Too many connections exhaust ports, file descriptors, memory, and downstream limits.

### HTTP/2

Fewer connections can carry many streams. The server must limit concurrent streams and avoid one connection creating unbounded work.

### HTTP/3

QUIC connections are identified beyond a simple transport tuple, and load balancers must route packets consistently as addresses change.

For all versions:

- Bound concurrency.
- Reuse healthy connections.
- Set idle and maximum-lifetime policies.
- Drain connections during deployment.
- Protect against connection and stream exhaustion.

## 27. Impact on Load Balancing

Long-lived HTTP/2 and HTTP/3 connections can carry many requests. A load balancer that distributes connections evenly may not distribute requests evenly.

Example:

- Client A opens one connection and sends 100,000 requests.
- Client B opens one connection and sends 10 requests.
- Each connection reaches a different backend.

Connection count is balanced; request work is not.

Proxy load balancers that terminate the client protocol can create separate backend connections and balance requests more granularly. This adds processing and trust at the proxy.

## 28. Performance Comparison

| Concern | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Framing | Text-oriented messages | Binary frames | Binary frames over QUIC |
| Typical transport | TCP | TCP | QUIC over UDP |
| Concurrent streams/connection | Limited practical model | Yes | Yes |
| Header compression | No protocol table compression | HPACK | QPACK |
| Cross-stream transport blocking | Separate connections limit scope | One TCP loss can affect all streams | Loss primarily blocks affected stream data |
| Secure setup | TLS over TCP | TLS over TCP | TLS integrated with QUIC |
| Connection migration | No native mechanism | No native mechanism | Supported by connection IDs |
| Debugging simplicity | Highest | Requires frame-aware tools | Requires QUIC-aware tools |

No version eliminates server processing time, database latency, payload cost, or poor API design.

## 29. When Each Version Makes Sense

### HTTP/1.1

- Compatibility fallback
- Simple low-concurrency integrations
- Legacy clients or intermediaries
- Environments where protocol simplicity dominates

### HTTP/2

- General modern HTTPS traffic
- Many concurrent API or asset requests
- gRPC and long-lived streaming
- Infrastructure that already supports TCP-based HTTP well

### HTTP/3

- Public user traffic across mobile, lossy, or high-latency networks
- Sites benefiting from faster setup and independent streams
- CDN and edge deployments that can provide reliable fallback

Most public systems support more than one version and negotiate the best mutually available option.

## 30. Real-World Example: Product Page

A product page loads HTML, JavaScript, styles, fonts, and many images.

### HTTP/1.1

The browser opens several connections to fetch resources concurrently. Each connection has separate setup and congestion state.

### HTTP/2

The browser multiplexes many resources over one or a few connections. Header compression and connection reuse reduce overhead.

### HTTP/3

The browser uses independent QUIC streams. Loss affecting one image stream does not necessarily block an API response stream waiting behind the same ordered TCP bytes.

The largest performance gains may still come from a CDN, compression, image optimization, caching, and reducing unnecessary resources.

## 31. Security Considerations

- Use HTTPS for all versions in production.
- Keep TLS and QUIC libraries updated.
- Limit headers, frame sizes, streams, and connection resources.
- Treat 0-RTT data as replayable unless protected.
- Validate protocol translation at proxies.
- Monitor downgrade and fallback behavior.
- Configure idle timeouts without breaking valid long-lived streams.
- Preserve client identity securely through trusted proxy metadata.

## 32. Observability

Measure by protocol version:

- Negotiated version share
- Connection and TLS/QUIC setup latency
- Request latency percentiles
- Reuse and streams per connection
- Packet loss and retransmission/recovery
- Connection resets and fallbacks
- Time to first byte
- Bytes and header overhead
- CPU and memory per connection
- HTTP/3 fallback rate

Without segmentation, a performance improvement for one network population can hide a regression for another.

## 33. Design Guidelines

- Preserve application semantics independently of protocol version.
- Support fallback for clients and networks that cannot use the newest protocol.
- Reuse connections but bound streams and concurrency.
- Use CDN and caching before assuming protocol alone solves latency.
- Avoid legacy domain sharding when multiplexing is available; it can create extra connections.
- Protect non-idempotent operations from 0-RTT replay.
- Ensure load balancers understand long-lived multiplexed traffic.
- Test realistic packet loss, latency, mobile transitions, and proxy paths.
- Monitor negotiated versions and fallback behavior.
- Upgrade through measured compatibility rollout, not assumption.

## 34. Common Misconceptions

### "HTTP/2 changes REST methods and status codes"

It changes framing and transport use while preserving HTTP semantics.

### "HTTP/2 removes all head-of-line blocking"

It removes HTTP/1.1 response sequencing across streams, but TCP loss can still block all streams temporarily.

### "HTTP/3 is unreliable because it uses UDP"

QUIC implements reliable encrypted streams, flow control, and congestion control above UDP.

### "HTTP/3 makes every application faster"

Benefits depend on network loss, latency, connection reuse, payloads, server work, and implementation.

### "One HTTP/2 connection always balances load well"

One connection can carry vastly more requests than another, creating backend imbalance if balancing occurs only per connection.

### "0-RTT is safe for every request"

Early data can be replayed and should be restricted to suitable idempotent operations with explicit policy.

## 35. Interview-Ready Summary

HTTP/1.1 uses reusable TCP connections but commonly needs several connections for concurrency. HTTP/2 introduces binary frames, header compression, flow control, and multiplexed streams over one TCP connection, removing application response sequencing but retaining cross-stream blocking when TCP loses bytes. HTTP/3 maps HTTP to QUIC over UDP, providing secure reliable independent streams, faster resumption, and connection migration. All versions preserve HTTP semantics. Protocol choice affects connection efficiency and loss behavior, but does not fix slow applications, databases, or oversized payloads.

## 36. Popular Interview Questions

### 1. Compare HTTP/1.1, HTTP/2, and HTTP/3.

Expected answer: Compare framing, transport, connection concurrency, header compression, head-of-line behavior, secure setup, migration, compatibility, and operational complexity.

### 2. Why does HTTP/1.1 commonly use multiple connections?

Expected answer: Practical request-response sequencing on one connection limits concurrency, so clients use parallel connections to avoid one slow response delaying all later work.

### 3. What is HTTP/2 multiplexing?

Expected answer: Interleaving frames from several independent HTTP streams over one TCP connection.

### 4. Does HTTP/2 eliminate head-of-line blocking?

Expected answer: It removes HTTP/1.1 response-order blocking across streams, but TCP's ordered byte stream can still pause all streams after packet loss.

### 5. Why does HTTP/3 use UDP?

Expected answer: QUIC can implement secure transport and independent reliable streams in user space over UDP, avoiding TCP's single-stream ordering across HTTP streams.

### 6. Is HTTP/3 reliable?

Expected answer: Yes. QUIC adds acknowledgements, retransmission, flow control, congestion control, encryption, and ordered delivery within streams.

### 7. What is HPACK?

Expected answer: HTTP/2's stateful header-compression mechanism, reducing repeated header bytes across requests.

### 8. What is QUIC connection migration?

Expected answer: Connection identifiers allow a connection to continue after address or path changes, such as switching from Wi-Fi to mobile data, after path validation.

### 9. What is 0-RTT, and what is its risk?

Expected answer: Sending early application data during resumed connection setup. It reduces latency but data can be replayed, so use only for explicitly safe operations.

### 10. How is HTTP version negotiated?

Expected answer: TLS ALPN selects HTTP/2 or HTTP/1.1 on TCP; HTTP/3 can be discovered through prior knowledge or advertised alternative-service information, with fallback when QUIC fails.

### 11. Why can one HTTP/2 connection create load imbalance?

Expected answer: Connections may carry very different numbers and costs of streams. Connection-level balancing is not request-level balancing.

### 12. Does HTTP/3 replace TLS?

Expected answer: No. QUIC integrates TLS 1.3 security into its handshake rather than running a separate TLS layer over TCP.

### 13. Which version should a public web service support?

Expected answer: Commonly HTTP/2 and/or HTTP/3 with HTTP/1.1 fallback, selected through negotiation and validated with client and network measurements.

### 14. What remains slow even after upgrading HTTP?

Expected answer: DNS, application work, database queries, dependency calls, large payloads, rendering, cache misses, and overloaded resources.

### 15. How would you measure whether HTTP/3 helps?

Expected answer: Compare version-segmented setup time, TTFB, p50/p95/p99 latency, page or journey completion, packet loss, fallback, CPU, errors, and mobile/network cohorts.
