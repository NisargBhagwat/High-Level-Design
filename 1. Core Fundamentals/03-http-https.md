# HTTP and HTTPS

## 1. Why HTTP Exists

Once DNS helps a client locate a server, the two sides still need a common language for requests and responses.

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol used to exchange representations of resources. It powers websites, REST APIs, many service-to-service calls, file downloads, webhooks, and more.

**HTTPS** is HTTP carried over a secure TLS connection. It protects communication from eavesdropping and modification and allows the client to verify the server's identity.

## 2. The Problem It Solves

Without a standard application protocol, every client and server would need a custom message format and rules for:

- Identifying an operation
- Sending metadata
- Transmitting content
- Reporting success or failure
- Caching responses
- Authenticating a caller
- Negotiating data formats

HTTP standardizes these semantics. HTTPS adds security for communication over untrusted networks.

## 3. HTTP Request-Response Model

The client sends a request, and the server returns a response.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: HTTP request
    S-->>C: HTTP response
```

An HTTP/1.1 request may look like:

```http
GET /products/42 HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer <token>
```

The response may look like:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=60

{"id":42,"name":"Keyboard","price":2500}
```

## 4. Structure of an HTTP Request

### Method

The method expresses the requested action.

| Method | Typical purpose | Safe | Idempotent |
|---|---|---:|---:|
| `GET` | Read a resource | Yes | Yes |
| `HEAD` | Read headers without response body | Yes | Yes |
| `POST` | Create or trigger processing | No | Usually no |
| `PUT` | Replace a resource at a known URI | No | Yes |
| `PATCH` | Partially update a resource | No | Not guaranteed |
| `DELETE` | Remove a resource | No | Yes by intended final state |
| `OPTIONS` | Discover communication options | Yes | Yes |

**Safe** means the method is intended not to change server state. **Idempotent** means repeating the same operation has the same intended effect as performing it once.

Idempotent does not mean the response must be identical. For example, the first `DELETE` may return `204`, while a repeated request returns `404`; the resource remains deleted.

### Target

The path and query identify the resource and optional query parameters:

```text
/orders/123/items?limit=20&cursor=abc
```

### Headers

Headers carry metadata such as content type, accepted formats, cache rules, authentication, correlation IDs, compression, and cookies.

### Body

The body carries optional content such as JSON, form data, binary files, or protocol-specific messages.

## 5. Structure of an HTTP Response

### Status code

Status codes communicate the result category:

| Range | Meaning | Examples |
|---|---|---|
| `1xx` | Informational | `100 Continue` |
| `2xx` | Success | `200 OK`, `201 Created`, `204 No Content` |
| `3xx` | Redirection or cache validation | `301`, `302`, `304` |
| `4xx` | Client-side request problem | `400`, `401`, `403`, `404`, `409`, `429` |
| `5xx` | Server-side failure | `500`, `502`, `503`, `504` |

Important distinctions:

- `400 Bad Request`: malformed or invalid request.
- `401 Unauthorized`: authentication is missing or invalid.
- `403 Forbidden`: identity is known but not permitted.
- `404 Not Found`: resource is unavailable or intentionally hidden.
- `409 Conflict`: request conflicts with current resource state.
- `429 Too Many Requests`: rate limit exceeded.
- `502 Bad Gateway`: intermediary received an invalid upstream response.
- `503 Service Unavailable`: server is temporarily unable to handle work.
- `504 Gateway Timeout`: intermediary timed out waiting for upstream.

### Headers and body

Response headers describe the result. The body contains the representation or an error document.

## 6. HTTP Is Stateless

HTTP does not inherently remember previous requests. Each request is interpreted independently.

Applications add continuity using:

- Cookies
- Session identifiers
- Access tokens
- Database state
- Distributed cache

Stateless protocol semantics make intermediaries and horizontal scaling easier, but applications still need explicit state management.

## 7. Persistent Connections

Creating a network connection for every request is expensive.

HTTP/1.1 commonly reuses a TCP connection with keep-alive. This reduces connection setup cost. However, browsers often need several parallel connections because one HTTP/1.1 connection handles requests with practical ordering constraints.

Connection pools are also important for service-to-service clients. Unbounded connection creation can exhaust client ports, server file descriptors, memory, or downstream connection limits.

## 8. HTTP Versions

### HTTP/1.1

- Text-based message format
- Persistent connections
- One outstanding request-response sequence per connection in common use
- Multiple connections often used for concurrency
- Susceptible to application-level head-of-line limitations

### HTTP/2

- Binary framing
- Multiplexes many streams over one TCP connection
- Compresses headers
- Supports stream prioritization
- Maintains the same general HTTP semantics

Because all streams share one TCP connection, a lost TCP packet can temporarily delay multiple streams at the transport layer.

### HTTP/3

- Runs over QUIC, which uses UDP as its transport foundation
- Integrates modern TLS security
- Provides independent streams, reducing cross-stream transport head-of-line blocking
- Supports faster connection establishment and connection migration

HTTP/3 improves behavior on lossy or changing networks, but requires QUIC support across clients, servers, and network infrastructure.

## 9. How HTTPS Works

HTTPS combines HTTP with TLS.

At a high level:

1. The client connects to the server endpoint.
2. The server presents a certificate containing its public identity information.
3. The client verifies the certificate chain, hostname, validity period, and trusted issuer.
4. The parties securely establish shared session keys.
5. HTTP messages are encrypted and integrity-protected using symmetric cryptography.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as HTTPS server
    C->>S: Establish connection
    C->>S: TLS handshake parameters
    S-->>C: Certificate and TLS response
    C->>C: Verify certificate
    C->>S: Complete key establishment
    C->>S: Encrypted HTTP request
    S-->>C: Encrypted HTTP response
```

Public-key cryptography helps authenticate and establish secrets. Efficient symmetric encryption protects the bulk application data.

## 10. What HTTPS Protects

### Confidentiality

Observers should not be able to read the HTTP headers and body carried inside TLS. Network-level information such as endpoint IP addresses is still generally visible.

### Integrity

An attacker should not be able to silently modify protected traffic.

### Authentication

The client verifies that it is communicating with the holder of a certificate valid for the requested hostname.

HTTPS does not prove that application data is truthful, prevent an authorized user from misusing data, or fix application vulnerabilities such as SQL injection.

## 11. TLS Termination in System Design

TLS may terminate at:

- The application server
- A reverse proxy
- An API gateway
- A load balancer
- A CDN edge

```mermaid
flowchart LR
    C["Client"] -->|HTTPS| LB["Load balancer"]
    LB -->|HTTPS or trusted-network HTTP| S["Application server"]
```

Terminating at an edge component reduces certificate and cryptographic management on application instances. Re-encrypting traffic from the edge to the backend provides stronger protection across internal networks.

For sensitive or zero-trust environments, use encryption for internal service communication as well.

## 12. Important HTTP Headers

| Header | Purpose |
|---|---|
| `Content-Type` | Format of the body being sent |
| `Accept` | Formats the client can receive |
| `Authorization` | Caller credentials or token |
| `Cache-Control` | Caching rules |
| `ETag` | Version identifier used for cache validation or concurrency |
| `If-None-Match` | Request content only if ETag differs |
| `If-Match` | Perform update only for a matching version |
| `Content-Encoding` | Compression such as gzip or Brotli |
| `Location` | New resource or redirect target |
| `Retry-After` | Suggested delay before retrying |
| `Set-Cookie` | Create or update a browser cookie |
| `X-Request-ID` or `traceparent` | Request correlation and tracing |

## 13. Caching and Conditional Requests

HTTP caching can avoid transferring or recomputing unchanged content.

### Freshness caching

```http
Cache-Control: public, max-age=300
```

A cache may reuse the response for 300 seconds without asking the origin.

### Validation caching

The server returns:

```http
ETag: "product-42-v7"
```

The client later sends:

```http
If-None-Match: "product-42-v7"
```

If unchanged, the server returns `304 Not Modified` without the full body.

Caching improves latency and capacity but creates staleness and invalidation concerns. Sensitive user-specific responses must use appropriate private or no-store policies.

## 14. Compression

Response compression reduces network bytes and may improve latency, especially for text formats.

Trade-offs:

- Compression consumes CPU.
- Small payloads may not benefit.
- Already compressed media usually gains little.
- Compression settings must consider security for responses mixing secrets and attacker-controlled content.

Compression is a bandwidth-latency trade-off, not a universal improvement.

## 15. Cookies and Authentication

Servers use `Set-Cookie` to ask browsers to store a value. Browsers return matching cookies automatically.

Security-relevant cookie attributes include:

- `HttpOnly`: prevents JavaScript from reading the cookie.
- `Secure`: sends the cookie only over HTTPS.
- `SameSite`: limits cross-site sending and helps reduce CSRF risk.
- `Path` and `Domain`: control where the cookie is sent.
- `Max-Age` or `Expires`: control persistence.

Cookies are a transport mechanism. They may carry an opaque session ID or a token. Authentication and session design are separate concerns.

## 16. CORS Is Not Server Authentication

Cross-Origin Resource Sharing (CORS) tells browsers whether JavaScript from one origin may read responses from another origin.

CORS does not stop direct API calls from scripts, mobile apps, backend services, or command-line tools. The server must still authenticate and authorize every protected operation.

## 17. Timeouts, Retries, and Idempotency

A client may time out without knowing whether the server completed the operation.

Example:

1. Client sends `POST /payments`.
2. Server charges the card.
3. Response is lost.
4. Client retries.
5. Without protection, the card may be charged twice.

Use an idempotency key for retryable non-idempotent operations:

```http
Idempotency-Key: order-847-payment-attempt-1
```

The server stores the key and result atomically enough for the business guarantee, then returns the same logical outcome for duplicates.

Every remote call should have a timeout. Retries should use bounded attempts, exponential backoff, jitter, and knowledge of whether the operation is safe to repeat.

## 18. HTTP Advantages

- Universal support across browsers, servers, and tools
- Clear request-response semantics
- Rich metadata through headers and status codes
- Supports caching, proxies, gateways, and CDNs
- Human-readable HTTP/1.1 messages aid debugging
- Works for APIs, documents, media, streaming, and webhooks
- Version evolution preserves core semantics

## 19. Disadvantages and New Problems

- Request-response is inefficient for some real-time bidirectional use cases.
- Repeated headers can add overhead, especially in HTTP/1.1.
- Clients can retry after uncertain completion and create duplicates.
- Intermediary caches can serve stale or private data if misconfigured.
- TLS adds handshake and computation overhead.
- Long dependency chains multiply latency and failure probability.
- Incorrect status and method semantics make APIs hard to operate.

HTTP/2, HTTP/3, WebSocket, caching, connection reuse, idempotency, and careful API design address different parts of these problems.

## 20. Design Guidelines

- Use HTTPS for all production traffic, including internal traffic where risk requires it.
- Set explicit connection, request, and idle timeouts.
- Reuse connections and use bounded connection pools.
- Use methods and status codes consistently.
- Make retried write operations idempotent where possible.
- Do not retry every error; validate the failure type and retry budget.
- Configure cache headers intentionally.
- Compress suitable payloads, then measure the result.
- Propagate correlation and trace context.
- Limit request body and header sizes.
- Avoid exposing sensitive data in URLs because URLs are commonly logged.

## 21. Common Misconceptions

### "HTTPS means the application is secure"

HTTPS protects data in transit. Authorization flaws, injection, insecure storage, and compromised endpoints remain possible.

### "HTTP is stateful because websites remember users"

HTTP itself is stateless. Applications use cookies, tokens, and server-side stores to maintain user state.

### "POST is always create and PUT is always update"

Those are common conventions. More precisely, POST asks the target resource to process content, while PUT creates or replaces the state at the target URI.

### "A timeout means the server did nothing"

The result is unknown. The operation may have completed even though the response was not received.

### "HTTP/2 creates one request at a time"

HTTP/2 multiplexes many streams concurrently over one connection.

## 22. Interview-Ready Summary

HTTP is a stateless application-layer request-response protocol. Requests contain a method, target, headers, and optional body; responses contain a status, headers, and optional body. HTTPS carries HTTP over TLS to provide confidentiality, integrity, and server authentication. At scale, connection reuse, caching, compression, timeouts, bounded retries, idempotency, correct status semantics, and observability are essential. HTTP/2 multiplexes streams over TCP, while HTTP/3 uses QUIC to improve behavior under loss and network changes.

## 23. Popular Interview Questions

### 1. What is the difference between HTTP and HTTPS?

Expected answer: HTTPS is HTTP protected by TLS, providing encryption in transit, integrity, and server authentication through certificates.

### 2. Is HTTP stateful or stateless?

Expected answer: HTTP is stateless. Applications add state using cookies, tokens, databases, caches, or other mechanisms.

### 3. What is the difference between safe and idempotent methods?

Expected answer: Safe methods are intended not to modify server state. Idempotent methods can be repeated with the same intended effect. `GET` is both; `PUT` and `DELETE` are idempotent but not safe.

### 4. What is the difference between PUT and PATCH?

Expected answer: PUT generally creates or replaces the full resource state at a known URI. PATCH applies a partial modification and is not inherently idempotent.

### 5. Explain important 4xx and 5xx status codes.

Expected answer: 4xx indicates a request-side issue such as invalid input, missing authentication, forbidden access, conflict, or rate limiting. 5xx indicates the server or an upstream dependency failed to complete a valid request.

### 6. How does the TLS handshake work at a high level?

Expected answer: The client and server negotiate cryptographic parameters, the server proves its identity with a certificate, and both derive shared session keys used for efficient encrypted communication.

### 7. What does HTTPS not protect against?

Expected answer: It does not fix application vulnerabilities, protect data after endpoint compromise, guarantee data correctness, or replace authentication and authorization.

### 8. Compare HTTP/1.1, HTTP/2, and HTTP/3.

Expected answer: HTTP/1.1 commonly needs multiple connections; HTTP/2 uses binary framing and multiplexed streams over TCP; HTTP/3 carries HTTP over QUIC with independent streams and improved connection setup and migration.

### 9. Why are keep-alive and connection pooling important?

Expected answer: They avoid repeated connection and TLS setup, reduce latency and CPU, and prevent excessive connection churn. Pools still need limits and timeouts.

### 10. How do HTTP caching and ETags work?

Expected answer: Cache-Control defines reuse rules. An ETag identifies a representation version; clients can validate it with `If-None-Match` and receive `304` if unchanged.

### 11. Why can retrying a POST be dangerous?

Expected answer: The original operation may have completed even if the response was lost. A retry can duplicate side effects unless the API uses an idempotency mechanism.

### 12. What is the difference between `401` and `403`?

Expected answer: `401` means valid authentication is absent; `403` means the server understands the identity but denies the action.

### 13. What is TLS termination?

Expected answer: A load balancer, proxy, gateway, or application endpoint decrypts incoming TLS traffic. Traffic to backends may be re-encrypted depending on the security model.

### 14. What is CORS, and is it a security boundary for an API?

Expected answer: CORS is a browser policy controlling whether cross-origin JavaScript can read a response. It is not authentication and does not block non-browser callers.

### 15. What happens when an HTTP request times out?

Expected answer: The client knows it did not receive a timely response, but cannot assume the server did not execute the operation. Use idempotency, status lookup, and controlled retries.
