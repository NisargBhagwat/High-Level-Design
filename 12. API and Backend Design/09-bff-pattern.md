# Backend for Frontend (BFF) Pattern

## 1. What the BFF Pattern Is

Backend for Frontend creates a backend service tailored to one frontend experience or client type.

~~~mermaid
flowchart LR
    M["Mobile app"] --> MB["Mobile BFF"]
    W["Web app"] --> WB["Web BFF"]
    MB --> U["User service"]
    MB --> O["Order service"]
    WB --> U
    WB --> O
    WB --> A["Analytics service"]
~~~

The mobile and web BFFs can expose different response shapes, aggregation, caching, and release cadence while using shared domain services.

## 2. The Problem Before BFF

A general backend serves mobile, desktop web, TV, and partner clients.

Their needs conflict:

- Mobile needs fewer bytes and round trips.
- Web needs richer data and parallel screen sections.
- TV uses different navigation and refresh patterns.
- Partner API needs stable domain contracts, not UI views.
- Frontends release at different speeds.

One shared experience API becomes:

- Full of flags and optional fields
- A coordination bottleneck between teams
- Over-fetching for some clients and under-fetching for others
- Hard to optimize or deploy independently

A BFF moves client-specific adaptation out of domain services.

## 3. What a BFF Does

Good responsibilities:

- Aggregate data for a screen/journey
- Adapt representation to device/network constraints
- Reduce client round trips
- Hide service topology
- Apply client-specific caching
- Orchestrate short read flows
- Translate domain errors into experience-specific states
- Support frontend release cadence
- Perform server-side token/session mediation where appropriate

It should remain thin and experience-focused.

## 4. What a BFF Should Not Own

Avoid putting shared domain rules only in one BFF:

- Pricing
- Inventory correctness
- Payment authorization
- Order state transitions
- Tenant/resource authorization
- Durable workflow ownership

If mobile and web require the same business invariant, put it in the domain service so all callers receive the same protection.

The BFF may decide presentation behavior, such as omitting recommendations after a timeout.

## 5. BFF vs API Gateway

| API gateway | BFF |
|---|---|
| Shared perimeter | Client-specific backend |
| TLS, routing, auth validation, coarse limits | Aggregation and representation |
| Stable across many clients/domains | Evolves with one frontend |
| Platform/infrastructure ownership | Frontend-aligned ownership |
| Minimal domain awareness | Experience/journey awareness |

Common architecture:

~~~text
client -> API gateway -> client BFF -> domain services
~~~

Combining them in one deployment is possible for a small system, but keep conceptual ownership clear.

## 6. BFF vs General Aggregator

A general aggregation service exposes reusable composite domain APIs to many consumers.

A BFF exposes operations shaped for a specific user interface:

~~~http
GET /mobile/home-screen
GET /web/order-management-page
~~~

If two clients need identical behavior and lifecycle, sharing may be appropriate. Creating one BFF per device model or page creates excessive services.

Choose boundaries by materially different client requirements and team ownership.

## 7. BFF vs GraphQL

GraphQL lets clients select fields and can reduce over-fetching. It may replace some fixed aggregation endpoints.

It does not automatically solve:

- Resolver authorization
- N+1 calls
- Rate/cost limits
- Caching
- Cross-service failure
- Client-specific business orchestration
- Token/session security

GraphQL can be the interface exposed by a BFF. A shared GraphQL graph can also serve several clients when requirements and governance permit.

## 8. Ownership Model

The frontend-aligned team commonly owns:

- Frontend
- Its BFF contract
- Client-specific tests and SLO
- Deployment coordination

Domain teams own:

- Domain APIs and events
- Invariants and resource authorization
- Data and workflows

Platform team may own:

- Gateway
- Runtime templates
- Authentication libraries
- Observability and deployment controls

Without clear ownership, the BFF becomes abandoned middleware.

## 9. Request Flow and Aggregation

Mobile home screen needs:

~~~text
profile + recent orders + offers + notification count
~~~

The BFF can call services in parallel:

~~~mermaid
sequenceDiagram
    participant C as Mobile
    participant B as Mobile BFF
    participant U as User
    participant O as Orders
    participant R as Recommendations
    C->>B: GET /home
    par Required calls
        B->>U: profile
        B->>O: recent orders
    and Optional call
        B->>R: offers
    end
    U-->>B: profile
    O-->>B: orders
    R-->>B: offers or timeout
    B-->>C: one mobile response
~~~

Parallelism reduces serial latency but increases downstream concurrency and makes tail/partial behavior important.

## 10. Required vs Optional Dependencies

Classify every call:

- Required for a valid screen
- Optional enhancement
- Cacheable fallback
- Asynchronous side effect

Example:

~~~text
profile: required
orders: required
recommendations: optional, 100 ms budget
analytics event: asynchronous
~~~

The BFF can return a usable response without optional data. Do not hide failure of required correctness data.

## 11. Timeout and Deadline Budget

Client deadline:

~~~text
800 ms total
100 ms network/gateway
500 ms BFF/dependencies
100 ms serialization/transfer
100 ms safety
~~~

The BFF:

- Propagates remaining deadline
- Cancels abandoned calls
- Avoids layered retry multiplication
- Gives optional calls shorter budgets
- Uses idempotency for mutation retries

Fan-out completion depends on the slowest required branch.

## 12. Partial Response Design

Options:

### Omit optional section

Simple, but client must handle absence.

### Explicit component status

~~~json
{
  "profile": {},
  "orders": [],
  "recommendations": null,
  "errors": [
    {
      "component": "recommendations",
      "code": "TEMPORARILY_UNAVAILABLE"
    }
  ]
}
~~~

### Serve stale cached section

Useful when freshness permits.

Do not return overall 200 while silently omitting a required mutation or security decision.

## 13. Response Shaping

Domain response:

~~~json
{
  "id": "ord_847",
  "customerId": "cust_42",
  "internalRiskState": "LOW",
  "items": [],
  "audit": {}
}
~~~

Mobile BFF response:

~~~json
{
  "id": "ord_847",
  "statusLabel": "Confirmed",
  "itemCount": 3
}
~~~

Benefits:

- Less bandwidth
- Stable client view
- Internal/sensitive fields hidden

Cost:

- Mapping and version tests
- Potential duplicated transformation across BFFs
- Domain changes require coordination

Share mapping libraries only when they truly reduce duplication without coupling release cycles.

## 14. Authentication and Sessions

For browser BFF:

- Browser can use Secure, HttpOnly, SameSite session cookie.
- BFF holds/uses server-side OAuth tokens for downstream calls.
- Browser is not exposed to long-lived downstream tokens.
- CSRF protection is required for cookie-authenticated mutations.

For native mobile:

- App commonly obtains OAuth tokens securely and calls mobile BFF.
- BFF validates audience/scopes and forwards/exchanges appropriate identity.

Do not forward one powerful external token indiscriminately to every service. Use least privilege and trusted workload-to-workload identity.

## 15. Authorization

BFF can make experience-level checks:

- Is feature enabled for this client?
- Should this control be shown?

But security is enforced server-side in domain services:

- Can caller read order 847?
- Can caller issue refund?

Hiding a button is not authorization.

## 16. Caching

BFF cache can store:

- Public/reference data
- Per-user composed screen with very careful scope
- Optional recommendations
- Short-lived domain responses

Challenges:

- Aggregate response freshness is the minimum/combination of parts.
- One changed component can invalidate the whole object.
- User/tenant cache isolation is critical.
- High-cardinality personalized cache may have low hit ratio.

Sometimes caching individual domain calls is better than caching the full composed response.

## 17. Writes and Orchestration

BFF can expose one client command:

~~~http
POST /mobile/checkout
~~~

But durable multi-service workflow should be owned by a domain/application service:

~~~text
BFF -> Checkout service -> inventory/payment/order workflow
~~~

If the BFF directly coordinates inventory and payment, other clients may implement different correctness and recovery.

Keep BFF mutation orchestration short and delegate durable business processes.

## 18. Versioning

BFF and frontend can often deploy together, reducing public long-term version burden.

Still consider:

- Installed mobile versions cannot update instantly.
- Web rollbacks may call old endpoints.
- Cached assets/service workers persist.
- TV/device clients update slowly.

Support a bounded compatibility window and measure active client versions.

Domain API evolution remains independent from BFF contract evolution.

## 19. Scaling and Isolation

Separate BFFs allow:

- Mobile and web scaling independently
- Different timeouts/cache
- Failure isolation by client
- Separate release cadence

Costs:

- More services/deployments
- Duplicate platform concerns
- More network hops
- Each BFF needs security/observability/on-call

Use shared runtime templates and gateway policies, but avoid a shared BFF codebase that recreates coupling.

## 20. Observability

Track:

- End-to-end client journey latency
- BFF processing and downstream span latency
- Fan-out count
- Required/optional dependency failure
- Partial/stale response rate
- Payload bytes and compression
- Cache hit/miss
- Client app/version/device class
- Domain call rate amplification
- Business outcome

Use bounded version/device dimensions in metrics. High-cardinality request/user context belongs in traces/logs with controls.

## 21. Testing

- Contract tests for supported frontend versions
- Required/optional failure tests
- Deadline/cancellation tests
- Fan-out load tests
- Domain authorization tests
- Partial/stale response tests
- Session/CSRF/token tests
- Payload size/mobile-network tests
- Frontend+BFF end-to-end tests
- Domain contract compatibility tests

Mocking every domain can miss integrated latency and auth behavior; include representative integration tests.

## 22. When to Use BFF

Use when:

- Client experiences materially differ.
- Shared backend has excessive client-specific flags/coordination.
- Round-trip/payload optimization matters.
- Frontend team needs independent contract/release ownership.
- Failure and caching behavior differ by client.

Avoid when:

- Only one client exists.
- Clients need nearly identical APIs.
- A simple gateway or GraphQL layer already solves the need.
- Team cannot operate additional services.
- Proposed BFF would merely proxy calls without adaptation.

## 23. Real-World Example

Mobile order screen:

- Needs summary, one image, delivery status
- Slow network
- Optional recommendations

Desktop operations screen:

- Needs full items, audit timeline, customer details
- Larger display
- Internal employee authorization

Design:

1. Gateway authenticates/routes both.
2. Mobile BFF returns compact customer-safe view.
3. Web operations BFF returns richer employee-authorized composition.
4. Order service remains source of order authorization/state.
5. Recommendation timeout degrades only mobile optional section.
6. Durable refund workflow remains in payment/order domain.

New problems:

- Two BFF deployments/contracts
- Shared domain call capacity
- Mapping duplication
- Client-version support

## 24. AWS Example

An AWS architecture might use CloudFront/WAF and API Gateway at the perimeter, then separate Lambda, ECS, or EKS services for mobile and web BFFs. The BFFs call domain services through private load balancing/service discovery and use CloudWatch/OpenTelemetry for end-to-end traces.

The service choices are examples; the pattern is client-specific ownership over shared domain APIs.

## 25. BFF Checklist

- Client differences justify a separate backend.
- BFF boundary follows experience/team ownership, not every screen/device.
- Domain invariants and resource authorization remain in domain services.
- Required/optional dependencies and partial behavior are explicit.
- End-to-end deadline and cancellation are propagated.
- Fan-out load and tail latency are measured.
- Payload is client-appropriate and hides internals.
- Session/token handling follows client threat model.
- Writes delegate durable workflows.
- Client-version compatibility window is measured.
- BFF scales/fails independently and is observable.
- Operational cost is justified over gateway/shared API alternatives.

## 26. Popular Interview Questions

1. **What is the BFF pattern?**  
   Expected answer points: separate backend tailored to a frontend/client experience; aggregation, representation, ownership.
2. **What problem does BFF solve?**  
   Expected answer points: conflicting client needs, over/under-fetching, round trips, shared-backend coordination.
3. **BFF versus API gateway?**  
   Expected answer points: client-specific experience logic versus shared perimeter/routing/auth/rate policy; often combined.
4. **What logic should not live in a BFF?**  
   Expected answer points: shared domain invariants, resource authorization, durable workflows, source-of-truth data.
5. **How does BFF differ from GraphQL?**  
   Expected answer points: GraphQL query interface can reduce fetching; BFF is ownership/orchestration boundary; can combine.
6. **How do you handle one optional downstream failure?**  
   Expected answer points: short budget, omit/explicit partial/stale cache; required vs optional contract.
7. **How do BFFs affect tail latency?**  
   Expected answer points: fan-out slowest required branch; parallelism, deadlines, cancellation, dependency budgets.
8. **Who should own a BFF?**  
   Expected answer points: frontend-aligned team owns client and BFF; domain teams own APIs/invariants; platform owns common boundary.
9. **How can a browser BFF improve token security?**  
   Expected answer points: HttpOnly secure session cookie; server-held downstream tokens; CSRF protection; least privilege.
10. **When should you not use BFF?**  
    Expected answer points: one/similar clients, simple gateway/GraphQL sufficient, no operational capacity, pass-through only.
11. **How do you avoid business workflow duplication across BFFs?**  
    Expected answer points: delegate commands to shared domain/application service; BFF only adapts client interaction.
12. **What are BFF trade-offs?**  
    Expected answer points: extra hop/services/ops, mapping duplication and domain load versus autonomy, payload and isolation.

