# Reverse Proxy

## 1. What a Reverse Proxy Is

A **reverse proxy** is a server-side intermediary that receives requests on behalf of one or more backend servers.

Clients connect to the proxy and may not know which backend ultimately handles the request.

```mermaid
flowchart LR
    C["Clients"] --> RP["Reverse proxy"]
    RP --> S1["Backend server 1"]
    RP --> S2["Backend server 2"]
    RP --> S3["Backend server 3"]
```

It is called "reverse" because it represents and protects servers, while a forward proxy represents clients.

## 2. The Problem Before a Reverse Proxy

Without a reverse proxy, clients connect directly to backend servers.

Problems:

- Backend addresses are exposed.
- Clients must know topology changes.
- TLS certificates are managed on every server.
- Traffic cannot be distributed centrally.
- Maintenance and failover require DNS or client changes.
- Security and request limits vary across servers.
- Deployments cannot easily shift traffic gradually.
- Static and dynamic traffic cannot be optimized centrally.

A reverse proxy creates a stable server-side entry point and controls how requests reach backends.

## 3. Basic Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Reverse proxy
    participant B as Backend

    C->>P: HTTPS request
    P->>P: Terminate TLS and apply routing policy
    P->>B: Forward request
    B-->>P: Backend response
    P-->>C: Response
```

The proxy may terminate the client connection and create a separate connection to the backend. It can therefore apply different protocols, timeouts, pools, and security on each side.

## 4. Core Responsibilities

A reverse proxy can provide:

- Backend address hiding
- Layer 7 routing
- Load balancing
- TLS termination and re-encryption
- Connection pooling and reuse
- Health checks
- Compression
- Caching
- Request buffering
- Static file serving
- Security headers and request limits
- Logging, metrics, and tracing
- Gradual traffic shifting

Not every proxy should perform every function. Keep the data path as simple as requirements allow.

## 5. Layer 7 Routing

The proxy can route by HTTP information:

```text
Host api.example.com + /orders/*   -> order service
Host api.example.com + /users/*    -> user service
Host static.example.com            -> static origin
Header X-Canary: true              -> canary backend
```

Benefits:

- One public address for many services
- Stable URLs during internal changes
- Path-based service decomposition
- Canary and blue-green deployments

Risk:

- Overlapping or incorrect rules can expose the wrong backend.

Use deterministic routing precedence, validation tests, and staged configuration changes.

## 6. Load Balancing

The proxy may choose backends using:

- Round robin
- Weighted round robin
- Least connections
- Least outstanding requests
- Hash or consistent hash
- Randomized strategies

Selection should match workload:

- Round robin works for similar request cost.
- Least connections helps when connection duration varies.
- Request-aware methods help when streams have different activity.
- Hashing provides affinity or data locality but risks hotspots.

Load balancing distributes work; it does not create backend capacity.

## 7. Health Checks

### Passive health

Observe failures from real proxied traffic.

### Active health

Send periodic probes to a health endpoint.

A useful health model distinguishes:

- **Liveness:** process is running and can make progress.
- **Readiness:** instance should receive new traffic.
- **Dependency health:** some downstream capability is degraded.

Do not remove every backend merely because one shared dependency is failing, or the proxy may create a complete outage. Health checks should reflect the ability to serve the intended route.

## 8. TLS Termination

The reverse proxy commonly presents public certificates and decrypts client traffic.

```mermaid
flowchart LR
    C["Client"] -->|HTTPS| P["Reverse proxy"]
    P -->|HTTPS| B["Backend"]
```

Benefits:

- Central certificate rotation
- Consistent TLS policy
- HTTP-aware routing and security
- Reduced cryptographic setup on application servers

The proxy becomes trusted with plaintext. Re-encrypt backend traffic and verify backend identity according to the threat model.

## 9. Connection Pooling and Protocol Translation

The client-facing and backend-facing connections are separate.

The proxy can:

- Reuse a small controlled backend pool
- Accept HTTP/2 from clients and use HTTP/1.1 or HTTP/2 to backends
- Terminate many short client connections
- Keep warm connections to services
- Apply independent idle and maximum lifetimes

Benefits:

- Fewer backend handshakes
- Protection from connection storms
- Isolation of slow or incompatible clients

Problems:

- Pool limits can become a bottleneck.
- Protocol translation can alter streaming or error behavior.
- A large queue in the proxy hides backend saturation and adds latency.

## 10. Buffering

### Request buffering

The proxy reads some or all of the client request before sending it to the backend.

Benefits:

- Protects backend from very slow uploads
- Allows size validation
- Frees backend connections sooner from slow clients

Costs:

- Memory or disk use at the proxy
- Added time before backend processing starts
- Incompatible with true streaming needs

### Response buffering

The proxy reads backend output and sends it to the client according to its own pacing.

Benefits:

- Protects backend from slow clients
- Enables compression or caching

Costs:

- Delays streaming
- Consumes resources

Disable or tune buffering for SSE, streaming downloads, and real-time responses.

## 11. Caching

A reverse proxy can cache safe responses near the application.

```text
Client -> proxy cache hit -> response
Client -> proxy cache miss -> backend -> cache -> response
```

Benefits:

- Lower backend load and latency
- Burst protection

Risks:

- Stale data
- Incorrect cache key
- Personalized-data leakage
- Stampede after expiry

For global public content, a CDN typically provides broader edge caching. A reverse-proxy cache can still help inside a region or near expensive origins.

## 12. Compression

The proxy can compress suitable text responses based on client support.

Advantages:

- Reduced network bytes

Trade-offs:

- CPU usage
- Added latency for small responses
- Little benefit for already compressed media
- Security concerns when secrets and attacker-controlled input share a compression context

Compress deliberately and measure by content type and payload size.

## 13. Timeouts

Different timeouts protect different phases:

- Client connection timeout
- Client header/body read timeout
- Backend connection timeout
- Backend response timeout
- Idle keep-alive timeout
- Stream idle timeout
- Total request deadline

Timeouts prevent stuck resources and cascading waits. They must accommodate legitimate long-running or streaming endpoints without allowing unbounded use.

A proxy timeout does not prove the backend performed no side effect.

## 14. Retries

The proxy may retry another backend after connection failure or selected response errors.

Safe retry requirements:

- Operation is read-only, idempotent, or protected by an idempotency key.
- Request body can be replayed safely.
- Failure occurred at an eligible stage.
- Total deadline and retry budget remain.
- Retry uses backoff/jitter where repeated attempts are possible.

Retrying a non-idempotent request after an uncertain timeout can duplicate orders or payments.

## 15. Client Identity and Trusted Headers

Because the backend sees the proxy connection, it may not directly see the original client address or protocol.

The proxy can add standardized forwarding information such as:

- Original client address chain
- Original host
- Original scheme
- Trace context

Security rule:

- Remove untrusted incoming forwarding headers.
- Add authoritative values at the trusted proxy.
- Configure the backend with the exact trusted proxy boundary.

Blindly trusting `X-Forwarded-For` from the internet allows address spoofing and bypass of IP-based controls.

## 16. Protecting Backends

- Keep backends on private networks where practical.
- Allow ingress only from trusted proxy tiers.
- Authenticate proxy-to-backend traffic.
- Apply request size and header limits.
- Normalize ambiguous requests.
- Reject unsupported methods and malformed framing.
- Rate-limit abusive clients.
- Patch proxy software promptly.
- Use a web application firewall where justified.

The proxy reduces exposure but does not replace application validation and authorization.

## 17. WebSocket and SSE

### WebSocket

The proxy must support protocol upgrade, long-lived connections, idle behavior, and connection draining.

### SSE

The proxy must avoid buffering the event stream and keep compatible idle timeouts, often with heartbeats.

Long-lived connections change capacity metrics:

- Concurrent connections
- New connections per second
- Messages/bytes per second
- Per-connection memory
- Reconnect rate

Ordinary request-per-second load balancing may not reflect actual load.

## 18. gRPC and HTTP/2

The proxy must preserve:

- HTTP/2 framing
- Streaming behavior
- Deadlines and cancellation
- Trailers and status
- Message size limits

It may terminate gRPC and create a new backend gRPC connection, enabling request-level balancing. Transparent Layer 4 forwarding instead balances connections and cannot inspect gRPC methods.

## 19. Static File Serving

A reverse proxy can serve static files without invoking the application.

Benefits:

- Efficient file I/O
- Lower application load
- Central caching and compression

At global scale, object storage plus CDN is usually more scalable for large static libraries. The proxy may still serve small deployment assets or act as an origin.

## 20. Deployment Traffic Shifting

Weighted routing can implement:

- Canary: send a small percentage to a new version.
- Blue-green: switch between complete environments.
- Shadowing: copy selected traffic for observation without using the shadow response.

Risks:

- Stateful sessions or database schema incompatibility
- Duplicate effects if shadow traffic is not made safe
- Unequal user populations
- Rollback after new data has been written

Traffic shifting is only one part of safe deployment. Application and data compatibility are required.

## 21. Reverse Proxy High Availability

One proxy is a single point of failure.

Production designs use:

- Multiple proxy instances
- Redundant network entry points
- Health-aware routing
- Placement across failure domains
- Stateless or replicated configuration
- Capacity headroom
- Graceful connection draining
- Safe configuration rollout

The routing layer that sends clients to proxies must also be redundant.

## 22. Reverse Proxy vs Forward Proxy

| Concern | Reverse proxy | Forward proxy |
|---|---|---|
| Represents | Servers | Clients |
| Chosen/operated by | Service owner | Client organization/user |
| Hides | Backend topology | Client identities/topology from destination |
| Typical use | Ingress, TLS, routing, load balancing | Egress control, filtering, privacy, outbound audit |
| Destination sees | Proxy as requester | Forward proxy as requester |
| Client sees | One service endpoint | Proxy configured as route to destinations |

## 23. Reverse Proxy vs API Gateway

A reverse proxy is the general server-side intermediary pattern. An API gateway adds API lifecycle and policy capabilities such as:

- API keys and consumer plans
- Authentication and scopes
- Quotas
- Contract validation
- Developer onboarding
- API version and product governance

A product such as NGINX, Envoy, HAProxy, or a managed service may act as a reverse proxy, load balancer, ingress, or gateway depending on configuration. Discuss role rather than product name.

## 24. Reverse Proxy vs Layer 4 Load Balancer

### Layer 4

Routes transport flows using addresses and ports. It can preserve encryption through passthrough and has lower application awareness.

### Layer 7 reverse proxy

Understands HTTP requests and can route by host/path/header, terminate TLS, cache, transform, and retry per request.

Layer 7 provides more control but uses more processing and becomes trusted with application data.

## 25. Observability

Monitor:

- Requests and active connections
- Client, proxy, and backend latency separately
- Status codes generated by proxy vs backend
- Backend selection and health
- Retry count
- Queue and pool wait time
- Request/response bytes
- TLS handshake metrics
- Cache hit ratio
- Rejected request reasons
- Configuration version

Correlate requests with trace or request IDs while avoiding sensitive payload logging.

## 26. Real-World Example: Web Application Ingress

```mermaid
flowchart LR
    U["Users"] --> DNS["DNS"]
    DNS --> CDN["CDN"]
    CDN --> RP["Regional reverse proxies"]
    RP --> A1["Application 1"]
    RP --> A2["Application 2"]
    A1 --> D[("Database")]
    A2 --> D
```

- DNS selects the global edge.
- CDN serves cacheable static content and protects the origin.
- Reverse proxy routes dynamic requests and terminates/re-encrypts TLS.
- Multiple stateless application servers process requests.
- Database owns durable state.

Each layer solves a different routing and scaling concern.

## 27. Advantages

- Hides and protects backend topology
- Stable public endpoint
- Central TLS and routing
- Load balancing and health checking
- Connection reuse and slow-client isolation
- Caching and compression
- Safer gradual deployments
- Central ingress observability and limits

## 28. Disadvantages and New Problems

- Adds a network hop and processing latency
- Can become a bottleneck or single point of failure
- Sees plaintext when terminating TLS
- Incorrect rules have broad impact
- Retries can duplicate operations
- Buffering can break streaming
- Trusted-header mistakes enable spoofing
- Long-lived connections complicate balancing and deployment

## 29. Design Guidelines

- Run multiple proxy instances across failure domains.
- Keep routing and transformation simple.
- Re-encrypt backend traffic according to the trust model.
- Strip untrusted forwarding and identity headers.
- Set phase-specific timeouts and a total deadline.
- Retry only safe operations.
- Bound pools, queues, headers, bodies, streams, and connections.
- Configure buffering per route.
- Drain connections during deployment.
- Restrict direct backend access.
- Monitor proxy and backend latency separately.
- Test malformed requests and configuration rollback.

## 30. Common Misconceptions

### "A reverse proxy is only a load balancer"

Load balancing is one capability. Reverse proxies can also terminate TLS, route by HTTP data, pool connections, cache, compress, and enforce limits.

### "The backend can trust all forwarded headers"

Only headers overwritten by a known trusted proxy should be trusted.

### "Buffering always improves performance"

It can protect backends but adds latency and breaks real-time streaming if applied incorrectly.

### "Retrying at the proxy is invisible and safe"

The backend may already have completed the operation. Retried writes need idempotency.

### "TLS termination means internal traffic is secure"

Traffic after termination needs its own network and encryption decision.

### "One powerful proxy provides high availability"

It remains a failure point. Use redundant instances and entry routing.

## 31. Interview-Ready Summary

A reverse proxy represents backend servers behind a stable client-facing endpoint. It can perform Layer 7 routing, load balancing, TLS termination, connection pooling, health checks, caching, compression, buffering, request limits, and deployment traffic shifting. This hides topology and protects applications but adds a trusted network hop, retry and timeout semantics, configuration risk, and potential bottleneck. Production designs use redundant proxies, explicit trust headers, safe retries, route-specific streaming behavior, backend protection, and detailed observability.

## 32. Popular Interview Questions

### 1. What is a reverse proxy?

Expected answer: A server-side intermediary that accepts client traffic on behalf of backend servers and forwards it according to routing and policy.

### 2. Why use a reverse proxy?

Expected answer: Hide backends, provide a stable endpoint, distribute load, terminate TLS, pool connections, enforce limits, cache, and support safe traffic shifting.

### 3. Reverse proxy vs forward proxy?

Expected answer: A reverse proxy represents servers to clients; a forward proxy represents clients to destination servers.

### 4. Reverse proxy vs load balancer?

Expected answer: Load balancing is a function. A Layer 7 reverse proxy may load balance plus route, terminate TLS, cache, transform, and enforce policy.

### 5. Reverse proxy vs API gateway?

Expected answer: An API gateway is a specialized reverse proxy role with identity, quotas, contract validation, and API lifecycle governance.

### 6. How does TLS termination work at a reverse proxy?

Expected answer: The proxy presents the public certificate and decrypts traffic, then forwards through plaintext on a trusted segment or a separate verified TLS connection.

### 7. How should original client IP be forwarded securely?

Expected answer: Strip untrusted incoming forwarding headers, add authoritative proxy metadata, and configure backends to trust only known proxy hops.

### 8. When is proxy retry unsafe?

Expected answer: After uncertain processing of a non-idempotent operation or when request bodies cannot be safely replayed. Use idempotency and bounded policies.

### 9. How does buffering help and hurt?

Expected answer: It isolates slow clients and protects backends, but consumes resources, adds latency, and can break streaming.

### 10. How do you make reverse proxies highly available?

Expected answer: Multiple instances across failure domains, redundant entry routing, health checks, capacity headroom, replicated configuration, safe rollout, and draining.

### 11. How do WebSockets affect reverse proxies?

Expected answer: Require upgrade support, long idle policies, connection-level capacity, heartbeats, backend affinity for the live connection, and graceful drain/reconnect.

### 12. How does HTTP/2 affect load balancing?

Expected answer: One long-lived multiplexed connection can carry many unequal requests, so connection balancing may not equal request balancing.

### 13. What health checks should a proxy use?

Expected answer: Active and passive checks that reflect route readiness, avoid removing all nodes because of one shared dependency, and distinguish liveness from readiness.

### 14. What should be monitored at a reverse proxy?

Expected answer: Connections, requests, phase latency, backend health, retries, pool waits, errors by source, bytes, TLS, cache behavior, and configuration version.

### 15. Name common reverse proxy implementations.

Expected answer: NGINX, HAProxy, Envoy, Apache HTTP Server, cloud Layer 7 load balancers, and ingress/gateway products, with capabilities depending on configuration.
