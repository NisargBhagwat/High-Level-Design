# Stateless vs Stateful Services

## 1. Why State Matters

**State** is information that must be remembered across operations.

Examples:

- User session
- Shopping cart
- Account balance
- Chat history
- Current game position
- Database records
- Job progress
- WebSocket connection ownership

The important design question is not whether a system has state. Almost every useful system does. The question is **where the state lives, how long it lives, and which component owns it**.

## 2. Stateless Service

A stateless service does not depend on client-specific conversational state stored only in its local process between requests.

Every request contains the required context or the service reads required state from shared external systems.

```mermaid
flowchart LR
    C["Client with credentials/request data"] --> LB["Load balancer"]
    LB --> A1["Stateless instance 1"]
    LB --> A2["Stateless instance 2"]
    A1 --> D[("Shared database/cache")]
    A2 --> D
```

The next request can go to either instance.

## 3. Stateful Service

A stateful service keeps information that influences future operations and is tied to that service instance or an explicitly coordinated set of replicas.

```mermaid
flowchart LR
    C["Client"] --> S["Stateful service instance"]
    S --> L[("Local or owned state")]
```

Examples:

- A database node owning a data partition
- A WebSocket gateway holding live connections
- A game server holding an active match
- A stream processor maintaining windowed aggregates
- An application server storing user sessions only in memory

Stateful does not mean poorly designed. Databases must be stateful. The design simply requires stronger placement, replication, recovery, and lifecycle rules.

## 4. The Problem with Local Session State

Consider one application server storing login sessions in memory:

```text
session abc -> user 42
```

This works until the application scales to multiple instances:

```mermaid
flowchart LR
    C["Client"] --> LB["Load balancer"]
    LB --> A1["Instance 1: has session abc"]
    LB --> A2["Instance 2: does not have session abc"]
```

If the next request goes to instance 2, the user appears logged out. If instance 1 crashes, the session disappears.

This is the core reason stateless request-processing instances are preferred for ordinary horizontally scaled APIs.

## 5. Solution 1: Sticky Sessions

The load balancer routes one client to the same application instance.

### Advantages

- Minimal application change
- Local session access is fast
- Useful as a temporary migration strategy

### Problems introduced

- Instance failure still loses local state.
- Traffic can become uneven.
- Scaling in and deployments disrupt affinity.
- Users with heavy workloads overload particular instances.
- Multi-region failover remains difficult.

Sticky sessions route around the state-placement issue but do not make the state durable or highly available.

## 6. Solution 2: Shared Session Store

Move session state to a distributed cache or database.

```mermaid
flowchart LR
    C["Client with session ID"] --> LB["Load balancer"]
    LB --> A1["App instance 1"]
    LB --> A2["App instance 2"]
    A1 --> R[("Shared session store")]
    A2 --> R
```

Now any application instance can handle the request.

Advantages:

- Application instances are replaceable.
- Session revocation and server-side expiry are possible.
- Horizontal scaling and deployment are easier.

New problems:

- The session store becomes a latency-sensitive dependency.
- It must be highly available and capacity planned.
- Store failure can affect all authenticated requests.
- Expiry, serialization, and cleanup must be defined.

Redis or a managed distributed cache such as Amazon ElastiCache can be an implementation example, but the architecture is vendor-neutral.

## 7. Solution 3: Self-Contained Tokens

A signed token can carry selected claims required by the server:

```text
user ID, tenant ID, token expiry, token ID
```

The server verifies the token without reading session state for every request.

Advantages:

- Reduced session-store reads
- Easy distribution across instances
- Useful for short-lived authorization credentials

New problems:

- Immediate revocation is harder.
- Claims can become stale.
- Token size is sent repeatedly.
- Sensitive data should not be exposed in readable token payloads.
- Role or permission changes may not take effect until token expiry unless another check exists.

A common design uses short-lived access tokens plus a server-managed refresh session. Token choice does not remove application data state.

## 8. Stateless Does Not Mean No Database

A service can be stateless while reading and writing a database.

```text
Request -> any API instance -> shared database
```

The API instance does not rely on its own previous memory. The database is stateful and owns durable records.

This separation is one of the most important system design ideas:

- Stateless compute can be created, removed, and replaced freely.
- Stateful storage requires deliberate replication, backup, failover, and consistency.

## 9. Types of State

### Durable business state

Must survive process and machine failures.

Examples: orders, payments, account balances, messages.

Store in a durable database or storage system with the required consistency and backup strategy.

### Session state

Tracks a user interaction across requests.

Examples: login session, checkout workflow, temporary preferences.

May use a database, distributed cache, or token depending on revocation and durability needs.

### Ephemeral connection state

Valid only while a connection or process is active.

Examples: WebSocket object, TCP connection, current subscriptions.

This necessarily exists in a gateway process, but important data should be recoverable after reconnect.

### Cached state

A replaceable copy derived from an authoritative source.

Loss should affect performance, not correctness or durability.

### Workflow state

Tracks a long-running process across steps.

Examples: order fulfillment, document conversion, payment settlement.

Persist it durably so workers can resume after failure.

### Configuration state

Feature flags, routing rules, and service configuration must be distributed consistently enough and versioned safely.

## 10. Stateful Components Are Unavoidable

Examples of inherently stateful systems:

- Databases
- Message brokers retaining messages and offsets
- Object stores
- Distributed caches
- Search indexes
- Stateful stream processors

The goal is not to eliminate state. It is to isolate it in components designed to manage it and keep general compute replaceable where possible.

## 11. Scaling Stateless Services

Stateless services can usually be scaled by adding instances behind a load balancer.

Requirements:

- Instances run the same compatible application version.
- Configuration is externally supplied.
- Durable output is stored externally.
- Requests are idempotent where retries can occur.
- Local caches are treated as replaceable and possibly inconsistent.
- Instances pass readiness checks before receiving traffic.
- Shutdown drains requests and connections.

Autoscaling works well because an instance has little unique local state to migrate.

## 12. Scaling Stateful Services

Stateful scaling must address placement and ownership.

### Replication

Maintain copies so a node failure does not lose data or stop service. Replication introduces lag, consistency choices, failover, and split-brain risks.

### Partitioning or sharding

Divide state by key so multiple nodes own different subsets. This adds routing, rebalancing, hotspots, and cross-partition operation complexity.

### Leader-follower

One node may coordinate writes while followers replicate and possibly serve reads. Failover requires leader election and protection from multiple leaders.

### Quorum

Reads or writes may contact enough replicas to achieve a selected consistency and availability trade-off.

### Durable logs and snapshots

State can be rebuilt from a snapshot plus subsequent log entries. Recovery time and data-loss behavior must be defined.

## 13. Stateful Failover Is More Complex

A stateless instance can usually be terminated and replaced. A stateful node may contain the latest data or own a partition.

Before another node takes ownership, the system may need to determine:

- Which copy is latest?
- Did the previous leader really stop accepting writes?
- Were acknowledged writes replicated?
- How are incomplete operations recovered?
- How is stale ownership prevented?

Fencing tokens, leases, consensus, write-ahead logs, and quorum rules are common mechanisms. The exact choice belongs to the stateful system's design.

## 14. Stateful Connections

Even a stateless application may use stateful network connections:

- WebSocket
- gRPC stream
- Database connection
- Long-lived SSE response

The connection itself is attached to one process. Scale and deployment therefore require:

- Connection-aware load balancing
- Heartbeats
- Graceful draining
- Reconnection
- Resubscription
- Recovery from a durable cursor

The service can still keep business state external while owning temporary connection state locally.

## 15. Local Caches and Statelessness

An application instance may maintain a local in-memory cache and still be operationally treated as stateless if:

- The cache is derived and replaceable.
- Correctness does not depend on one unique copy.
- Losing the cache only affects performance.
- Staleness is acceptable within defined bounds.

Local caches can differ between instances. If immediate cross-instance coherence is required, the data is no longer merely an optional local optimization.

## 16. File Upload Mistake

Suppose an API instance stores uploaded files on its local disk.

Problems:

- A later request may reach another instance.
- Instance replacement loses the file.
- Scaling and deployment become difficult.

Better design:

- Store durable files in shared object or file storage.
- Store metadata in a database.
- Keep application instances replaceable.

Temporary local files are acceptable during processing if failure and cleanup behavior are designed.

## 17. Stateful Workflow Example

An order workflow moves through:

```text
CREATED -> INVENTORY_RESERVED -> PAID -> CONFIRMED
```

Keeping the current step only in worker memory is unsafe. A crash loses progress and can repeat side effects.

Persist workflow state and idempotency identifiers. A replacement worker reads the state and resumes or compensates safely.

The worker process can be stateless even though the business workflow is stateful.

## 18. Advantages of Stateless Services

- Easy horizontal scaling
- Simple load balancing
- Fast instance replacement
- Easier rolling deployments
- Straightforward autoscaling
- Failure of one instance loses little unique information
- Better fit for immutable infrastructure

## 19. Disadvantages of Stateless Services

- Every request must provide or load required context.
- Shared databases or caches may receive more traffic.
- Repeated authentication and state lookup add overhead.
- Self-contained tokens can become stale or hard to revoke.
- Moving all state to one central store can create a bottleneck.
- Some interactive workflows feel unnatural without stored conversation state.

Statelessness simplifies the compute tier but moves responsibility to shared state systems and request contracts.

## 20. Advantages of Stateful Services

- Fast local access to owned state
- Natural model for databases, streams, sessions, and live interactions
- Can preserve locality and ordering
- Avoids repeatedly loading large working state
- Useful for long-lived computations or partitions

## 21. Disadvantages of Stateful Services

- Harder load balancing and rescheduling
- Recovery requires state transfer or reconstruction
- Scaling needs partitioning and rebalancing
- Failover risks stale or conflicting ownership
- Deployment and maintenance require draining or migration
- Replication and backup are required for important state
- Hot partitions can overload one owner

## 22. Choosing Where State Lives

Ask:

1. Must the state survive process, machine, zone, or regional failure?
2. How quickly must it be read or updated?
3. How consistent must it be?
4. Who owns writes?
5. Can it be reconstructed?
6. How large is it?
7. How long does it live?
8. Does it need immediate revocation or expiry?
9. Must operations be ordered?
10. How will it move when capacity changes?

Use the answers to choose a database, cache, object store, broker, token, local memory, or combination.

## 23. Real-World Example: Shopping Cart

### Local-memory cart

Fast and simple on one server, but lost on crash and unavailable on another instance.

### Sticky-session cart

Routes the user back to one server, but still fails when that server is replaced and can create imbalance.

### Shared-cache cart

Any instance can access it. Fast and suitable for temporary data, but cache availability and eviction behavior must match the business requirement.

### Durable-database cart

Survives longer failures and supports multi-device access, at higher storage latency and cost.

### Hybrid cart

Use a cache for fast access with durable persistence according to business value. The write and recovery semantics must be explicit to avoid losing recently acknowledged changes.

The correct choice depends on whether losing a cart is acceptable and how long carts must survive.

## 24. Design Guidelines

- Keep ordinary request-processing instances stateless where practical.
- Identify all durable, session, cache, connection, and workflow state explicitly.
- Store durable business state outside replaceable compute instances.
- Use sticky sessions only with a clear reason and failure plan.
- Treat caches as disposable unless configured and designed otherwise.
- Make stateful ownership explicit.
- Replicate and back up state according to availability and durability needs.
- Plan partitioning and rebalancing before state exceeds one node.
- Use idempotency for retryable state transitions.
- Provide reconnect and replay for long-lived connections.
- Test node loss, stale ownership, restore, and scale-in.

## 25. Common Mistakes and Misconceptions

### "Stateless means the application has no data"

It means a service instance does not depend on unique local conversational state. Data can live in external stateful systems.

### "JWT makes the whole architecture stateless"

It may remove a per-request session lookup, but users, permissions, revocation, refresh sessions, and business data remain stateful concerns.

### "Sticky sessions provide high availability"

They preserve affinity while an instance is healthy. They do not preserve local state after failure.

### "Stateful services cannot scale horizontally"

They can through replication and partitioning, but scaling is more complex than adding interchangeable stateless instances.

### "Local cache makes a service stateful"

Not necessarily. A replaceable cache that is not required for correctness can remain an implementation optimization.

### "A distributed cache is automatically durable"

Durability depends on configuration and architecture. Eviction, restart, replication, and persistence behavior must match the data's value.

## 26. Interview-Ready Summary

A stateless service does not rely on unique local client state between requests, so any instance can handle the next request. A stateful service owns information that affects future operations and therefore needs placement, replication, recovery, and lifecycle management. Stateless compute scales and deploys easily, while stateful systems such as databases are unavoidable for durable data. Good architecture externalizes durable state, treats local caches as replaceable, makes important writes idempotent, and designs stateful components explicitly for failover and rebalancing.

## 27. Popular Interview Questions

### 1. What is a stateless service?

Expected answer: A service whose instance does not depend on unique local conversational state between requests; required context comes from the request or shared external systems.

### 2. What is a stateful service?

Expected answer: A service that owns or retains state affecting future operations, such as a database partition, active game, stream aggregate, or local session.

### 3. Why are stateless services easier to scale?

Expected answer: Instances are interchangeable, so traffic can be distributed freely and instances can be added, removed, or replaced without moving unique client state.

### 4. Does stateless mean no database?

Expected answer: No. The API tier can be stateless while a database owns persistent state.

### 5. What problem do sticky sessions solve?

Expected answer: They route a client back to the instance containing local session state. They do not solve state loss, imbalance, failure recovery, or multi-region operation.

### 6. How do you remove sticky-session dependence?

Expected answer: Move session data to a shared store or use appropriate self-contained short-lived credentials, then make every instance able to process the request.

### 7. What are the trade-offs of a shared session store?

Expected answer: It enables interchangeable application instances and revocation but adds a latency-sensitive dependency that needs high availability, expiry, capacity planning, and security.

### 8. Does JWT make a service fully stateless?

Expected answer: It can reduce server-side access-session state, but business data, refresh/revocation needs, permissions, and other shared state still exist.

### 9. How do you scale a stateful service?

Expected answer: Replicate for availability, partition for capacity, define ownership, route by key, rebalance safely, and manage consistency, failover, backups, and hotspots.

### 10. How do you deploy a service with long-lived stateful connections?

Expected answer: Stop new connections, drain existing connections, close with a reconnect strategy, and let clients reauthenticate, resubscribe, and recover from a durable cursor.

### 11. Is a local in-memory cache state?

Expected answer: Yes technically, but the service can still be operationally stateless if that cache is replaceable and correctness does not depend on one unique copy.

### 12. Where should shopping-cart state be stored?

Expected answer: It depends on durability, latency, multi-device access, and loss tolerance. Commonly a shared cache, database, or hybrid, never only one replaceable API instance for an important cart.

### 13. What is split brain in a stateful system?

Expected answer: Multiple nodes incorrectly believe they own the same writable state, risking conflicting updates. Consensus, quorum, leases, and fencing help prevent it.

### 14. What state should survive a process crash?

Expected answer: Durable business and workflow state according to the contract. Ephemeral connection objects may be lost, but clients must reconnect and recover important information.

### 15. How would you identify hidden state in a service?

Expected answer: Inspect local sessions, files, caches, scheduled jobs, locks, connection ownership, in-memory workflows, generated IDs, and assumptions that a future request returns to the same instance.
