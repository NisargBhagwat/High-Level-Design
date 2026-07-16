# Service Discovery

## 1. What Service Discovery Is

**Service discovery** is the process by which a client finds healthy network endpoints for a logical service.

The client asks for a service name:

```text
inventory-service
```

The discovery system provides one or more endpoints:

```text
10.0.4.21:8080
10.0.5.17:8080
10.0.6.33:8080
```

Service discovery separates a stable logical identity from changing instance addresses.

## 2. The Problem Before Service Discovery

In a small system, a service address can be stored in configuration:

```text
INVENTORY_URL=http://10.0.4.21:8080
```

This fails in dynamic environments:

- Instances are created and removed.
- Failed instances are replaced with new addresses.
- Autoscaling changes instance count.
- Deployments run old and new versions simultaneously.
- Services move across machines or zones.
- Manual configuration becomes slow and error-prone.
- Clients continue calling dead endpoints.

Service discovery maintains a dynamic mapping from logical service to usable instances.

## 3. Basic Architecture

```mermaid
flowchart LR
    S1["Inventory instance 1"] -->|Register/heartbeat| R["Service registry"]
    S2["Inventory instance 2"] -->|Register/heartbeat| R
    S3["Inventory instance 3"] -->|Register/heartbeat| R
    C["Order service"] -->|Discover inventory-service| R
    R -->|Healthy endpoints| C
    C -->|Request| S2
```

The system has three main roles:

- **Service instance:** provides the capability.
- **Registry or discovery control plane:** tracks service endpoints and metadata.
- **Client or routing proxy:** selects an endpoint and makes the request.

## 4. Service Identity vs Instance Identity

### Service identity

The stable logical capability:

```text
inventory-service
```

### Instance identity

One running copy:

```text
inventory-instance-7 at 10.0.5.17:8080
```

Clients should depend on service identity, not instance identity. Instances are replaceable and may have short lifetimes.

The registry may also record:

- Protocol and port
- Version
- Zone and region
- Health status
- Deployment environment
- Weight
- Capabilities
- Workload identity

Metadata must be bounded and governed so clients do not become coupled to arbitrary labels.

## 5. Registration

Before clients can discover a service, instances must be registered.

### Self-registration

The application instance registers itself and sends heartbeats.

```text
Instance starts -> register -> heartbeat -> deregister on shutdown
```

Advantages:

- Application knows its protocol and metadata.
- Works without an external orchestrator integration.

Disadvantages:

- Discovery logic enters every application.
- A crashed process cannot deregister itself.
- Language teams may implement behavior differently.

### Third-party registration

An orchestrator, deployment controller, agent, or health monitor registers instances.

Advantages:

- Applications remain simpler.
- Registration is standardized.
- Crash and lifecycle detection can be centralized.

Disadvantages:

- Controller integration becomes a dependency.
- The controller must understand readiness correctly.

## 6. Deregistration and Leases

Graceful shutdown can deregister before termination, but crashes cannot.

Registries therefore use:

- Heartbeats
- Time-limited leases
- TTL records
- External health checks
- Orchestrator lifecycle events

If renewal stops, the endpoint expires.

```text
Register with 30-second lease
Renew every 10 seconds
No renewal within policy -> remove or mark unhealthy
```

Trade-off:

- Short expiry removes failed instances faster but increases control-plane traffic and false removals during temporary network issues.
- Long expiry is stable but keeps dead endpoints discoverable longer.

## 7. Health: Liveness vs Readiness

### Liveness

Can the process make progress, or should it be restarted?

### Readiness

Should the instance receive new traffic now?

An instance can be alive but not ready while:

- Loading configuration
- Warming caches
- Applying local recovery
- Draining during deployment
- Temporarily overloaded

Discovery should normally publish ready endpoints, not merely running processes.

Avoid making readiness depend rigidly on every shared downstream service. If one shared database fails and every application marks itself unready, the routing layer can remove all capacity and complicate recovery.

## 8. Client-Side Discovery

The client queries the registry, receives endpoints, chooses one, and calls it directly.

```mermaid
sequenceDiagram
    participant C as Client service
    participant R as Registry
    participant S as Selected instance

    C->>R: Discover inventory-service
    R-->>C: Endpoints A, B, C
    C->>C: Choose B
    C->>S: Request
    S-->>C: Response
```

Advantages:

- No extra data-plane proxy hop
- Client can make request-aware choices
- Direct service-to-service communication

Disadvantages:

- Every client language needs discovery and load-balancing support.
- Clients must handle cache updates, health, retries, and endpoint ejection.
- Behavior can drift across libraries and versions.
- Registry details become client concerns.

## 9. Server-Side Discovery

The client calls a stable router, load balancer, gateway, or proxy. That component discovers and selects an instance.

```mermaid
sequenceDiagram
    participant C as Client service
    participant P as Proxy/load balancer
    participant R as Registry
    participant S as Service instance

    C->>P: Request inventory-service
    P->>R: Obtain/refresh endpoints
    R-->>P: Endpoints A, B, C
    P->>S: Forward to selected instance
    S-->>P: Response
    P-->>C: Response
```

Advantages:

- Simple clients
- Centralized routing and health behavior
- Consistent policy across languages
- Proxy can perform request-level load balancing

Disadvantages:

- Additional network hop
- Proxy capacity and availability are critical
- Central policy can become a bottleneck
- The proxy may need protocol awareness

## 10. DNS-Based Discovery

A service name resolves through DNS:

```text
inventory.service.internal -> 10.0.4.21, 10.0.5.17, 10.0.6.33
```

Options include:

- `A`/`AAAA` records for addresses
- `SRV` records for host, port, priority, and weight
- Provider-specific alias records

Advantages:

- Universal client support
- Familiar operations
- Simple integration
- Built-in caching

Disadvantages:

- TTL creates stale endpoints.
- Many clients cache longer than expected.
- Basic DNS has limited health and metadata semantics.
- Long-lived connections reduce rebalance speed.
- Returning several addresses does not guarantee balanced requests.

DNS-based discovery works well when endpoint churn and health requirements fit cache behavior.

## 11. Registry/API-Based Discovery

Clients or proxies query a dedicated registry API or watch for changes.

Advantages:

- Rich metadata
- Fast endpoint updates
- Health and version information
- Streaming/watch APIs can push changes

Disadvantages:

- Specialized client or proxy integration

- Registry availability becomes critical.
- Watch streams and cache synchronization add complexity.
- Rich metadata can encourage tight coupling.

Common registry concepts appear in systems such as Consul, etcd-based platforms, ZooKeeper-based systems, and orchestration control planes. Product choice depends on the larger platform; do not introduce several registries for the same environment without a strong reason.

## 12. Service Mesh Discovery

In a service mesh, a local or node-level proxy often receives endpoint information from a control plane.

```mermaid
flowchart LR
    A["Service A"] --> PA["Local proxy"]
    PA --> PB["Service B proxy"]
    PB --> B["Service B"]
    CP["Mesh control plane"] -. endpoint/config updates .-> PA
    CP -. endpoint/config updates .-> PB
```

The application calls a local endpoint or logical name. The proxy handles discovery, load balancing, mTLS, retries, and telemetry.

Benefits:

- Consistent behavior across languages
- Central policy with local data-plane decisions
- Workload identity and encryption integration

Costs:

- More infrastructure and resource use
- Complex control plane
- Proxy debugging and version management
- Risk of applying retries or policy invisibly

Use a mesh when the scale and policy needs justify it, not merely to avoid a small shared client library.

## 13. Control Plane vs Data Plane

### Control plane

Maintains desired configuration, registrations, health, and endpoint distribution.

### Data plane

Handles actual application requests using a locally available endpoint view.

```text
Control plane temporarily unavailable
Data plane can often continue using last-known endpoints
```

This separation improves availability. Clients or proxies should not synchronously query the registry for every request.

The cached view must have a freshness and safety policy so dead endpoints do not remain forever.

## 14. Pull vs Push/Watch Updates

### Pull

Clients periodically query for endpoint lists.

Advantages:

- Simple
- Naturally recovers from missed updates

Disadvantages:

- Update delay
- Repeated control-plane traffic

### Push or watch

Clients maintain a stream or subscription for endpoint changes.

Advantages:

- Fast updates
- Lower repeated polling

Disadvantages:

- Connection lifecycle and backpressure
- Missed update and resynchronization handling
- Reconnect storms

A robust watch protocol includes versions, snapshots, and resync after disconnect rather than assuming every incremental event is received exactly once.

## 15. Endpoint Caching

Clients and proxies cache discovered endpoints to avoid a control-plane call per request.

Benefits:

- Lower latency
- Lower registry load
- Continued data-plane operation during registry outage

Problems:

- Stale failed endpoints
- Delayed scale-out visibility
- Removed instances receive traffic during drain
- Configuration versions differ temporarily

Use versioned endpoint snapshots, bounded staleness, passive failure ejection, active health, and graceful drain periods.

## 16. Load Balancing After Discovery

Discovery answers "which instances exist?" Load balancing answers "which instance should handle this request?"

Common strategies:

- Round robin
- Weighted routing
- Least outstanding requests
- Random or power of two choices
- Consistent hash
- Zone-aware routing
- Latency-aware selection

Health and load change faster than registry membership. Clients or proxies often combine the registry's endpoint list with local observations such as failures and latency.

Avoid permanent ejection based on one transient error. Use bounded outlier detection and allow recovery probes.

## 17. Zone-Aware Discovery

Prefer local-zone instances to reduce latency and cross-zone traffic while retaining fallback to other zones.

```mermaid
flowchart TD
    C["Client in zone A"] --> A1["Service instance in zone A"]
    C -. fallback .-> B1["Service instance in zone B"]
```

Trade-off:

- Strict locality can overload a small zone or cause an outage when local capacity fails.
- Fully random cross-zone routing increases latency and network cost.

Use locality preference with spillover and enough capacity for failure scenarios.

## 18. Version-Aware and Canary Discovery

Endpoint metadata can distinguish versions:

```text
inventory v1: 90% weight
inventory v2: 10% weight
```

This supports canaries and gradual migrations.

Risks:

- Clients may depend on version labels directly.
- Sessions and writes can cross incompatible versions.
- Rollback may be difficult after data-schema changes.
- Weight by request count may not equal weight by user or cost.

Traffic routing must be combined with backward-compatible APIs and data changes.

## 19. Health Information Challenges

Health is contextual:

- A service may handle reads but not writes.
- One dependency may fail only in one zone.
- One tenant may trigger a bad code path.
- A node can be healthy but overloaded.
- A global registry may see health later than a local client.

Use layers:

- Registry membership and readiness
- Active proxy health checks
- Passive local error observation
- Circuit breaking and concurrency limits
- Application-level degraded responses

No single boolean health flag describes every route perfectly.

## 20. Registry Consistency Trade-Off

During a network partition, a registry must balance:

- Returning the latest membership
- Remaining available to clients
- Avoiding contradictory ownership

Stale endpoint data is often tolerable if clients use short connection timeouts and local health ejection. Incorrect leader or singleton ownership may require stronger consistency.

Separate ordinary endpoint discovery from coordination tasks such as leader election. A registry designed for one may not provide every guarantee needed for the other.

## 21. Registry Availability

The registry must be replicated and deployed across failure domains. However, a healthy data plane should not stop immediately when the registry is unavailable.

Design principles:

- Cache last-known-good endpoints.
- Avoid synchronous registry lookup per request.
- Bound how long stale data is trusted.
- Continue local health evaluation.
- Reconnect watches with backoff and jitter.
- Use quorum or leader behavior appropriate to registry consistency.
- Monitor control-plane freshness.

The registry outage may prevent discovering new instances while existing calls continue.

## 22. Bootstrap Problem

How does a service find the discovery system itself?

Common answers:

- Stable DNS name
- Well-known local agent address
- Static small list of registry endpoints
- Platform-provided configuration
- Local proxy socket

Bootstrap dependencies should be few, stable, redundant, and easy to recover. Avoid circular discovery in which the registry needs itself to be discovered.

## 23. Multi-Region Discovery

A global service may have endpoints in several regions.

Questions:

- Should clients call only their local region?
- When may they fail over remotely?
- Is data available and consistent in the destination region?
- How is regional health detected?
- Does failover overload the surviving region?
- Are there residency constraints?

```mermaid
flowchart LR
    C["Client"] --> G["Global/regional discovery"]
    G --> R1["Region A service"]
    G --> R2["Region B service"]
```

Finding a remote service endpoint is only the network part of disaster recovery. Data, capacity, credentials, and dependencies must also be ready.

## 24. Security

### Registry access control

Only authorized workloads should register, modify, or read sensitive service records.

### Registration authenticity

Prevent an attacker from registering a malicious endpoint under a trusted service name.

### Workload identity

Discovery tells a client where to connect; TLS or mTLS verifies what it connected to.

### Metadata sensitivity

Registry data can reveal internal topology, versions, and ports. Restrict visibility and logs.

### Least privilege

A client should discover only services it is allowed to call where practical, but discovery filtering does not replace service authorization.

### Protected updates

Sign or authenticate control-plane communication and rotate credentials automatically.

## 25. Observability

Monitor:

- Registered and ready instance count
- Registration and deregistration rate
- Lease renewal failures
- Endpoint age and config version
- Registry query/watch latency and errors
- Watch disconnect/reconnect rate
- Stale endpoint use
- Connection failures by endpoint
- Endpoint ejection and recovery
- Load distribution and zone spillover
- Registry quorum/leader health where applicable
- Time from instance readiness to discoverability
- Time from failure to traffic removal

Discovery is working only if clients receive usable endpoints in time, not merely if the registry process is running.

## 26. Common Failure Scenarios

### Dead endpoint remains registered

Cause: missed deregistration or long TTL. Mitigate with leases, health checks, passive ejection, and short connection timeout.

### Healthy endpoint disappears

Cause: heartbeat interruption or overloaded registry. Avoid overly aggressive expiry and provide graceful local fallback.

### Registry unavailable

Use cached endpoint snapshots while reconnecting with backoff. New scale-out capacity may not become visible.

### Stale client cache

Use versioned updates, bounded TTL, connection failure ejection, and periodic full resync.

### Bad registration poisons traffic

Authenticate registration, validate metadata, restrict service-name ownership, and deploy changes gradually.

### Mass restart creates storm

Stagger registration and watch reconnect using jitter, admission controls, and sufficient control-plane capacity.

### Locality overload

Local-zone preference concentrates traffic after capacity loss. Spill over to healthy zones and scale with failure headroom.

## 27. Real-World Example: Order Calls Inventory

```mermaid
sequenceDiagram
    participant O as Order service
    participant P as Local discovery proxy
    participant C as Discovery control plane
    participant I as Inventory instance

    C-->>P: Versioned endpoint snapshot
    O->>P: Reserve inventory
    P->>I: mTLS request with deadline
    I-->>P: Reservation result
    P-->>O: Result
```

Behavior:

- Inventory instances become discoverable only after readiness.
- The proxy keeps a local endpoint cache.
- Local-zone instances are preferred with cross-zone fallback.
- Failed endpoints are temporarily ejected.
- mTLS verifies service identity.
- The inventory operation is idempotent because proxy/client retries can occur.

Amazon Cloud Map is one implementation example of managed service naming/discovery. Platform DNS, Consul, service meshes, and orchestration systems are other implementations of the same architectural role.

## 28. Advantages

- Stable logical names for dynamic instances
- Supports autoscaling and replacement
- Removes hard-coded addresses
- Enables health-aware routing
- Supports locality, versions, and gradual rollout
- Decouples deployment topology from clients
- Can centralize service metadata and ownership

## 29. Disadvantages and New Problems

- Registry/control plane becomes critical infrastructure
- Stale endpoint caches create transient failures
- Health is difficult to represent accurately
- Client-side integration can drift across languages
- Server-side proxies add latency and resources
- Registration security is essential
- Rich metadata can tightly couple clients to deployment details
- Multi-region discovery does not solve data failover

## 30. When Service Discovery Is Needed

Strong fit:

- Dynamic service instances
- Autoscaled or orchestrated workloads
- Microservices with changing addresses
- Multi-zone routing and failover
- Internal workload identity and routing platforms

May be unnecessary:

- One stable service behind a fixed load balancer name
- Small systems with static configuration and rare changes
- External public APIs already exposed through stable DNS/gateway endpoints

Use the platform's existing discovery mechanism before building a custom registry.

## 31. Design Guidelines

- Depend on logical service identity, not instance addresses.
- Publish only ready instances.
- Use leases or external lifecycle management for crash cleanup.
- Cache endpoint snapshots; never query the registry per request.
- Version updates and support full resynchronization.
- Combine discovery with local health and bounded outlier ejection.
- Prefer local instances with controlled spillover.
- Protect registration and registry reads with identity and authorization.
- Verify the destination with TLS/mTLS; discovery alone is not identity proof.
- Reconnect watches with exponential backoff and jitter.
- Keep bootstrap dependencies stable and redundant.
- Make calls idempotent where endpoint retry can duplicate effects.
- Measure failure-to-removal and readiness-to-discovery time.

## 32. Common Misconceptions

### "Service discovery and load balancing are the same"

Discovery finds candidate endpoints. Load balancing selects one for a request or connection.

### "DNS always provides instant discovery changes"

TTL and client caches delay changes, and long-lived connections can continue using old endpoints.

### "A registered endpoint is healthy"

Registration means it is known. Readiness, active checks, and local error observation determine usability.

### "The client should query the registry for every call"

This adds latency and turns a control-plane issue into an immediate data-plane outage. Use local caches.

### "Discovery authenticates the server"

It supplies an address. TLS or mTLS verifies service identity.

### "Global discovery completes multi-region DR"

The destination also needs compatible data, capacity, credentials, dependencies, and recovery behavior.

## 33. Interview-Ready Summary

Service discovery maps a stable logical service name to dynamic healthy endpoints. Instances register directly or through an orchestrator and are removed through graceful deregistration, health checks, or expiring leases. In client-side discovery, the caller selects an endpoint; in server-side discovery, a proxy or load balancer selects it. DNS is simple but cache-bound, while registry APIs and service meshes provide richer, faster updates at greater complexity. Clients should use local versioned endpoint caches, continue through control-plane outages, verify service identity with TLS, and handle stale endpoints through deadlines, health ejection, and idempotent retries.

## 34. Popular Interview Questions

### 1. What is service discovery?

Expected answer: The mechanism that maps a logical service identity to currently usable network endpoints in a dynamic environment.

### 2. Why not hard-code service IP addresses?

Expected answer: Instances fail, scale, move, and receive new addresses. Hard-coded clients become stale and require manual redeployment.

### 3. Client-side vs server-side discovery?

Expected answer: Client-side discovery gives endpoint selection to each caller; server-side discovery puts it in a proxy/load balancer, simplifying clients but adding a hop and shared infrastructure.

### 4. How does DNS-based discovery work?

Expected answer: A logical service name resolves to one or more addresses or SRV records. It is simple and universal but affected by TTL, cache behavior, and limited health metadata.

### 5. How do instances register and deregister?

Expected answer: Self-registration or orchestrator/agent registration; graceful deregistration plus leases, heartbeats, TTLs, or health checks for crash cleanup.

### 6. What is the difference between liveness and readiness?

Expected answer: Liveness asks whether a process should be restarted; readiness asks whether it should receive new traffic.

### 7. What happens if the service registry fails?

Expected answer: Data-plane clients/proxies should continue using bounded last-known endpoint caches and local health while reconnecting. New instances and changes may be delayed.

### 8. Why not query the registry on every request?

Expected answer: It adds latency and load and makes registry outage immediately stop all traffic. Cache versioned endpoint snapshots locally.

### 9. How do you handle stale endpoints?

Expected answer: Short connection deadlines, passive failure ejection, active health checks, bounded cache staleness, versioned updates, and periodic full resync.

### 10. Service discovery vs load balancing?

Expected answer: Discovery returns candidates; load balancing chooses one and may use local load, latency, health, or locality information.

### 11. How does service discovery work in a service mesh?

Expected answer: A control plane distributes endpoint/config snapshots to local proxies, which perform data-plane routing, health, mTLS, and load balancing.

### 12. How do you secure a service registry?

Expected answer: Strong workload identity, authenticated registration, service-name ownership, access controls, protected control-plane traffic, restricted metadata, and audit.

### 13. How do you implement zone-aware discovery?

Expected answer: Prefer same-zone healthy endpoints for latency/cost, then spill over to other zones when local capacity or health is insufficient.

### 14. What is the bootstrap problem?

Expected answer: Clients need a stable way to locate the discovery system itself, such as DNS, a local agent, or a small static redundant endpoint list.

### 15. How does discovery support canary deployments?

Expected answer: Publish version/weight metadata or configure routing subsets, while maintaining API and data compatibility and monitoring the selected cohort.

### 16. Does service discovery guarantee a request will succeed?

Expected answer: No. Health changes after discovery, networks fail, and services overload. Calls still need timeouts, safe retries, circuit breaking, and idempotency.
