# API Gateway in a Microservices Architecture

## 1. What an API Gateway Is

An API gateway is a managed entry point between external clients and backend services. It applies common perimeter policy and routes each request to the appropriate service or client-specific backend.

~~~mermaid
flowchart LR
    C["Web / mobile / partner"] --> E["Edge: CDN and WAF"]
    E --> G["API gateway"]
    G --> U["User service"]
    G --> O["Order service"]
    G --> B["Mobile BFF"]
    B --> P["Product service"]
    B --> R["Recommendation service"]
~~~

The gateway hides internal instance topology. It should not become the owner of every business workflow.

## 2. The Problem Before a Gateway

If clients call each microservice directly, they must know:

- Internal hostnames and topology
- Which service owns every route
- Different authentication mechanisms
- Service-specific rate limits and error formats
- How to combine many small responses
- When services move or are renamed

This leaks internal architecture, increases client round trips, enlarges the public attack surface, and makes service extraction harder.

A gateway creates a stable public boundary while internal services evolve.

## 3. Core Responsibilities

Appropriate gateway responsibilities include:

- Host/path/header-based routing
- TLS termination and public certificate management
- Authentication credential validation
- Coarse endpoint, client, tenant, and scope policy
- Rate limits, quotas, request-size limits, and abuse controls
- Protocol adaptation where justified
- Request/correlation ID and edge telemetry
- Public API version routing
- Carefully bounded response aggregation
- Gradual routing during migration or release

These are cross-cutting boundary concerns.

## 4. What Should Not Live in the Gateway

Avoid placing these in a shared gateway:

- Pricing or discount rules
- Inventory reservation logic
- Order state machines
- Resource-level authorization requiring domain state
- Long-running workflow orchestration
- Direct database access
- Large domain-specific transformation code
- Durable business data ownership

The gateway may validate that a token contains `orders:write`; the Order service must still decide whether this user may cancel this particular order.

Too much domain logic creates a **gateway monolith**: services cannot change independently because every feature also changes one shared component.

## 5. Gateway vs Related Components

| Component | Primary job | Typical scope |
|---|---|---|
| Load balancer | Distribute traffic among healthy instances | One/few backends, L4/L7 |
| Reverse proxy | Forward requests on behalf of servers | General routing/proxy behavior |
| API gateway | Public API policy, routing, identity, quotas, lifecycle | External/API boundary |
| BFF | Tailor composition for one client experience | Web, mobile, partner |
| Service mesh | Internal workload traffic, identity, telemetry, routing | East-west service traffic |
| WAF | Filter known malicious HTTP patterns | Edge security |

Products can combine roles, but the design responsibilities remain different.

## 6. Gateway and BFF Pattern

A universal gateway should stay relatively domain-light. When web, mobile, and partner clients need materially different payloads or workflows, place a Backend for Frontend behind the gateway.

~~~text
client -> shared gateway -> client-specific BFF -> domain services
~~~

**BFF advantages**

- Fewer client round trips
- Client-specific response shape
- Independent evolution for one experience

**BFF costs**

- More deployable components
- Possible duplicated composition
- BFF can become another business-logic owner

Use a BFF when client needs differ substantially, not automatically for every client.

## 7. Routing and Topology Hiding

Public route:

~~~text
GET /v1/orders/123
~~~

Internal route:

~~~text
order-service.internal/orders/123
~~~

The gateway owns the external-to-internal mapping. This allows a route to move from a monolith to a service without forcing all clients to change.

Routing configuration requires:

- Explicit ownership
- Review and automated validation
- Version history and rollback
- Conflict detection
- Safe propagation
- Metrics by route and backend

Dynamic routing should not make client-visible semantics change accidentally.

## 8. Authentication and Authorization

Typical request:

1. Gateway validates token signature, issuer, audience, expiry, and coarse scope.
2. Gateway forwards verified identity in a protected form.
3. Backend verifies trusted caller context or token as required.
4. Domain service performs resource-level authorization.

Security requirements:

- Clients cannot forge internal identity headers.
- Gateway-to-service traffic uses a trusted network and preferably workload identity/mTLS.
- Sensitive credentials are not written to logs.
- Revocation and key rotation behavior are defined.
- Internal endpoints cannot bypass required policy accidentally.

Central validation improves consistency, but backend services remain responsible for their data and actions.

## 9. Rate Limiting, Quotas, and Load Protection

The gateway can enforce:

- Per-IP abuse limits
- Per-user or API-key rate
- Per-tenant quota
- Endpoint-specific cost limits
- Request body and header limits
- Concurrent request limits

Gateway rate limiting protects the perimeter. Services may still need local concurrency limits and load shedding because:

- Internal callers may bypass the public gateway.
- One request may fan out into expensive work.
- A downstream dependency can saturate below the gateway limit.
- Distributed limits can be approximate during partitions.

Return a clear status such as `429`, retry guidance where safe, and metrics showing which policy rejected the request.

## 10. Aggregation

The gateway or BFF may combine:

~~~text
Product + Price + Availability -> Product screen response
~~~

Aggregation reduces client round trips but creates:

- Fan-out latency determined by slow dependencies
- More complex partial-failure behavior
- Larger gateway/BFF capacity requirement
- Coupling to several service contracts
- Risk of N+1 calls

Use parallel calls, deadlines, bounded fan-out, cache/read models, and explicit partial response semantics. For complex reusable business views, a dedicated query service or materialized view is often better.

## 11. Timeout and Retry Policy

The gateway must have a total request deadline. Each backend call receives only part of that budget.

~~~text
client deadline: 2,000 ms
edge/gateway budget: 200 ms
backend and network budget: 1,500 ms
response margin: 300 ms
~~~

Retries:

- Only retry transient failures.
- Retry only safe/idempotent operations or mutations protected by an idempotency key.
- Use a small attempt count with backoff/jitter.
- Do not let gateway, service, SDK, and proxy all retry independently.
- Use a different healthy endpoint when appropriate.
- Stop when the remaining deadline is insufficient.

A timeout means the outcome may be unknown; it does not prove the backend performed no work.

## 12. Availability and Blast Radius

The gateway is on the critical path, so design it as a horizontally scalable data plane:

- Multiple instances across failure zones
- No request-local state stored only in one instance
- Health checks and load balancing
- Capacity headroom and autoscaling
- Bounded configuration dependencies
- Graceful deployment and rollback
- Per-route isolation where practical

Separate the control plane that distributes configuration from the data plane that serves traffic. Existing routes should continue briefly if configuration management is unavailable.

One global gateway fleet can create a broad blast radius. Large systems may use separate gateways by region, business domain, trust boundary, or client type while sharing standards.

## 13. Statelessness and Sessions

Gateway instances should normally be stateless. Do not bind authentication sessions or rate-limit correctness to one gateway process.

Shared state may live in:

- Signed tokens
- Distributed session storage
- Distributed/partitioned limiter state
- Durable API-key and policy stores

Sticky sessions can temporarily support a legacy backend, but they reduce balancing flexibility and complicate failover. Treat them as an explicit constraint.

## 14. Caching and Compression

A gateway or edge can cache public or tenant-safe responses when:

- Cache keys include every representation/auth dimension.
- Freshness and invalidation are defined.
- Private data cannot leak between users or tenants.
- The response is safe to reuse.

Compression reduces transfer bytes but consumes CPU and may be ineffective for already-compressed media. Apply size/content-type thresholds and protect against compression-related side channels for sensitive reflected data.

Domain caches usually belong closer to the owning service because it understands consistency and invalidation.

## 15. API Versioning and Contract Evolution

The gateway can route `/v1` and `/v2` to different adapters or services, but it cannot make incompatible behavior safe by itself.

Good evolution:

- Prefer additive compatible changes.
- Keep old and new service versions compatible during rollout.
- Translate only at a clear boundary.
- Measure active consumers.
- Publish deprecation and retirement policy.
- Test route and schema compatibility.

Permanent gateway translation for every historical model creates hidden complexity. Retire old versions deliberately.

## 16. Observability

Measure by route, client, tenant class, region, and backend:

- Request rate
- Success and error status
- p50/p95/p99 latency
- Gateway processing versus backend latency
- Authentication and policy rejection
- Rate-limit rejection
- Request/response bytes
- Timeout, retry, and circuit-breaker behavior
- Backend saturation and unavailable targets

Propagate trace context and correlation identifiers, but do not log secrets, tokens, or sensitive request bodies.

Gateway `5xx` and backend `5xx` should be distinguishable. Otherwise teams cannot tell whether routing/policy or domain processing failed.

## 17. Resilience and Degradation

Examples:

- Recommendation backend fails: omit recommendations.
- Order backend fails: fail the order request clearly.
- Authentication key cache is temporarily stale: use bounded cached keys according to security policy.
- One route overloads: isolate limits so unrelated routes continue.

Use:

- Timeouts and deadlines
- Circuit breakers where they reduce futile calls
- Concurrency pools/bulkheads
- Per-route limits
- Cached configuration
- Graceful optional response fields

Do not return a successful status for a failed required business operation merely to improve availability metrics.

## 18. Strangler Migration

A gateway is useful when extracting services from a monolith.

~~~mermaid
flowchart LR
    C["Clients"] --> G["Gateway"]
    G -->|"/users/*"| U["User service"]
    G -->|"/orders/*"| M["Existing monolith"]
    G -->|"/catalog/*"| P["Catalog service"]
~~~

Migration:

1. Put a stable gateway in front of the existing monolith.
2. Preserve external behavior and establish route telemetry.
3. Extract one well-bounded capability.
4. Route that capability to the new service.
5. Run compatibility/shadow checks as appropriate.
6. Roll back routing if required.
7. Repeat, removing old monolith code and data ownership after verification.

Routing alone is not extraction. The new service also needs independent data ownership, contracts, operations, and deployment.

## 19. Multi-Region Design

Prefer regional gateway data planes close to users and services.

Define:

- Global traffic policy
- Regional health and capacity
- Authentication key/config distribution
- Tenant or data residency rules
- Whether requests can fail over across regions
- Idempotency behavior after regional retry
- Backend state availability and consistency

A global DNS or edge failover that sends traffic to a region without the required data only moves the error.

## 20. Testing

- Route ownership and conflict tests
- Authentication/authorization bypass tests
- Rate, quota, concurrency, and size-limit tests
- Backend timeout, slow response, reset, and malformed response tests
- Retry/idempotency tests
- Partial aggregation failure tests
- Old/new API and service version coexistence
- Configuration rollback and control-plane outage
- Zone/region failover and overload tests
- Trace/log redaction tests
- Performance tests with realistic TLS, payload, and fan-out

Test the gateway as shared production infrastructure, not only as application middleware.

## 21. Common Mistakes

- Putting business rules and database access in a shared gateway
- Treating gateway authentication as complete domain authorization
- Retrying every failed mutation
- No end-to-end deadline
- Unbounded aggregation and N+1 calls
- One global gateway with no failure isolation
- Trusting client-provided identity headers
- Logging credentials or personal payloads
- Using gateway limits as the only downstream protection
- Assuming the gateway creates deployment independence
- Changing routes without ownership, tests, or rollback

## 22. AWS Example

A public AWS path might be:

~~~text
Route 53 -> CloudFront/WAF -> API Gateway or ALB -> ECS/EKS/Lambda services
~~~

- Amazon API Gateway can provide managed API routing, authorization integration, throttling, and request handling.
- ALB can provide Layer 7 routing and load balancing.
- CloudFront and AWS WAF can handle edge delivery and filtering.
- Internal services can use private load balancers or orchestrator discovery rather than the public gateway.

These products overlap. Choose based on protocol, traffic, transformation, latency, operational control, and cost; do not add every layer by default.

## 23. Design Checklist

- Gateway has a clear public/trust boundary.
- Domain logic and resource authorization remain with services.
- Gateway, BFF, load balancer, and service mesh roles are distinguished.
- Routes have owners, tests, telemetry, history, and rollback.
- Authentication context cannot be forged by clients.
- Rate, quota, size, concurrency, and load-shedding policies are explicit.
- Total deadline and single retry ownership are defined.
- Aggregation has bounded fan-out and partial-failure semantics.
- Data plane is multi-instance, multi-zone, stateless, and capacity planned.
- Control-plane outage does not immediately stop established routing.
- Logs/traces redact sensitive data and distinguish gateway/backend errors.
- Regional failover includes backend state, credentials, and capacity.

## 24. Popular Interview Questions

1. **Why use an API gateway with microservices?**  
   Expected answer points: stable client boundary, topology hiding, routing, authentication, coarse policy, rate limits, and reduced public surface.
2. **What should not be placed in an API gateway?**  
   Expected answer points: domain rules, resource-state authorization, workflow ownership, database access, and unbounded composition.
3. **API gateway versus load balancer?**  
   Expected answer points: API lifecycle/policy/client boundary versus primarily distributing network/application traffic among healthy targets.
4. **API gateway versus service mesh?**  
   Expected answer points: north-south external API concerns versus east-west workload identity/routing/telemetry; sometimes overlapping implementation.
5. **What is a BFF and when is it useful?**  
   Expected answer points: client-specific backend/composition when web/mobile/partner needs differ materially; extra ownership and deployment cost.
6. **Where should authorization happen?**  
   Expected answer points: gateway validates identity/coarse scope; service enforces resource and business authorization; prevent forged context.
7. **How do you prevent the gateway from being a single point of failure?**  
   Expected answer points: stateless horizontal data plane, multi-zone instances, health/capacity, cached config, isolation, tested rollback.
8. **Should a gateway retry backend requests?**  
   Expected answer points: limited transient retry within deadline, only safe/idempotent work, one retry owner, avoid amplification.
9. **What are the risks of response aggregation?**  
   Expected answer points: fan-out/tail latency, partial failure, capacity, contract coupling, N+1; bound and consider read model/BFF.
10. **How does a gateway help strangler migration?**  
    Expected answer points: stable external contract and gradual route movement with telemetry/rollback; data/ownership extraction still required.
11. **What should be monitored at a gateway?**  
    Expected answer points: rate, status, latency split, auth/limit rejection, bytes, timeout/retry, target health, route/client/region.
12. **What is a gateway monolith?**  
    Expected answer points: shared gateway accumulates domain logic and translations so service changes require coordinated gateway releases.
