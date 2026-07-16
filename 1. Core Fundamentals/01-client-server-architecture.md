# Client-Server Architecture

## 1. Why This Topic Matters

Almost every networked application is built around a simple interaction:

- A **client** asks for data or an operation.
- A **server** receives the request, performs the work, and returns a response.

A browser loading a website, a mobile app placing an order, and one microservice calling another are all examples of client-server communication.

Understanding this model is the starting point for DNS, HTTP, APIs, load balancing, caching, databases, microservices, and nearly every system design discussion.

## 2. The Problem It Solves

Before networked client-server systems, applications commonly stored their program, processing logic, and data on the same machine. This works for a single user but creates major limitations:

- Data is isolated on one device.
- Multiple users cannot easily share the same data.
- Every device must contain the full business logic.
- Updating the application on every device is difficult.
- Security rules are harder to enforce consistently.
- A user's device must provide all storage and computation.

Client-server architecture centralizes shared capabilities behind a network-accessible service.

```mermaid
flowchart LR
    C1["Web client"] -->|Request| S["Application server"]
    C2["Mobile client"] -->|Request| S
    C3["Another service"] -->|Request| S
    S -->|Read or write| D[("Database")]
    S -->|Response| C1
    S -->|Response| C2
    S -->|Response| C3
```

## 3. Core Components

### Client

The client initiates communication. It is responsible for presenting an interface or consuming a service.

Examples:

- Web browser
- Mobile application
- Desktop application
- Command-line program
- IoT device
- Another backend service

The client does not necessarily have a graphical interface. A payment service calling an inventory service is also acting as a client.

### Server

The server listens for requests and provides a capability. It may:

- Validate a request
- Authenticate and authorize a caller
- Execute business logic
- Read or update data
- Call another service
- Return a response

One physical machine may run several server processes, and one logical server may be implemented by thousands of machines.

### Network

The network carries messages between client and server. Communication is not instantaneous or perfectly reliable. Requests may be delayed, duplicated, reordered, or lost.

### Protocol

A protocol defines how both sides communicate. Examples include HTTP, WebSocket, gRPC, and database-specific protocols.

### Data store

Most useful servers need persistent state. This may be stored in a SQL database, NoSQL database, object store, search engine, or distributed file system.

## 4. Request-Response Flow

Consider a user opening `https://shop.example.com/products/42`:

1. The client resolves the domain name through DNS.
2. The client establishes a network connection.
3. For HTTPS, the client and server establish a secure TLS session.
4. The client sends an HTTP request.
5. The server authenticates and validates the request.
6. The server executes business logic.
7. The server may read the product from a cache or database.
8. The server returns an HTTP response.
9. The client renders the result.

The user sees one action, but the request may pass through a CDN, load balancer, API gateway, several services, caches, and databases.

## 5. Logical Tiers

### Two-tier architecture

The client communicates directly with a database or application server.

```text
Client <-> Database server
```

This can work for small internal applications, but exposing a database directly to clients creates security, coupling, and scalability problems.

### Three-tier architecture

Responsibilities are divided into:

1. Presentation tier: browser or mobile application
2. Application tier: business logic and APIs
3. Data tier: databases and storage

```mermaid
flowchart LR
    C["Presentation tier"] --> A["Application tier"] --> D[("Data tier")]
```

This is the common starting point for web systems because each tier can be changed and scaled independently.

### N-tier architecture

Large systems introduce additional layers such as CDN, API gateway, authentication service, cache, message broker, search engine, and separate domain services.

More layers improve specialization and independent scaling, but every network boundary adds latency, failure possibilities, and operational complexity.

## 6. Thin Clients and Thick Clients

### Thin client

Most logic runs on the server. The client primarily displays data and captures input.

Advantages:

- Centralized updates
- Consistent business rules
- Less client computation
- Easier control of sensitive logic

Disadvantages:

- Strong network dependency
- More server load
- Poorer offline capability

### Thick client

The client performs significant validation, computation, storage, or rendering.

Advantages:

- Responsive user experience
- Some offline functionality
- Reduced server computation

Disadvantages:

- Harder version management
- Duplicated logic across client types
- Client code cannot be trusted for security decisions

A common design uses both: the client provides fast validation for usability, while the server repeats security-critical validation.

## 7. Stateful and Stateless Communication

A **stateless server** can handle each request using information in the request or shared external stores. Any healthy instance can process the next request.

A **stateful server** keeps client-specific state in its local memory between requests. The client may need to return to the same instance.

Stateless application servers are generally easier to scale horizontally. Stateful requirements are not eliminated; state is moved to a database, distributed cache, or dedicated stateful service.

This topic is covered fully in [Stateless vs Stateful Services](./11-stateless-vs-stateful-services.md).

## 8. Synchronous and Asynchronous Interaction

### Synchronous request-response

The client waits for the server to complete the operation.

```text
Client -> Request -> Server
Client <- Response <- Server
```

Use it when the caller needs an immediate result, such as retrieving a profile or validating login credentials.

### Asynchronous interaction

The server accepts work and completes it later, often using a queue.

```mermaid
flowchart LR
    C["Client"] -->|Submit job| A["API server"]
    A -->|202 Accepted + job ID| C
    A --> Q["Queue"]
    Q --> W["Worker"]
    W --> D[("Result store")]
```

Use it for slow or retryable work such as video processing, report generation, or sending notifications.

Asynchronous processing improves responsiveness and absorbs traffic spikes, but introduces eventual completion, job tracking, retries, duplicate handling, and more complex error reporting.

## 9. How the Architecture Evolves Under Load

### Stage 1: One server

```text
Client -> Server containing application and database
```

This is simple and inexpensive. However, CPU, memory, storage, and network capacity are limited, and the machine is a single point of failure.

### Stage 2: Separate application and database

```text
Client -> Application server -> Database server
```

Each component can now be tuned independently. The new problem is that either component can still fail or become a bottleneck.

### Stage 3: Multiple application servers

```text
Client -> Load balancer -> Application servers -> Database
```

This adds capacity and application-tier availability. It requires stateless instances or shared session storage. The database may become the next bottleneck.

### Stage 4: Caches, replicas, and asynchronous workers

Frequently read data can be cached, read traffic can use replicas where acceptable, and slow work can move to queues.

The system handles more traffic, but now has cache invalidation, replication lag, message delivery, observability, and distributed failure concerns.

This evolution is central to system design: every solution removes one constraint while introducing new trade-offs.

## 10. Advantages

- Shared data and services for many clients
- Centralized security and business rules
- Independent client and server development
- Centralized maintenance and deployment
- Better resource utilization
- Ability to scale server-side components
- Support for many client types through stable APIs

## 11. Disadvantages and New Problems

- Network latency affects every remote operation.
- Network failures can produce timeouts and uncertain outcomes.
- The server may become a bottleneck or single point of failure.
- Centralized services attract security attacks.
- Version compatibility is required between clients and servers.
- Partial failure is possible: one dependency may fail while others remain healthy.
- Distributed debugging is harder than debugging one process.

Common solutions include load balancing, replication, caching, timeouts, retries with backoff, circuit breakers, API versioning, monitoring, and graceful degradation.

## 12. Real-World Example: E-commerce Checkout

The mobile application is the client. It calls an API server to place an order.

The server must not trust the price sent by the client. Instead, it:

1. Authenticates the user.
2. Reads authoritative prices from the product service.
3. Reserves inventory.
4. Creates the order.
5. Initiates payment.
6. Returns an order identifier and status.

The client handles presentation, but the server enforces the business rules. This protects the system from modified or malicious clients.

## 13. Design Guidelines

- Never trust client-supplied identity, permissions, prices, or calculated totals.
- Keep network APIs explicit and version-compatible.
- Set timeouts on every remote call.
- Retry only operations that are safe or made idempotent.
- Prefer stateless application instances for straightforward horizontal scaling.
- Store durable state in systems designed for persistence.
- Use asynchronous processing when the caller does not need immediate completion.
- Monitor latency, errors, traffic, and saturation at every important boundary.
- Design for partial failure, not only complete system failure.

## 14. Common Misconceptions

### "A server means one machine"

A server is a role. One service can run on many machines, containers, or processes.

### "The client is always a browser"

Any component that initiates a request is a client, including another server.

### "Client validation is enough"

Client validation improves user experience but can be bypassed. The server must enforce all security and business constraints.

### "More tiers always improve architecture"

Each tier must solve a real problem. Unnecessary network boundaries add latency, cost, and failure modes.

## 15. Interview-Ready Summary

Client-server architecture separates the requester from the provider of shared data or capabilities. It enables centralized business logic, security, storage, and multi-user access. A basic system evolves from one server to separate tiers, multiple stateless application instances, caches, replicas, and asynchronous workers. The main trade-off is that remote communication introduces latency, partial failures, compatibility concerns, and operational complexity.

## 16. Popular Interview Questions

### 1. What is client-server architecture?

Expected answer: A distributed model where a client initiates requests and a server processes those requests and returns responses or provides services.

### 2. Can a server also be a client?

Expected answer: Yes. An order service is a server to the mobile app but acts as a client when it calls payment or inventory services.

### 3. What is the difference between two-tier and three-tier architecture?

Expected answer: Two-tier commonly connects the client directly to a server or database. Three-tier separates presentation, application logic, and data storage, allowing stronger isolation and independent scaling.

### 4. What is a thin client versus a thick client?

Expected answer: A thin client delegates most computation to the server; a thick client performs substantial computation or local storage. Neither changes the requirement for server-side security validation.

### 5. Why are stateless servers easier to scale?

Expected answer: Any instance can process any request, so a load balancer can distribute traffic freely and failed instances can be replaced without losing local client state.

### 6. What happens when a single server receives too much traffic?

Expected answer: It may become saturated in CPU, memory, connections, disk, or network. Common next steps are optimization, vertical scaling, and horizontal scaling behind a load balancer.

### 7. Why should a client not connect directly to a production database?

Expected answer: It exposes credentials and schema, bypasses centralized authorization and validation, tightly couples clients to storage, and makes evolution and traffic control difficult.

### 8. When should communication be asynchronous?

Expected answer: When work is slow, bursty, retryable, or does not require an immediate result. The design must then handle status tracking, duplicates, retries, and failures.

### 9. What failures must be considered in a client-server system?

Expected answer: DNS failure, connection failure, timeout, server crash, dependency failure, duplicate request, partial completion, overloaded server, and incompatible versions.

### 10. How would you evolve a single-server application?

Expected answer: Measure the bottleneck, separate application and data tiers, optimize, introduce a load balancer and multiple stateless instances, then add caching, database scaling, and asynchronous processing as required.
