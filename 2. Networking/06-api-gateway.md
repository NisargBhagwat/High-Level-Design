# API Gateway

## 1. What an API Gateway Is

An **API gateway** is a managed entry point between API clients and backend services. It receives requests, applies cross-cutting policies, routes them to the correct backend, and returns or composes responses.

```mermaid
flowchart LR
    W["Web client"] --> G["API gateway"]
    M["Mobile client"] --> G
    P["Partner client"] --> G
    G --> U["User service"]
    G --> O["Order service"]
    G --> C["Catalog service"]
```

The gateway presents a controlled external interface even when the internal architecture contains many services.

## 2. The Problem Before an API Gateway

Suppose clients call every microservice directly:

```text
Mobile app -> user-service.example.com
Mobile app -> order-service.example.com
Mobile app -> catalog-service.example.com
Mobile app -> payment-service.example.com
```

Problems include:

- Clients must know internal service locations.
- Every service separately implements authentication and rate limiting.
- Internal topology becomes part of the public contract.
- Browser cross-origin and certificate management expand.
- Changes to service boundaries require client updates.
- Observability and policy enforcement become inconsistent.
- Internal services are exposed to untrusted networks.
- One screen may require many round trips.

An API gateway creates one controlled boundary and hides internal routing.

## 3. Basic Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API gateway
    participant A as Auth/identity system
    participant S as Backend service

    C->>G: HTTPS API request
    G->>G: Validate route, size, and policy
    G->>A: Validate or introspect identity if required
    A-->>G: Identity/claims
    G->>G: Apply rate limit and authorization policy
    G->>S: Forward trusted request context
    S-->>G: Backend response
    G-->>C: Public API response
```

The exact steps vary. A gateway should perform only responsibilities that genuinely belong at the boundary.

## 4. Core Responsibilities

### Routing

Map public routes to backends:

```text
GET  /api/users/42       -> user service
POST /api/orders         -> order service
GET  /api/products       -> catalog service
```

Routes may consider hostname, path, method, headers, version, tenant, or deployment weight.

### TLS termination

Present public certificates and decrypt incoming HTTPS. Backend traffic may be re-encrypted.

### Authentication

Validate access tokens, API keys, signatures, or client certificates and establish caller identity.

### Coarse authorization

Enforce route-level policy such as whether a partner credential can call the administrative API.

### Rate limiting and quotas

Protect capacity and enforce fair usage by identity, tenant, API key, IP, route, or cost unit.

### Request validation

Reject unsupported methods, oversized payloads, malformed structures, or invalid content types before consuming backend resources.

### Transformation

Rewrite paths, headers, formats, or versions when needed for compatibility.

### Observability

Record request rate, latency, errors, routing, identity category, and trace context at the system boundary.

## 5. Routing in Detail

Example public API:

```text
api.example.com/v1/orders/*
```

The gateway may route to:

```text
orders-v1.internal:8443
```

Routing enables:

- Stable public URLs while internal names change
- Blue-green or canary releases
- API-version coexistence
- Tenant or region placement
- Migration from monolith to services

New risk:

- Incorrect rules can send traffic to the wrong backend or version.

Use reviewed configuration, route tests, staged rollout, and fast rollback.

## 6. Authentication at the Gateway

The gateway can verify:

- Token signature, issuer, audience, and expiry
- API key validity
- Client certificate chain
- Signed request metadata
- Session cookie through an identity service

It then forwards trusted identity context to the backend through protected headers or a signed internal credential.

Never allow external clients to supply headers that the backend treats as trusted identity. The gateway must remove or overwrite them, and backends should only accept traffic from trusted paths.

## 7. Authorization: Gateway and Service Roles

Gateway authorization is suitable for coarse checks:

- Is the caller authenticated?
- Can this API key call this route?
- Does this token have a broad scope?

The backend should enforce resource and business authorization:

- Does user 42 own order 847?
- Can this manager approve this payment amount?
- Is this tenant allowed to access this record?

The gateway often lacks current domain state. Centralizing every authorization decision there creates coupling and stale policy.

## 8. Rate Limiting and Quotas

Rate limiting can be applied by:

- Client IP
- User
- Tenant
- API key
- Route
- Geographic region
- Request cost

Common algorithms include token bucket, leaky bucket, fixed window, sliding window log, and sliding window counter.

The gateway should return a clear response such as `429 Too Many Requests` and may provide retry timing.

New problems:

- Distributed counters require consistency decisions.
- IP limits punish users behind shared networks.
- Attackers can distribute traffic across identities.
- One request may be far more expensive than another.
- Fail-open versus fail-closed behavior must be chosen if the limiter fails.

Use layered controls at CDN, gateway, service, and business-resource levels where justified.

## 9. Request and Response Transformation

Transformations can:

- Rename or remove headers
- Convert public paths to internal routes
- Map legacy fields to a newer backend contract
- Hide internal error details
- Add correlation and trace identifiers
- Convert protocol or serialization formats

Advantages:

- Decouples clients from internal migrations
- Supports gradual legacy replacement

Disadvantages:

- Adds CPU and latency
- Creates a second copy of contract logic
- Can hide incompatibility until runtime
- Makes debugging more difficult

Keep transformations small and temporary. Complex domain mapping belongs in an application service or Backend for Frontend.

## 10. API Aggregation

A client screen may need user, order, and recommendation data. The gateway can aggregate several backend calls:

```mermaid
flowchart LR
    C["Client"] --> G["Gateway/aggregator"]
    G --> U["User service"]
    G --> O["Order service"]
    G --> R["Recommendation service"]
```

Benefits:

- Fewer client round trips
- Backend calls can run in parallel
- Client receives a tailored response

New problems:

- Fanout increases backend load.
- One slow dependency raises tail latency.
- Partial failure behavior becomes part of the contract.
- Gateway logic can become a business monolith.

Use a dedicated BFF or composition service when aggregation requires domain logic, caching, or independent ownership.

## 11. Backend for Frontend (BFF)

A BFF is an API layer tailored to one client experience, such as mobile, web, or partner integration.

```mermaid
flowchart LR
    M["Mobile app"] --> MB["Mobile BFF"]
    W["Web app"] --> WB["Web BFF"]
    MB --> S["Domain services"]
    WB --> S
```

Use a BFF when clients need substantially different aggregation, payloads, or release cycles.

Trade-offs:

- Better client-specific APIs
- More services and duplicated cross-cutting behavior
- Need clear ownership boundaries
- Risk of moving domain logic into presentation layers

An API gateway can route to BFFs while retaining shared edge policy.

## 12. API Gateway vs Load Balancer

| Concern | API gateway | Load balancer |
|---|---|---|
| Primary purpose | API policy and controlled exposure | Distribute traffic across healthy targets |
| Awareness | Routes, methods, identity, quotas, contracts | Layer 4 flows or Layer 7 requests |
| Authentication | Common gateway capability | Sometimes supported, not defining purpose |
| Rate limiting/quotas | Common | Limited or separate |
| Transformation | Common but should be bounded | Usually limited |
| Developer/API lifecycle | Often included | Usually not central |

One product can provide both capabilities. Distinguish architectural role from vendor label.

## 13. API Gateway vs Reverse Proxy

A reverse proxy represents backend servers and forwards client traffic. An API gateway is a specialized reverse proxy role with API concerns such as authentication, quotas, API keys, version governance, request validation, and developer-facing policy.

Every API gateway acts like a reverse proxy in the request path, but not every reverse proxy is an API gateway.

## 14. API Gateway vs Service Mesh

### API gateway

Primarily handles **north-south** traffic entering or leaving the application boundary.

### Service mesh

Primarily handles **east-west** communication among internal services through proxies or shared networking components.

```mermaid
flowchart LR
    C["External client"] --> G["API gateway"]
    G --> S1["Service A + mesh proxy"]
    S1 <--> S2["Service B + mesh proxy"]
```

Both can provide TLS, retries, and observability, but their trust boundaries, users, and policy ownership differ.

## 15. Gateway Deployment Models

### Central gateway

One logical gateway platform serves many APIs.

Advantages:

- Consistent policy
- Central operations and certificate management

Problems:

- Organizational bottleneck
- Large blast radius
- Configuration coupling

### Federated gateways

Teams or domains own gateway instances under common standards.

Advantages:

- Independent delivery and failure isolation

Problems:

- Policy drift
- Duplicated operations
- Harder global governance

### Regional gateways

Each region has a local gateway, often behind global DNS or a CDN. This reduces latency and regional dependency but requires configuration and identity consistency.

## 16. High Availability

The gateway is on every request path and must not be one machine.

Design for:

- Multiple instances across failure domains
- Redundant routing and health checks
- Stateless request processing where practical
- Distributed or partitioned rate-limit state
- Safe configuration rollout
- Connection draining
- Capacity headroom
- Regional failover according to requirements

Gateway dependencies such as identity validation, policy stores, and telemetry systems also need failure behavior.

## 17. Fail-Open vs Fail-Closed

If a policy dependency fails, the gateway must choose behavior.

### Fail closed

Reject the request.

Use when bypass creates unacceptable security or financial risk.

### Fail open

Allow the request, possibly with degraded controls.

Use only when availability impact outweighs policy risk and the decision is explicit.

Different policies can choose differently:

- Authentication validation failure: usually fail closed.
- Optional analytics export failure: fail open and buffer/drop telemetry.
- Noncritical experimental header service: bypass safely.

## 18. Timeouts and Retries

The gateway should define:

- Client request timeout
- Backend connection timeout
- Backend response timeout
- Maximum request body time
- Idle timeout for streams

Retries can improve transient read failures but can also:

- Duplicate writes
- Multiply load during an outage
- Consume the caller's entire latency budget
- Retry against another unhealthy instance

Retry only selected errors and idempotent operations, with bounded attempts, backoff, jitter, and a total deadline. Coordinate retry policies across layers.

## 19. Circuit Breaking and Load Shedding

When a backend is failing or saturated, the gateway can:

- Stop sending some requests temporarily
- Reject excess traffic early
- Enforce concurrency limits
- Route to fallback capacity
- Return a controlled degraded response

This protects the backend from retry storms and queue collapse.

The gateway must not hide prolonged failures indefinitely. Circuit state, rejection rate, and dependency health should be observable.

## 20. Caching at the Gateway

Suitable API responses can be cached by route, identity category, query, or selected headers.

Benefits:

- Lower backend latency and load
- Better burst handling

Risks:

- Personalized-data leakage
- Stale business data
- Incorrect authorization variation
- Cache invalidation complexity

Public shared content often belongs at a CDN. Gateway caching is useful for controlled API responses but requires an explicit cache key and consistency policy.

## 21. Request Size and Protocol Controls

The gateway can protect backends with limits on:

- Header size
- Body size
- URL length
- Decompression ratio
- Upload duration
- JSON or query complexity
- Concurrent streams
- WebSocket connections and messages

Large file uploads are often better sent directly to object storage using a short-lived authorized upload URL. The application retains metadata and authorization without proxying all bytes.

## 22. WebSocket, SSE, and gRPC

A gateway must explicitly support the protocols it fronts:

- WebSocket upgrade and long-lived connection routing
- SSE streaming without unwanted buffering
- HTTP/2 and gRPC framing, deadlines, and trailers
- HTTP/3/QUIC if offered at the edge

Timeouts designed for short REST calls can break streams. Long-lived connections also change scaling from requests per second to active connections, messages, and bytes.

## 23. Observability

The gateway is a valuable boundary for:

- Request count by route and caller class
- p50/p95/p99 latency
- Gateway processing vs backend latency
- Status codes and rejection reasons
- Authentication and authorization failures
- Rate-limit decisions
- Request/response bytes
- Active streams or connections
- Backend selected
- Retry count
- Trace and correlation propagation

Avoid logging secrets, access tokens, sensitive headers, or full private payloads.

## 24. Security Responsibilities

- Terminate or pass TLS according to the trust model.
- Authenticate credentials.
- Remove spoofed trusted headers.
- Enforce coarse route policy.
- Validate sizes and basic structure.
- Apply rate and abuse controls.
- Restrict backend reachability.
- Keep gateway configuration and plugins patched.
- Use least privilege when calling backends.
- Preserve end-to-end audit identity.

The gateway is not the only security layer. Backends must validate business inputs and enforce resource authorization.

## 25. Gateway as a Bottleneck

Because all traffic crosses the gateway, it can become:

- Capacity bottleneck
- Latency bottleneck
- Single point of failure
- Configuration blast radius
- Team delivery bottleneck
- Security concentration point

Mitigate with horizontal scale, regional placement, simple request-path logic, configuration testing, independent failure domains, capacity headroom, and federated ownership where organization size requires it.

## 26. Real-World Example: E-commerce APIs

```mermaid
flowchart LR
    C["Client"] --> CDN["CDN/WAF"]
    CDN --> G["API gateway"]
    G --> B["Storefront BFF"]
    G --> O["Order service"]
    G --> A["Account service"]
    B --> P["Product service"]
    B --> R["Recommendation service"]
```

Possible responsibilities:

- CDN serves static content and absorbs broad attacks.
- Gateway validates access tokens, rate-limits, and routes.
- BFF composes product-page data for the client.
- Order service enforces ownership, inventory, and payment rules.

Amazon API Gateway is one implementation example. An ingress proxy with gateway policies or another managed gateway can implement the same HLD role.

## 27. Advantages

- Stable public API boundary
- Hides internal topology
- Central TLS and coarse policy
- Consistent authentication and rate limiting
- Simplifies client configuration
- Enables routing, version migration, and canaries
- Central entry-point observability
- Reduces direct exposure of internal services

## 28. Disadvantages and New Problems

- Additional network hop and latency
- Potential bottleneck and large blast radius
- Complex configuration and policy ownership
- Risk of becoming a business-logic monolith
- Duplicate security assumptions between gateway and services
- Central team can slow independent delivery
- Transformation and aggregation complicate debugging
- Gateway outage can affect every API

## 29. When to Use an API Gateway

Strong fit:

- Many backend services behind one external API
- Multiple client types or partners
- Consistent authentication, quotas, and observability
- Need to hide internal service topology
- API lifecycle and routing governance

Potentially unnecessary:

- One small service with a simple load balancer
- Internal-only communication already governed by another platform
- A gateway introduced only because microservices are fashionable

Start with the simplest boundary that satisfies actual policy and routing needs.

## 30. Design Guidelines

- Keep the gateway focused on boundary concerns.
- Keep domain authorization and business rules in services.
- Remove or overwrite externally supplied trusted headers.
- Set explicit timeouts and a total request deadline.
- Retry only safe operations with bounded budgets.
- Design rate limits by identity and request cost.
- Use multiple instances and failure domains.
- Test configuration before global rollout.
- Support streaming protocols intentionally.
- Avoid proxying large object bytes when direct authorized storage access works.
- Segment gateway and backend latency in monitoring.
- Provide a route ownership and deprecation model.

## 31. Common Misconceptions

### "An API gateway is the same as a load balancer"

They can overlap, but the gateway's defining role includes API policies, identity, quotas, contracts, and controlled exposure.

### "Authentication at the gateway means services need no authorization"

Services must still enforce resource and business permissions.

### "All business logic should be centralized in the gateway"

This creates a tightly coupled gateway monolith. Keep domain logic with domain owners.

### "A gateway removes all client-backend coupling"

Clients still depend on the public API contract. The gateway hides topology, not semantic change.

### "Retries at every gateway layer improve reliability"

Nested retries multiply traffic and can duplicate effects. Use one bounded policy under an end-to-end deadline.

### "One gateway instance is enough because it is managed"

The logical service still needs multi-instance/multi-domain availability and dependency planning, even if a provider operates it.

## 32. Interview-Ready Summary

An API gateway is a controlled external entry point that routes API calls and applies cross-cutting policies such as TLS, authentication, coarse authorization, rate limits, validation, observability, and bounded transformation. It hides internal service topology and supports API evolution, but adds latency, capacity concentration, and configuration blast radius. Domain authorization and business logic remain in backend services. A production gateway must be horizontally available, deadline-aware, safe with retries, protocol-compatible, and carefully governed.

## 33. Popular Interview Questions

### 1. What is an API gateway?

Expected answer: A controlled API entry point that authenticates, applies policy, routes requests to backend services, and exposes a stable external contract.

### 2. Why use an API gateway in microservices?

Expected answer: Hide internal topology, centralize edge policies, simplify clients, control exposure, support routing and versions, and provide entry-point observability.

### 3. API gateway vs load balancer?

Expected answer: A load balancer primarily distributes traffic across targets. A gateway adds API-specific identity, quotas, validation, transformation, and lifecycle policies.

### 4. API gateway vs reverse proxy?

Expected answer: A gateway is a specialized reverse-proxy role for APIs. A general reverse proxy may route and terminate TLS without API governance features.

### 5. API gateway vs service mesh?

Expected answer: A gateway mainly manages north-south external traffic; a service mesh mainly manages east-west service communication.

### 6. Should authorization happen only at the gateway?

Expected answer: No. The gateway handles coarse route policy; services enforce current resource and business authorization.

### 7. How do you prevent spoofed identity headers?

Expected answer: Strip external trusted headers, establish identity at the gateway, send authenticated internal context, and restrict service ingress to trusted paths.

### 8. How do you make the gateway highly available?

Expected answer: Multiple stateless instances across failure domains, redundant routing, capacity headroom, safe config rollout, dependency resilience, and regional design according to SLO.

### 9. What is the danger of API aggregation?

Expected answer: Fanout multiplies load and tail latency, partial failures become complex, and business logic can accumulate at the gateway.

### 10. How should gateway retries work?

Expected answer: Retry only selected transient failures and idempotent operations, with bounded attempts, backoff, jitter, and one end-to-end deadline.

### 11. What is a BFF?

Expected answer: A Backend for Frontend tailored to one client type, handling presentation-specific composition while keeping core domain logic in domain services.

### 12. How do you design gateway rate limiting?

Expected answer: Choose identity and cost dimensions, algorithm and window, distributed state behavior, fail-open/closed policy, clear `429` response, and layered abuse controls.

### 13. Can an API gateway cache responses?

Expected answer: Yes for explicitly safe variants, but keying, authorization, staleness, and private-data leakage require care; public shared caching often belongs at a CDN.

### 14. How does a gateway handle WebSocket or gRPC?

Expected answer: It must support their protocol framing, upgrades or HTTP/2, long-lived timeouts, active-connection capacity, streaming, draining, and observability.

### 15. What happens if the gateway becomes too complex?

Expected answer: It becomes a latency, reliability, and organizational bottleneck. Move composition to BFFs, keep policies declarative, and federate ownership under standards where justified.
