# gRPC

## 1. What gRPC Is

**gRPC** is a high-performance Remote Procedure Call (RPC) framework. It allows a client to call a method on a remote service using a strongly defined contract, almost as if it were calling a local function.

```text
orderService.GetOrder(request) -> response
```

The call is still a network operation and can fail, time out, or partially complete. The local-function appearance improves developer ergonomics but must not hide distributed-system realities.

gRPC commonly uses:

- **Protocol Buffers (Protobuf)** to define services and message schemas
- **HTTP/2** as the transport
- Generated client and server code
- Binary-encoded messages

## 2. The Problem It Solves

JSON-over-HTTP APIs are widely compatible and easy to inspect, but large internal systems can face several issues:

- API contracts are described separately or inconsistently.
- Clients manually serialize and validate payloads.
- JSON field names and text encoding increase payload size.
- Different teams may interpret types differently.
- Generating consistent clients for several languages takes effort.
- Streaming is not naturally expressed by ordinary REST endpoints.
- Internal service calls may require lower latency and higher throughput.

gRPC addresses these problems with an interface definition language, generated code, compact serialization, HTTP/2 multiplexing, and first-class streaming.

## 3. Contract-First Design with Protobuf

A `.proto` file defines messages and service methods:

```protobuf
syntax = "proto3";

package orders.v1;

service OrderService {
  rpc GetOrder(GetOrderRequest) returns (Order);
  rpc ListOrders(ListOrdersRequest) returns (stream Order);
}

message GetOrderRequest {
  string order_id = 1;
}

message ListOrdersRequest {
  string customer_id = 1;
  int32 page_size = 2;
}

message Order {
  string id = 1;
  string status = 2;
  int64 total_minor_units = 3;
  string currency = 4;
}
```

From this contract, tooling generates:

- Client stubs that expose callable methods
- Server interfaces that developers implement
- Serialization and deserialization code
- Language-specific message types

The contract becomes a shared source of truth across services and programming languages.

## 4. How a gRPC Call Works

```mermaid
sequenceDiagram
    participant C as Generated client stub
    participant N as gRPC transport
    participant S as Generated server handler
    participant B as Business logic

    C->>C: Serialize request with Protobuf
    C->>N: Send HTTP/2 frames
    N->>S: Deliver method and message
    S->>B: Invoke implementation
    B-->>S: Return result
    S-->>C: Serialized response or gRPC status
```

The generated stub hides framing and serialization, but the application must still define deadlines, retries, authentication, authorization, and error behavior.

## 5. Four gRPC Communication Types

### Unary RPC

One request produces one response.

```text
Client -> one request -> Server
Client <- one response <- Server
```

Use cases: retrieve an order, validate a coupon, create a user.

### Server-streaming RPC

One request produces a stream of responses.

```text
Client -> one request -> Server
Client <- response 1, response 2, ... <- Server
```

Use cases: stream query results, live updates, or a large result set incrementally.

### Client-streaming RPC

The client sends a stream of messages and receives one response.

```text
Client -> chunk 1, chunk 2, ... -> Server
Client <- final response <- Server
```

Use cases: upload chunks, aggregate telemetry, or send a sequence of measurements.

### Bidirectional-streaming RPC

Both sides send independent streams over one call.

```text
Client <-> message stream <-> Server
```

Use cases: collaborative sessions, interactive processing, or continuous device communication.

Application-level ordering and concurrency semantics must still be designed.

## 6. Why HTTP/2 Helps

HTTP/2 provides:

- Multiple concurrent streams over one connection
- Binary framing
- Header compression
- Long-lived streams
- Flow-control mechanisms

Connection reuse reduces repeated setup. Multiplexing avoids requiring one connection per concurrent request.

However, HTTP/2 does not make downstream services infinitely concurrent. Server thread pools, event loops, database pools, CPU, and memory still need bounds.

## 7. Protobuf Encoding

Protobuf encodes structured data into a compact binary representation. Each field has a numeric identifier:

```protobuf
string order_id = 1;
```

The field number, not only the name, is part of the wire contract. This enables compact messages and schema evolution.

Advantages over plain JSON in controlled systems:

- Smaller payloads in many workloads
- Faster serialization in many implementations
- Explicit data types
- Generated code
- Backward-compatible evolution rules

Trade-offs:

- Payloads are not naturally human-readable.
- Debugging requires gRPC-aware tools or descriptors.
- Protobuf has its own type and evolution rules.
- Performance gains depend on the real workload and must be measured.

## 8. Schema Evolution Rules

Long-lived services require compatible contracts.

Important practices:

- Never reuse a deleted field number.
- Reserve removed field numbers and names.
- Add new optional-compatible fields rather than changing existing meaning.
- Do not change a field to an incompatible wire type.
- Do not make old clients depend on a newly added field.
- Preserve method behavior, not only message decodability.
- Test old-client/new-server and new-client/old-server combinations where required.

Example:

```protobuf
message Order {
  reserved 5;
  reserved "legacy_reference";

  string id = 1;
  string status = 2;
  int64 total_minor_units = 3;
  string currency = 4;
  string display_reference = 6;
}
```

Binary compatibility does not guarantee semantic compatibility. Changing what `status = "READY"` means can break clients even if decoding succeeds.

## 9. Deadlines, Timeouts, and Cancellation

Every remote call needs a deadline. Without one, calls can consume resources indefinitely and trigger cascading failures.

A deadline specifies the latest useful completion time. When exceeded, the call fails with a deadline status. Services should propagate a reduced remaining deadline to dependencies.

```text
Client deadline: 800 ms
Order service spends: 100 ms
Remaining downstream budget: less than 700 ms
```

Cancellation should also propagate where possible so downstream work stops when the result is no longer needed.

A deadline does not prove that no side effect occurred. Write operations still require idempotency and status-recovery design.

## 10. Error Model

gRPC returns a status code and optional details.

Common codes include:

- `INVALID_ARGUMENT`: request validation failed
- `UNAUTHENTICATED`: valid identity is absent
- `PERMISSION_DENIED`: caller lacks permission
- `NOT_FOUND`: resource does not exist
- `ALREADY_EXISTS`: create conflicts with existing resource
- `FAILED_PRECONDITION`: system state does not permit the operation
- `ABORTED`: concurrency conflict or transaction abort
- `RESOURCE_EXHAUSTED`: quota or capacity exceeded
- `UNAVAILABLE`: temporary service or network unavailability
- `DEADLINE_EXCEEDED`: deadline passed
- `INTERNAL`: unexpected server failure

Applications should define stable domain error details rather than parsing human-readable strings.

## 11. Metadata, Authentication, and Interceptors

gRPC metadata carries request information similar to HTTP headers:

- Access tokens
- Correlation IDs
- Trace context
- Tenant identifiers
- Locale

Interceptors can implement cross-cutting behavior such as:

- Authentication
- Authorization hooks
- Logging
- Metrics
- Distributed tracing
- Retry policies
- Request validation

Business authorization should remain explicit and testable. An interceptor can establish caller identity, while the service verifies whether that identity may access a particular resource.

## 12. Load Balancing and Service Discovery

At scale, a logical gRPC service runs on multiple instances.

```mermaid
flowchart LR
    C["gRPC client"] --> LB["Load balancer or client-side resolver"]
    LB --> S1["Service instance 1"]
    LB --> S2["Service instance 2"]
    LB --> S3["Service instance 3"]
```

Two broad patterns exist:

### Proxy load balancing

The client connects to a load balancer, which chooses a backend. This centralizes routing and simplifies clients but adds a network hop.

### Client-side load balancing

The client discovers healthy instances and chooses one. This can reduce proxy overhead but requires service discovery, health information, balancing logic, and consistent client libraries.

Long-lived HTTP/2 connections can create uneven distribution if a connection remains attached to one backend. The load-balancing design must operate at an appropriate request or stream level.

## 13. Retries and Idempotency

Automatic retries are useful for temporary failures, but unsafe retries can duplicate business operations.

Retry only when:

- The failure is plausibly transient.
- The operation is read-only, naturally idempotent, or protected by an idempotency key.
- The deadline and retry budget permit another attempt.
- Backoff and jitter prevent synchronized retry storms.

Do not let multiple layers retry independently without a shared budget. Three attempts at the gateway, service, and database client can multiply into many downstream requests.

## 14. Flow Control and Backpressure

Streaming producers can generate messages faster than consumers process them. HTTP/2 and gRPC provide transport-level flow control, but applications still need bounds for:

- Messages buffered in memory
- Per-stream processing concurrency
- Maximum message size
- Stream duration
- Slow consumers
- Application queue depth

Possible responses include slowing producers, rejecting work, sampling low-value data, closing unhealthy streams, or using a durable message broker when data must survive disconnects.

## 15. gRPC and Browsers

Browsers do not expose every low-level HTTP/2 capability needed by native gRPC clients. **gRPC-Web** uses a browser-compatible protocol with a translating proxy or compatible server.

For public browser-facing APIs, REST/JSON or GraphQL may be simpler. A common architecture uses REST externally and gRPC between controlled backend services.

```mermaid
flowchart LR
    B["Browser"] -->|REST/JSON| G["API gateway or BFF"]
    G -->|gRPC| O["Order service"]
    G -->|gRPC| P["Product service"]
```

This is a choice, not a universal rule. Avoid translation layers unless they provide real value.

## 16. gRPC vs REST

| Concern | gRPC | REST/JSON |
|---|---|---|
| Contract | Protobuf-first, strongly typed | Can use OpenAPI, but often less strictly enforced |
| Encoding | Compact binary | Usually human-readable JSON |
| Streaming | First-class in several directions | Possible, but not the basic REST model |
| Browser support | Requires gRPC-Web or gateway | Native and universal |
| Debugging | Specialized tools | Simple with common HTTP tools |
| Code generation | Central workflow | Optional |
| Caching | Less aligned with ordinary web caches | Strong HTTP caching ecosystem |
| Best fit | Controlled service-to-service calls | Public APIs and broad interoperability |

Neither is always faster or better. Payload shape, network, processing, database work, and team operations usually matter more than protocol alone.

## 17. Advantages

- Strong, language-neutral contracts
- Generated clients and server interfaces
- Compact binary messages
- Efficient connection reuse and multiplexing
- Unary and streaming communication models
- Standard deadline, cancellation, and status concepts
- Good fit for polyglot internal microservices
- Easier detection of many contract mismatches at build time

## 18. Disadvantages and New Problems

- Binary messages are harder to inspect manually.
- Browser support is less direct.
- Protobuf schema governance is required.
- Load balancing long-lived connections needs care.
- Generated-code and toolchain versions must be managed.
- Public consumers may prefer ordinary HTTP/JSON compatibility.
- Streaming introduces resource, flow-control, and lifecycle complexity.
- RPC syntax can make remote calls look deceptively cheap and reliable.

Solutions include contract review, compatibility tests, deadlines, observability, gRPC-aware proxies, bounded streams, and choosing REST at boundaries where interoperability matters more.

## 19. When to Use gRPC

Good fit:

- Internal service-to-service communication
- Multiple implementation languages sharing one contract
- High request volume with meaningful serialization overhead
- Low-latency calls where measurement supports the choice
- Client, server, or bidirectional streaming
- Controlled clients that can use generated stubs

Less suitable:

- Simple public APIs intended for arbitrary consumers
- Browser-only systems without a gateway strategy
- Resources that benefit heavily from normal HTTP/CDN caching
- Small systems where the additional tooling has no practical benefit
- Environments where easy manual inspection is a priority

## 20. Real-World Example: Inventory Check

An order service calls an inventory service before confirming an order.

```protobuf
rpc ReserveInventory(ReserveInventoryRequest)
    returns (ReserveInventoryResponse);
```

The request includes an order ID, product quantities, and an idempotency identifier. The call has a deadline. The inventory service performs an atomic conditional reservation and returns a business result.

The generated type prevents accidental string-versus-number mismatches, but gRPC alone does not guarantee inventory consistency. That guarantee still depends on the inventory service's database transaction and idempotency design.

## 21. Design Guidelines

- Treat every RPC as a remote, failure-prone operation.
- Set and propagate deadlines.
- Keep service methods cohesive and contracts domain-oriented.
- Use stable domain error details.
- Make retryable writes idempotent.
- Bound message size, stream lifetime, and concurrency.
- Apply backpressure to streaming workloads.
- Never reuse Protobuf field numbers.
- Test schema and behavioral compatibility.
- Add tracing, metrics, and correlation metadata.
- Choose a deliberate load-balancing strategy for long-lived connections.
- Measure before claiming a performance advantage.

## 22. Common Misconceptions

### "gRPC is a database consistency solution"

gRPC is a communication framework. Transactions and consistency remain application and storage concerns.

### "Calling a generated method is like a local function call"

The syntax is similar, but latency, timeout, partial failure, retries, and serialization still apply.

### "gRPC is always faster than REST"

It is often efficient, but real performance depends on payloads, implementation, network, and downstream work. Benchmark the actual use case.

### "Protobuf compatibility means behavior is compatible"

Old clients may decode a message while being broken by changed business meaning.

### "HTTP/2 automatically balances every request"

Long-lived connections can remain attached to one endpoint. Load balancing must account for connection and stream behavior.

## 23. Interview-Ready Summary

gRPC is a contract-first RPC framework commonly using Protobuf and HTTP/2. It provides generated typed clients, compact binary serialization, multiplexed connections, deadlines, cancellation, standard statuses, and unary or streaming calls. It is especially useful for controlled service-to-service communication. Its costs include schema governance, less direct browser support, specialized debugging, and streaming or long-lived-connection complexity. gRPC improves communication but does not solve business consistency, idempotency, or distributed failure by itself.

## 24. Popular Interview Questions

### 1. What is gRPC?

Expected answer: A high-performance RPC framework that commonly uses Protobuf contracts, generated client/server code, binary serialization, and HTTP/2.

### 2. Why use gRPC instead of REST?

Expected answer: Strong contracts, code generation, compact messages, efficient multiplexing, and first-class streaming can benefit controlled internal services. REST remains simpler for browser and public interoperability.

### 3. What are the four gRPC communication types?

Expected answer: Unary, server streaming, client streaming, and bidirectional streaming.

### 4. What role does Protobuf play?

Expected answer: It defines service and message contracts, assigns typed fields with stable numbers, generates code, and serializes messages compactly.

### 5. How do you evolve a Protobuf schema safely?

Expected answer: Add compatible fields, never reuse removed field numbers, reserve deleted names and numbers, avoid incompatible type changes, and test semantic as well as wire compatibility.

### 6. Why are deadlines important?

Expected answer: They bound resource use and latency, prevent indefinitely waiting calls, and let remaining time be propagated through dependency chains.

### 7. Can a timed-out gRPC write be retried safely?

Expected answer: Not automatically. The server may have completed it. Retry only with idempotency or a status-recovery mechanism and an appropriate retry budget.

### 8. How does gRPC load balancing work?

Expected answer: Traffic can pass through a proxy load balancer or clients can discover and select instances. Long-lived HTTP/2 connections require attention to request distribution.

### 9. What is gRPC-Web?

Expected answer: A browser-compatible form of gRPC that typically works with a proxy or compatible backend because browsers do not expose all native gRPC transport capabilities.

### 10. How do you handle errors in gRPC?

Expected answer: Use canonical status codes plus structured domain error details; do not make clients parse free-form messages.

### 11. How do you handle backpressure in streaming RPCs?

Expected answer: Use transport flow control plus bounded application buffers, limited concurrency, slow-consumer policies, deadlines, and durable brokers when data must outlive a connection.

### 12. Does gRPC guarantee exactly-once processing?

Expected answer: No. Network retries and uncertain outcomes still occur. Exactly-once business effects require idempotency, deduplication, and transactional application design.

### 13. When would you avoid gRPC?

Expected answer: Public browser-first APIs, highly cacheable resources, simple systems that do not need its toolchain, or environments prioritizing universal manual interoperability.

### 14. Does gRPC require microservices?

Expected answer: No. It is a communication framework and can be used between any compatible client and server, though internal microservices are a common use case.
