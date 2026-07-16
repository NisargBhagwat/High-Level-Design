# REST APIs

## 1. What REST Means

**REST (Representational State Transfer)** is an architectural style for networked systems. A REST API models business concepts as resources, identifies them using URIs, and manipulates their representations through standard HTTP semantics.

Example resources:

```text
/users/42
/users/42/orders
/orders/847
/products/100/reviews
```

REST is not a transport protocol or a strict message format. HTTP is commonly used as the protocol, while JSON is commonly used as the representation format.

## 2. The Problem It Solves

Without a consistent API style, endpoints can become a collection of unrelated remote functions:

```text
/getUser
/createNewUser
/updateUserAddress
/deleteExistingUser
```

Each function may invent its own naming, error handling, caching, and retry behavior. Clients become tightly coupled to server implementation details.

REST provides a uniform resource-oriented interface that can use existing HTTP capabilities such as methods, status codes, caching, authentication, proxies, and content negotiation.

## 3. REST Constraints

### Client-server separation

The client handles presentation or consumption, while the server owns resources and business rules. They can evolve independently as long as the interface remains compatible.

### Stateless requests

Each request contains enough information for the server to understand it. The application does not depend on conversational state stored only in one server instance.

This does not mean the system has no state. Resource state remains in databases, and authentication state may be represented by tokens or shared sessions.

### Cacheable responses

Responses should explicitly indicate whether and how intermediaries or clients may cache them.

### Uniform interface

Resources are identified by URIs and manipulated through standard semantics. Representations are self-descriptive enough for clients and intermediaries to process.

### Layered system

The client does not need to know whether it is connected directly to the application or through a CDN, gateway, proxy, or load balancer.

### Code on demand (optional)

A server may send executable code to a client, such as JavaScript, but APIs rarely discuss this optional constraint.

## 4. Resource-Oriented Design

Use nouns for resources and HTTP methods for actions.

Prefer:

```http
GET    /orders/847
POST   /orders
PATCH  /orders/847
DELETE /orders/847
```

Avoid making every endpoint an arbitrary verb:

```text
/getOrder
/createOrder
/changeOrder
/removeOrder
```

Some domain actions do not fit cleanly into basic CRUD. Model the action as a resource or explicit subresource:

```http
POST /orders/847/cancellations
POST /payments/123/refunds
```

This records a business event more clearly than pretending the operation is a generic field update.

## 5. Resource Representations

A resource is the conceptual entity; a representation is the data sent over the network.

```json
{
  "id": "847",
  "status": "CONFIRMED",
  "customerId": "42",
  "total": {
    "currency": "INR",
    "amount": 2500
  },
  "createdAt": "2026-07-14T10:30:00Z"
}
```

The database schema does not need to match the public API representation. Exposing tables directly creates tight coupling and can leak internal or sensitive fields.

## 6. HTTP Methods in REST

### GET

Reads a resource or collection. It should not change business state.

```http
GET /products/42
GET /products?category=keyboard&limit=20
```

### POST

Creates a subordinate resource or asks a resource to process a command.

```http
POST /orders
POST /orders/847/cancellations
```

### PUT

Creates or replaces the resource at a client-known URI.

```http
PUT /users/42/preferences
```

PUT is expected to be idempotent.

### PATCH

Applies a partial update.

```http
PATCH /users/42
```

Patch semantics must be documented. A patch that sets `name` is naturally repeatable; a patch that says `increment balance by 10` is not.

### DELETE

Deletes or marks a resource as deleted. Repetition should preserve the intended deleted state.

## 7. Status Codes and API Meaning

| Situation | Common status |
|---|---|
| Successful read or update | `200 OK` |
| Resource created | `201 Created` with `Location` |
| Accepted for asynchronous processing | `202 Accepted` |
| Success with no response body | `204 No Content` |
| Invalid request syntax or fields | `400 Bad Request` |
| Missing or invalid authentication | `401 Unauthorized` |
| Authenticated but forbidden | `403 Forbidden` |
| Resource not found | `404 Not Found` |
| State or version conflict | `409 Conflict` |
| Validation understood but rejected | `422 Unprocessable Content` |
| Rate limit exceeded | `429 Too Many Requests` |
| Unexpected server failure | `500 Internal Server Error` |
| Temporary overload or maintenance | `503 Service Unavailable` |

The exact choice matters less than consistent, documented semantics that clients can act upon.

## 8. Consistent Error Design

Errors should be machine-readable and useful to humans without exposing internal secrets.

```json
{
  "code": "INSUFFICIENT_INVENTORY",
  "message": "The requested quantity is not available.",
  "details": {
    "productId": "42",
    "available": 2
  },
  "requestId": "req_7f8a"
}
```

Good error responses provide:

- Stable machine-readable code
- Safe human-readable message
- Field-level validation details where useful
- Correlation or request identifier
- Appropriate HTTP status

Do not return stack traces, SQL messages, credentials, or infrastructure details.

## 9. Collection APIs: Filtering, Sorting, and Pagination

Example:

```http
GET /orders?customerId=42&status=PAID&sort=-createdAt&limit=20&cursor=eyJpZCI6ODQ3fQ
```

### Offset pagination

```http
GET /orders?limit=20&offset=100
```

Advantages:

- Easy to understand
- Supports direct page selection

Problems:

- Large offsets can become expensive.
- Concurrent inserts or deletes can cause skipped or duplicated results.

### Cursor pagination

```http
GET /orders?limit=20&after=opaque-cursor
```

Advantages:

- Stable and efficient for large, changing datasets when backed by the right index
- Avoids scanning a large offset

Problems:

- Cannot easily jump to arbitrary page numbers.
- The cursor and ordering rules require careful design.

Use a stable, unique ordering such as `(createdAt, id)` so records with equal timestamps are deterministic.

## 10. Idempotency and Safe Retries

Network failures create uncertainty. A client may not know whether an order was created.

For an operation with side effects, accept an idempotency key:

```http
POST /payments
Idempotency-Key: checkout-847-payment
```

The server associates the key with the caller, normalized request, processing state, and final result. A duplicate request returns the original logical result rather than creating a second payment.

Important design questions:

- How long is the key retained?
- Is the key scoped by user or tenant?
- What happens if the same key is reused with different input?
- Is the key and business operation recorded atomically enough?
- How are concurrent requests with the same key coordinated?

## 11. Concurrency Control

Two clients may read the same resource and overwrite each other's updates.

Example:

1. Client A reads version 7.
2. Client B reads version 7.
3. Client A updates the address, producing version 8.
4. Client B updates the phone using stale version 7 and accidentally overwrites A's address.

Optimistic concurrency can use an ETag:

```http
ETag: "user-42-v7"
```

The client updates with:

```http
If-Match: "user-42-v7"
```

If the version has changed, the server rejects the request, commonly with `412 Precondition Failed` or a documented conflict response.

## 12. API Versioning

APIs evolve while older clients remain deployed.

Common approaches:

- URI version: `/v1/orders`
- Header or media-type version
- Additive evolution without an explicit new version

Good compatibility practices:

- Add optional fields rather than changing existing meanings.
- Clients should tolerate unknown response fields.
- Do not change field type or semantics silently.
- Deprecate with measurement, communication, and a migration window.
- Version only when a meaningful incompatible contract requires it.

URI versioning is visible and operationally simple, though it treats version as part of resource location. Header versioning keeps URIs cleaner but can be less obvious to users and infrastructure.

## 13. Authentication and Authorization

REST does not define one authentication mechanism. Common choices include:

- Secure session cookie
- OAuth 2.0 access token
- Signed service credential
- API key for identifying a calling application

Every protected operation must be authorized on the server. A valid identity does not automatically permit every resource or action.

Do not place secrets or access tokens in URLs because URLs may be stored in browser history, access logs, analytics, and referrer information.

## 14. Caching REST Responses

Read-heavy resources can use HTTP caching:

```http
Cache-Control: public, max-age=60
ETag: "product-42-v8"
```

Benefits:

- Lower latency
- Reduced server and database load
- Better availability during brief origin problems

New problems:

- Stale data
- Cache invalidation
- Risk of caching user-specific data incorrectly
- Inconsistent behavior across intermediaries

Cache public product information more freely than account balances or personalized responses. Use `private`, `no-cache`, or `no-store` according to the required semantics.

## 15. Long-Running Operations

An HTTP request should not remain open for a long batch job unless streaming is specifically required.

A common asynchronous pattern is:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant W as Worker

    C->>A: POST /reports
    A-->>C: 202 Accepted, /jobs/123
    A->>W: Enqueue generation
    W-->>A: Store completed result
    C->>A: GET /jobs/123
    A-->>C: SUCCEEDED + result URL
```

This solves request timeout and capacity problems but adds job state, retry, cancellation, expiry, authorization, and notification concerns.

## 16. Bulk Operations

One request per item can create high network and server overhead. A bulk endpoint can process many items:

```http
POST /products/batch
```

New design questions include:

- Maximum batch size
- All-or-nothing versus partial success
- Per-item error reporting
- Timeout and retry behavior
- Idempotency for individual items

For very large work, accept an asynchronous job instead of an unbounded synchronous batch.

## 17. Rate Limiting

Rate limits protect capacity, fairness, and cost.

Useful response fields may include remaining quota and reset timing, while `429 Too Many Requests` and `Retry-After` tell clients when to slow down.

Rate limits may be scoped by user, tenant, API key, IP address, endpoint, or cost unit. IP-only limits are weak for users behind shared networks and attackers using many IPs.

## 18. REST Advantages

- Familiar HTTP methods and status codes
- Broad support from browsers, proxies, gateways, and tools
- Human-readable JSON is easy to inspect
- Cache-friendly for suitable resources
- Loose coupling through resource representations
- Language and platform independence
- Simple request-response model for public APIs

## 19. REST Disadvantages and New Problems

- Clients may fetch too much or too little data.
- Multiple resources can require several round trips.
- No mandatory schema or contract language.
- JSON and HTTP headers can be verbose.
- Bidirectional real-time communication is not REST's strength.
- Mapping complex business commands to resources requires judgment.
- Distributed transactions do not become simple because the API is RESTful.
- API compatibility must be maintained for deployed clients.

Possible alternatives include gRPC for strongly typed internal RPC, GraphQL for client-selected response shapes, WebSocket for bidirectional real-time communication, and messaging for asynchronous workflows.

## 20. REST vs RESTful

Many JSON-over-HTTP APIs are called REST APIs even when they do not implement every formal REST constraint, especially hypermedia controls.

In interviews, focus on practical quality:

- Resource-oriented URIs
- Correct HTTP semantics
- Stateless requests
- Clear status and error behavior
- Caching where appropriate
- Idempotency and concurrency handling
- Stable, evolvable contracts

Avoid debating labels when the real design trade-offs are more important.

## 21. Real-World Example: Order Creation

Request:

```http
POST /orders
Content-Type: application/json
Authorization: Bearer <access-token>
Idempotency-Key: checkout-42-attempt-1

{
  "items": [
    {"productId":"100","quantity":2}
  ],
  "shippingAddressId": "addr-7"
}
```

The server should:

1. Authenticate and authorize the customer.
2. Validate the request shape and limits.
3. Load authoritative product and price data.
4. Handle inventory according to business consistency requirements.
5. Atomically create or coordinate the order state.
6. Record the idempotency result.
7. Return `201 Created` and a `Location` header, or `202 Accepted` if processing continues asynchronously.

The client-supplied product price should not be trusted.

## 22. Design Guidelines

- Model stable business resources, not database tables.
- Use nouns in URIs and methods for standard operations.
- Use explicit subresources for important domain actions.
- Define a consistent error schema.
- Support idempotency for retryable side-effecting operations.
- Use cursor pagination for large, changing collections.
- Enforce request size, page size, and complexity limits.
- Use optimistic concurrency where lost updates matter.
- Make backward-compatible changes whenever possible.
- Protect every operation with server-side validation and authorization.
- Document timeouts, retries, rate limits, and consistency semantics.
- Add correlation IDs and distributed tracing.

## 23. Common Mistakes and Misconceptions

### Using verbs everywhere

Verb endpoints lose the uniform interface and become inconsistent. Use resources and subresources where practical.

### Returning `200` for every outcome

Clients and infrastructure lose standard error semantics. Use meaningful status codes plus a stable error body.

### Exposing database rows directly

This leaks internal structure, creates security risks, and prevents independent evolution.

### Assuming POST retries are harmless

The operation may be duplicated after a timeout. Use idempotency controls.

### Treating authentication as authorization

Knowing who called does not prove they can access a specific resource.

### Returning an unlimited collection

Datasets grow. Every collection endpoint should have a bounded response strategy.

### Assuming REST requires JSON

REST is an architectural style. A resource can have JSON, XML, HTML, or other representations.

## 24. Interview-Ready Summary

REST is a resource-oriented architectural style commonly implemented with HTTP. Good REST APIs use stable resource URIs, standard methods and status codes, stateless requests, clear representations, bounded collections, consistent errors, authorization, caching where safe, idempotency for retries, and concurrency controls for lost updates. REST is excellent for broadly compatible request-response APIs but may be less efficient than typed RPC for internal calls and less suitable than WebSocket or messaging for real-time or asynchronous communication.

## 25. Popular Interview Questions

### 1. What is REST?

Expected answer: An architectural style based on resources, representations, a uniform interface, stateless requests, cacheability, client-server separation, and layered systems.

### 2. What makes an API RESTful?

Expected answer: Resource-oriented identifiers, standard operation semantics, stateless requests, self-descriptive representations, cache rules, and separation between client and server. Formal REST also includes hypermedia constraints.

### 3. How should REST endpoints be named?

Expected answer: Use stable resource nouns such as `/orders/847`; use HTTP methods for common actions and explicit subresources for important domain commands.

### 4. Compare POST, PUT, and PATCH.

Expected answer: POST creates under a collection or triggers processing and is not inherently idempotent. PUT creates or replaces a known resource and is idempotent. PATCH performs a partial update with idempotency depending on its semantics.

### 5. How do you make order or payment creation safely retryable?

Expected answer: Use a caller-scoped idempotency key, detect concurrent duplicates, persist the operation state and result, reject key reuse with different input, and return the same logical outcome.

### 6. Offset pagination or cursor pagination?

Expected answer: Offset is simple and supports page jumps but becomes expensive and unstable for changing data. Cursor pagination is more stable and scalable when based on an indexed, unique ordering.

### 7. How do you prevent lost updates?

Expected answer: Use optimistic concurrency with a version or ETag and a conditional update such as `If-Match`; reject updates based on stale versions.

### 8. How do you version an API?

Expected answer: Prefer backward-compatible additive changes. For incompatible contracts, use a clear version strategy such as URI or header versioning, with deprecation metrics and migration support.

### 9. How do you design errors?

Expected answer: Use a meaningful HTTP status, stable machine-readable error code, safe message, optional field details, and request ID. Do not expose internal stack traces.

### 10. How do you handle a long-running API operation?

Expected answer: Return `202 Accepted` with a job resource, process asynchronously, expose status and result retrieval, and define retry, cancellation, expiry, and failure behavior.

### 11. What are REST's disadvantages?

Expected answer: Possible over-fetching or under-fetching, multiple round trips, verbose payloads, optional schema discipline, compatibility burden, and weak fit for bidirectional real-time communication.

### 12. REST vs gRPC: when would you choose each?

Expected answer: REST is broadly compatible and convenient for public/browser APIs. gRPC provides strongly typed contracts, compact binary messages, code generation, and streaming, making it useful for controlled service-to-service environments.

### 13. REST vs GraphQL: what is the trade-off?

Expected answer: REST offers simple resource endpoints and HTTP caching. GraphQL allows clients to select fields and combine graph data but adds query complexity, authorization, caching, and cost-control challenges.

### 14. How do you secure a REST API?

Expected answer: HTTPS, strong authentication, resource-level authorization, input validation, output control, rate limiting, secret management, secure logging, and protection against common application attacks.

### 15. Should REST resources match database tables?

Expected answer: No. API resources represent the domain contract and may combine or hide multiple storage structures so the API and database can evolve independently.
