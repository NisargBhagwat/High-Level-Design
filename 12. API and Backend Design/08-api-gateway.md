# API Gateway in Backend Design

## 1. What an API Gateway Is

An API gateway is the controlled entry point between external API clients and backend services. It applies shared boundary policies and routes requests to the correct backend.

~~~mermaid
flowchart LR
    W["Web"] --> G["API gateway"]
    M["Mobile"] --> G
    P["Partners"] --> G
    G --> U["User service"]
    G --> O["Order service"]
    G --> C["Catalog service"]
~~~

It hides internal topology while presenting a stable public interface.

## 2. The Problem Before a Gateway

If clients call every service directly:

- Clients know internal service addresses.
- Every service reimplements TLS, authentication, CORS, and coarse limits.
- Internal topology becomes a public contract.
- Service splits/merges require client changes.
- Exposure and certificate/firewall surfaces multiply.
- Observability and policy are inconsistent.
- Mobile pages make many network round trips.

A gateway centralizes concerns that belong at the external boundary.

## 3. Gateway Request Flow

~~~mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant I as Identity system
    participant S as Backend service
    C->>G: HTTPS request
    G->>G: Route, size, media, rate policy
    G->>I: Validate/introspect when required
    I-->>G: Identity and claims
    G->>S: Request plus trusted context
    S->>S: Domain authorization and validation
    S-->>G: Response
    G-->>C: Public response
~~~

Not every request should synchronously call the identity provider. Signature validation, keys, caching, and introspection depend on token design.

## 4. Core Responsibilities

Good gateway responsibilities:

- Public DNS/TLS termination
- Routing and version selection
- Authentication/token validation
- Coarse route-level authorization
- Rate limits and request-size limits
- CORS and supported media policy
- Request/response header hygiene
- Trace/request context
- Metrics/access logs
- Canary/traffic routing
- Optional cache/compression where semantics permit

Keep domain business rules in owning services.

## 5. What Should Not Live There

Avoid turning the gateway into a central monolith containing:

- Order pricing
- Inventory reservation
- Payment decisions
- Resource ownership logic
- Long workflows
- Database access for every domain
- Complex cross-service transaction logic

Why:

- Every domain deployment depends on gateway release.
- Gateway failure affects all APIs.
- Business ownership becomes unclear.
- Testing and scaling become coupled.
- One shared codebase recreates the monolith at the perimeter.

Small declarative transformations are different from core domain behavior.

## 6. API Gateway vs Load Balancer

### Load balancer

Distributes connections/requests among healthy instances, often with basic routing and TLS.

### API gateway

Understands API-level identity, keys, quotas, versions, transformations, developer contracts, and policies.

Products overlap. The architectural distinction is responsibility, not product name.

A design may use:

~~~text
CDN/WAF -> API gateway -> internal load balancer -> service instances
~~~

or combine some layers in one managed product.

## 7. API Gateway vs Reverse Proxy

A reverse proxy represents servers to clients and may route, cache, terminate TLS, and transform traffic.

An API gateway is a specialized reverse proxy/control plane for APIs with consumer identity, quota, version, contract, and lifecycle features.

Nginx/Envoy can implement gateway behavior; a managed API gateway can act as reverse proxy. Again, responsibilities matter more than label.

## 8. API Gateway vs Service Mesh

Gateway handles north-south traffic:

~~~text
external client -> system
~~~

Service mesh handles east-west traffic:

~~~text
service -> service
~~~

Mesh concerns may include workload identity, mTLS, retries, telemetry, and traffic policy inside the system.

Do not force all internal calls back through the public gateway; that adds latency, coupling, and a loop through the perimeter.

## 9. API Gateway vs BFF

Gateway:

- Shared cross-cutting boundary
- Many clients and domains
- Routing, authentication, coarse policy

BFF:

- Owned for one client experience
- Client-specific aggregation and representation
- Mobile/web/device release cadence

Common flow:

~~~text
mobile -> gateway -> mobile BFF -> domain services
web    -> gateway -> web BFF    -> domain services
~~~

They are complementary, not synonyms.

## 10. Routing and Versioning

Routes can use:

- Host
- Path and method
- Version header
- Tenant/region
- Deployment weight

Examples:

~~~text
GET /v1/orders/* -> order-v1 adapter
GET /v2/orders/* -> order-v2 adapter
~~~

Use route-as-code, review, tests, staged deployment, and rollback. A wrong rule can send authentication or writes to the wrong backend.

Canary routing should not violate a pinned public contract. Route two implementations of the same contract, not random v1/v2 shapes.

## 11. Authentication at the Gateway

The gateway may validate:

- Token signature
- Issuer and audience
- Expiration/not-before
- API key
- Client certificate
- Signed request

It can forward trusted context:

~~~text
principal ID
tenant ID
scopes
authentication method
trace ID
~~~

Security rules:

- Remove external copies of internal identity headers.
- Overwrite or sign trusted context.
- Restrict backend ingress to trusted gateway/network/workload identities.
- Backends must not trust arbitrary Internet headers.

## 12. Authorization Split

Gateway:

- Is caller authenticated?
- Can this client call this route/scope?

Backend:

- Does this user own order 847?
- Can this manager approve this amount?
- Is this tenant allowed to see this row?

The gateway usually lacks current domain data. Centralizing resource authorization there causes stale policy and domain coupling.

Defense in depth can repeat a coarse check, but the owning service remains authoritative.

## 13. Request Validation and Protection

Gateway can reject:

- Unsupported route/method
- Unsupported content type/encoding
- Oversized body/header
- Malformed coarse schema
- Missing credentials
- Excess rate

Backend still validates:

- Domain semantics
- Resource authorization
- Current state
- Atomic invariants

Avoid schema drift by deriving edge validation from the governed API contract when practical.

## 14. Rate Limits and Quotas

Useful gateway keys:

- API key/client
- Tenant
- IP
- Route/method
- Product plan

Service-level limits remain necessary for:

- Expensive domain operations
- Concurrency
- Database/provider protection
- Internal/bypassing traffic

Return stable 429 errors and retry guidance. Understand whether the gateway's distributed enforcement is exact, best effort, or permits burst overshoot.

## 15. Transformation

Possible transformations:

- Public path to internal route
- Header normalization
- Legacy request field mapping
- Response envelope
- Protocol adaptation

Use transformation when:

- It is small and boundary-focused.
- It enables migration or compatibility.
- It is observable and tested.

Avoid large bidirectional mapping logic that hides divergent models. Debugging becomes difficult when logs at client, gateway, and service all show different payloads.

## 16. Aggregation at the Gateway

One client request can fan out:

~~~text
gateway -> user + orders + recommendations
~~~

Benefits:

- Fewer client round trips
- Hides internal service count

Risks:

- Tail latency amplification
- Gateway business coupling
- Partial-failure semantics
- More load and complex caching

Simple universal aggregation may fit. Client-specific aggregation usually belongs in a BFF.

## 17. Caching

Gateway caching is suitable only when:

- Method/response is cacheable.
- Cache key includes all representation/auth variation.
- Freshness and invalidation are defined.
- Private data cannot cross users/tenants.

Risks:

- Authorization leaks
- Stale writes/reads
- API-version or encoding mix-up
- Cache stampede

Prefer CDN for public edge-cacheable content and application/domain cache where business invalidation is required.

## 18. Timeout and Retry Policy

Gateway should set a bounded upstream timeout within the client deadline.

Gateway retries can be dangerous:

- POST may duplicate effects.
- Backend may still run after gateway timeout.
- Layered retries multiply attempts.
- Retrying every instance during overload causes a storm.

Retry only known transient failures, with small budget, backoff/jitter, and idempotency. Choose one layer as retry owner when possible.

## 19. Failure and Availability

The gateway is on every external request path.

Design:

- Multiple instances/zones
- Stateless or replicated bounded state
- Health and readiness checks
- Connection draining
- Regional routing/failover
- Configuration rollback
- Capacity and quota headroom
- Protection from certificate/identity dependency failure

Keep its critical path small. Plugin/filter chains can add hidden latency and failure.

## 20. Configuration Control Plane

Separate:

- **Data plane:** processes live requests.
- **Control plane:** publishes routes, policies, keys, certificates, and deployments.

If the control plane is unavailable, the data plane should commonly continue with last known valid configuration.

Configuration needs:

- Schema validation
- Review/approval
- Automated route/security tests
- Versioning
- Staged rollout
- Audit log
- Fast rollback

Treat configuration as production code.

## 21. Observability

At the boundary track:

- Request rate, latency, status, and bytes by route/version
- Authentication and rate-limit outcomes
- Gateway processing vs upstream latency
- Upstream target/version/Region
- Timeout/retry count
- Cache hit/miss
- Transformation errors
- Configuration version
- Trace context propagation

Avoid secrets/tokens and unbounded raw paths in labels/logs.

If client latency is high but upstream latency is normal, inspect gateway queueing, policy plugins, TLS/network, and response transfer.

## 22. Deployment and Migration

Use gateway routing for:

- Monolith strangling
- Blue-green/canary of same contract
- Regional migration
- Version coexistence
- Emergency backend isolation

Example:

~~~text
/orders -> monolith initially
/orders -> new order service for 5% compatible traffic
/orders -> new service after verification
~~~

Preserve contract, idempotency, sessions, and data ownership during migration.

## 23. Multi-Region Gateway

Options:

- Route users to nearest healthy Region.
- Pin tenant to home Region.
- Active-passive failover.
- Active-active with regional backends.

Consider:

- Token/key distribution
- Rate-limit scope
- Version/config consistency
- Data locality and write routing
- DNS/global routing failover
- Gateway logs/trace correlation

A globally available gateway cannot make a Region-local database globally writable.

## 24. Real-World Example

An e-commerce mobile app initially calls 12 microservices directly.

Problems:

- 12 public certificates/domains
- Inconsistent auth and CORS
- Slow mobile screen
- Service split breaks old app versions

Evolution:

1. Gateway becomes the stable external endpoint.
2. It validates tokens, limits body/rate, and routes versioned APIs.
3. Domain services enforce resource authorization.
4. Mobile BFF aggregates screen-specific data.
5. Gateway propagates trace context and measures upstream latency.
6. Gateway remains stateless/multi-zone with tested config rollback.

New problems:

- Gateway/BFF availability and latency
- Policy ownership
- Double retries/timeouts
- Route configuration risk
- Client-specific aggregation lifecycle

## 25. AWS Example

Amazon API Gateway can expose HTTP, REST, and WebSocket APIs; validate/authenticate, throttle, transform, and route to Lambda, load balancers, or services. CloudFront/WAF can sit before it, and internal load balancers/service discovery can sit behind it.

Choose features from requirements rather than placing every available policy in the gateway.

## 26. Gateway Checklist

- Public contract and internal topology are separated.
- Gateway responsibilities are boundary-focused.
- Domain authorization/business logic stays with services.
- Trusted identity headers are stripped/overwritten and protected.
- Request size/media/rate are bounded early.
- Version and canary routing preserve contract.
- Retry/timeout budgets do not multiply across layers.
- Cache/transformation/aggregation have explicit semantics.
- Data plane is multi-zone and survives control-plane outage.
- Configuration is reviewed, tested, audited, and reversible.
- Gateway and upstream latency are separately observable.
- Multi-Region limits and data routing are explicit.

## 27. Popular Interview Questions

1. **Why use an API gateway?**  
   Expected answer points: stable perimeter, hide topology, shared TLS/auth/rate/routing/observability/version policies.
2. **API gateway versus load balancer?**  
   Expected answer points: instance distribution/health versus API identity, quota, version, transformation, lifecycle; overlap.
3. **API gateway versus reverse proxy?**  
   Expected answer points: gateway is API-specialized reverse-proxy role; product labels overlap.
4. **API gateway versus service mesh?**  
   Expected answer points: north-south external boundary versus east-west service traffic/workload identity.
5. **What authorization belongs in the gateway?**  
   Expected answer points: authentication and coarse route/scope; service enforces resource/domain authorization.
6. **Why not put business logic in the gateway?**  
   Expected answer points: central monolith, coupling, blast radius, ownership/deployment/scaling complexity.
7. **Should a gateway retry POST requests?**  
   Expected answer points: only with idempotency and strict transient/budget policy; unknown outcome and layered retry storm risk.
8. **How do you make a gateway highly available?**  
   Expected answer points: multi-instance/AZ, stateless/replicated state, capacity, health/drain, config rollback, regional strategy.
9. **What is data plane vs control plane?**  
   Expected answer points: live request processing versus config management; last-known-good behavior on control failure.
10. **When is gateway aggregation appropriate?**  
    Expected answer points: simple universal composition; tail/partial/business coupling; client-specific aggregation to BFF.
11. **How can gateway caching leak data?**  
    Expected answer points: missing auth/tenant/version/encoding cache variation; private response reuse; explicit policy.
12. **How do you debug gateway-added latency?**  
    Expected answer points: separate gateway processing/queue/TLS from upstream, plugins, retries, payload, traces and config version.

