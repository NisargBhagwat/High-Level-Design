# Service Discovery in Microservices

## 1. What Service Discovery Is

Service discovery lets a caller find healthy network locations for a logical service whose instances can start, stop, fail, move, or scale.

The caller should depend on a stable logical name:

~~~text
inventory-service
~~~

not a manually maintained instance address:

~~~text
10.20.4.17:8080
~~~

Discovery maps the stable identity to one or more current endpoints.

## 2. The Problem Before Discovery

On one server, modules call each other in process. With a few fixed servers, operators may configure addresses manually.

At microservice scale:

- Autoscaling creates and removes instances.
- Containers and virtual machines receive changing addresses.
- Failed instances must stop receiving traffic.
- Deployments temporarily run old and new versions.
- Instances exist across zones or regions.
- Manual configuration becomes slow and error-prone.

Hard-coded addresses create stale routes, failed calls, configuration drift, and deployment coordination.

## 3. Core Model

~~~mermaid
flowchart LR
    I1["Inventory instance A"] -->|"register / health"| R[("Service registry")]
    I2["Inventory instance B"] -->|"register / health"| R
    C["Order service"] -->|"resolve inventory-service"| R
    R -->|"healthy endpoints"| C
    C -->|"request"| I1
~~~

The model contains:

- **Service identity:** stable logical name.
- **Instance endpoint:** IP/host, port, protocol, and optional metadata.
- **Registry:** current mapping from service to instances.
- **Registration:** how instances enter and leave the mapping.
- **Health:** whether an endpoint should receive traffic.
- **Resolver/load balancer:** selects an endpoint for a request.

Discovery finds an endpoint. It does not prove that the caller is authorized to use it.

## 4. Registration Models

### Self-registration

Each instance registers itself, renews a lease, and deregisters during graceful shutdown.

**Advantages**

- Application can publish domain-specific metadata.
- Works without an orchestrator-specific adapter.

**Disadvantages**

- Every service needs registry client logic.
- Failed processes cannot deregister themselves.
- Registration behavior can differ between teams.

### Third-party registration

An orchestrator, scheduler, load balancer, or registrar watches workloads and updates discovery.

**Advantages**

- Application code remains infrastructure-neutral.
- Central lifecycle and health behavior.
- A crashed process can still be removed.

**Disadvantages**

- Depends on control-plane integration.
- Incorrect orchestration state can affect many services.

Container platforms generally favor third-party registration.

## 5. Discovery Models

### Client-side discovery

The caller resolves the service and chooses an instance.

~~~text
caller -> registry/DNS -> choose instance -> service
~~~

**Pros:** one less proxy hop, client can use locality or custom balancing.  
**Cons:** every language needs compatible discovery, balancing, health, and retry logic.

### Server-side discovery

The caller sends to a stable proxy, virtual IP, gateway, or load balancer. Infrastructure resolves the backend.

~~~text
caller -> stable proxy/load balancer -> selected instance
~~~

**Pros:** simple clients and centralized routing policy.  
**Cons:** extra infrastructure/hop and a shared failure domain if poorly designed.

Service meshes often provide server-side behavior through local sidecars or node proxies while keeping the application call simple.

## 6. Common Discovery Mechanisms

### DNS

A service name resolves to one or more addresses.

- Familiar and broadly supported.
- Naturally cached.
- Record TTL, resolver behavior, and long-lived connections can delay changes.
- Basic DNS does not express all load, readiness, or routing policy.

### Service registry API

Clients or proxies query/watch a registry.

- Rich metadata and rapid updates.
- Requires availability, client integration, caching, and access control.

### Orchestrator-native discovery

The platform observes desired and actual workload state, publishes a stable service identity, and maintains endpoint sets.

- Lifecycle is integrated with deployment and scaling.
- Applications should still handle transient stale routes and connection failures.

### Load balancer or proxy

Clients use one stable address while the load balancer tracks registered healthy targets.

- Hides instance topology.
- Useful across networks and for simpler clients.
- Must be redundant and capacity planned.

These mechanisms can be combined. DNS may resolve a stable internal load balancer that routes to platform-managed endpoints.

## 7. Health Is Part of Discovery

An endpoint being alive is not enough.

- **Liveness:** should the process be restarted?
- **Readiness:** can it accept new traffic now?
- **Startup:** has slow initialization completed?
- **Dependency health:** is a dependency problem severe enough to stop new traffic?

A readiness check should test the service's ability to serve its core operation, but it should not recursively fail because every optional dependency is unavailable. Otherwise one dependency failure can remove an entire fleet and amplify an outage.

Health checks need:

- Timeout
- Frequency
- Success/failure threshold
- Expected response
- Protection from expensive work
- Metrics for state transitions

## 8. Leases, Heartbeats, and TTL

With lease-based registration:

1. An instance registers for a limited period.
2. It sends periodic heartbeats.
3. The registry expires the entry if renewal stops.

A short TTL removes failed endpoints quickly but creates more control-plane traffic and sensitivity to pauses. A long TTL reduces churn but sends traffic to dead endpoints longer.

The correct value is tied to:

- Failure-detection objective
- Health-check interval
- Retry and timeout budget
- Instance count
- Registry capacity
- Expected network interruptions

TTL is not an availability guarantee. Callers must still tolerate a selected endpoint failing.

## 9. Graceful Shutdown and Connection Draining

During deployment or scale-in:

1. Mark the instance not ready or deregister it.
2. Stop accepting new work.
3. Allow discovery and proxies time to converge.
4. Drain in-flight HTTP requests, streams, and queue work.
5. Close resources and terminate before the shutdown deadline.

Removing an instance and immediately killing it causes avoidable connection resets. The drain duration must account for propagation delays and the maximum permitted request duration.

Long-lived WebSocket or gRPC streams need an explicit reconnect/migration policy.

## 10. Caching and Stale Endpoints

Resolvers cache endpoints so registry failure does not stop every request and to avoid overwhelming the control plane.

Caching creates a trade-off:

| Choice | Benefit | Risk |
|---|---|---|
| Short cache | Faster topology updates | More registry/DNS load |
| Long cache | Lower lookup cost and better control-plane isolation | More stale endpoints |
| Watch/stream updates | Fast push-based change | Persistent connection and resync complexity |
| Last-known-good set | Continue during registry outage | May contain failed instances |

Callers should:

- Remove or temporarily penalize endpoints after connection failures.
- Refresh after stale or empty results.
- Use bounded retries against a different endpoint when safe.
- Keep last-known-good endpoints during a brief registry outage.
- Avoid a synchronized refresh storm.

DNS TTL alone may not determine freshness because operating systems, language runtimes, proxies, and connection pools also cache.

## 11. Load Balancing and Locality

Discovery returns candidates; load balancing selects one.

Common policies:

- Round robin
- Random or power of two choices
- Least outstanding requests
- Weighted routing
- Consistent hashing for affinity
- Zone-aware or locality-aware routing

Prefer same-zone traffic when it reduces latency and cross-zone cost, but preserve enough cross-zone capacity for failures. Locality must not create an isolated overloaded zone.

Instance metadata such as zone, version, or capabilities must be controlled. Arbitrary labels can create routing combinations that are impossible to reason about.

## 12. Deployments and Version Routing

During rolling deployment, discovery can return multiple compatible versions.

This means:

- Contracts must support version skew.
- A caller cannot assume every instance changed simultaneously.
- New instances enter traffic only after readiness succeeds.
- Old instances drain before termination.

Canary routing may use weighted target groups or version metadata, but discovery should not become a substitute for a governed release system.

## 13. Failure Modes

### Registry is unavailable

Use redundant registry/control-plane nodes, local caches, last-known-good endpoints, and avoid registry lookup on every request.

### Registry returns a dead endpoint

Use readiness, leases, client/proxy passive failure detection, bounded retry, and fast connect timeout.

### Healthy endpoint is overloaded

Health is binary and may miss saturation. Add load balancing, concurrency limits, load shedding, autoscaling, and saturation metrics.

### All endpoints disappear

Fail clearly, protect callers with timeout/breaker, and degrade optional features. Do not retry indefinitely.

### DNS changes but traffic remains

Inspect runtime DNS caching, proxy caches, connection pools, keep-alive, and long-lived streams.

### Discovery sends traffic across the wrong region

Define locality and failover policy explicitly; test regional isolation and recovery.

## 14. Security

Discovery information is sensitive infrastructure metadata.

- Authenticate registration and lookup clients.
- Authorize which identities can register each service name.
- Prevent one workload from impersonating another.
- Encrypt registry/control-plane traffic.
- Audit registration and policy changes.
- Use workload identity and mTLS or signed service credentials for actual calls.

Service discovery answers "where." Authentication and authorization answer "who" and "may it."

## 15. Control Plane vs Data Plane

The **control plane** stores desired/current endpoints and routing configuration. The **data plane** carries application requests.

A resilient design avoids putting a live control-plane lookup in every request:

~~~text
control plane temporarily down
        |
cached data plane continues routing
~~~

Control-plane consistency and data-plane availability may have different priorities. A short delay in endpoint updates can be preferable to stopping all service traffic.

## 16. Multi-Zone and Multi-Region Design

For zones:

- Register zone metadata.
- Prefer local ready instances.
- Keep cross-zone failover capacity.
- Prevent retries from multiplying traffic into the surviving zone.

For regions:

- Use regional registries/data planes when possible.
- Route clients to a region through a higher-level policy.
- Do not make every internal request depend on a global control plane.
- Define whether failover is automatic and whether service data is available there.

Finding an endpoint in another region does not make the application failover-ready; state, dependencies, credentials, and capacity must also be ready.

## 17. Kubernetes Example

In Kubernetes, a `Service` provides a stable logical endpoint for a changing set of Pods. DNS commonly resolves the service name, while endpoint data represents ready backends and platform networking routes traffic.

Typical flow:

~~~text
order Pod -> inventory.default.svc -> Service routing -> ready inventory Pod
~~~

Headless services can expose individual endpoints for clients that need client-side selection. Readiness controls whether a Pod should receive service traffic. Details depend on the cluster networking implementation.

## 18. AWS Example

Cloud-neutral patterns map to AWS in several ways:

- ECS service discovery can use AWS Cloud Map.
- EKS commonly uses Kubernetes Services and cluster DNS.
- An internal Application or Network Load Balancer can provide server-side discovery.
- Route 53 private hosted zones can expose internal DNS names.

Use the smallest mechanism that meets health, locality, protocol, and failure requirements. A registry is not automatically needed if an internal load balancer or orchestrator service already provides stable routing.

## 19. Migration from Static Configuration

1. Introduce a stable logical service name.
2. Put current instances behind a load balancer or registered service.
3. Add readiness and graceful deregistration.
4. Make clients use the logical endpoint and explicit timeouts.
5. Add cache/last-known-good behavior if clients query a registry.
6. Test instance failure, scale-in, rolling deploy, and control-plane outage.
7. Remove static address lists only after traffic confirms migration.

Do not change discovery, protocol, authentication, and service ownership in one uncontrolled step.

## 20. Design Checklist

- Callers use a stable logical service identity.
- Registration owner and deregistration behavior are explicit.
- Readiness is separate from liveness.
- Graceful shutdown drains requests and long-lived work.
- Discovery is not queried synchronously for every request.
- Cache TTL and stale endpoint behavior are understood.
- Connect timeout, retry safety, and alternate endpoint selection are bounded.
- Load balancing and zone/region locality are defined.
- Mixed versions remain contract-compatible.
- Registry and routing changes are authenticated and audited.
- Data plane can continue through a short control-plane outage.
- Failure, scale-in, rolling deployment, and regional scenarios are tested.

## 21. Popular Interview Questions

1. **What is service discovery?**  
   Expected answer points: stable logical service identity mapped to changing healthy instances; registration, health, resolution, and load balancing.
2. **Why are static service IPs unsuitable for microservices?**  
   Expected answer points: autoscaling, failures, container rescheduling, deployments, and address churn make them stale and coordinated.
3. **Client-side versus server-side discovery?**  
   Expected answer points: client resolves/selects versus proxy/load balancer selects; hop and policy centralization versus client complexity.
4. **Self-registration versus third-party registration?**  
   Expected answer points: application manages lease versus orchestrator/registrar observes lifecycle; code coupling and failure cleanup trade-offs.
5. **How does DNS-based discovery become stale?**  
   Expected answer points: TTL, OS/runtime/proxy caches, connection pools, keep-alive, and long-lived streams.
6. **What is the difference between liveness and readiness?**  
   Expected answer points: restart an unhealthy process versus remove a temporarily unready instance from new traffic.
7. **How do you remove an instance safely during deployment?**  
   Expected answer points: mark unready/deregister, wait for propagation, drain in-flight work, close, then terminate.
8. **What happens if the service registry fails?**  
   Expected answer points: redundant control plane, cached last-known-good endpoints, data-plane isolation, bounded refresh and clear failure.
9. **Does service discovery provide security?**  
   Expected answer points: no; protect registry, then authenticate workload and authorize the actual service call.
10. **How do leases and heartbeats work?**  
    Expected answer points: periodic renewal with expiry; short TTL detects faster but increases churn/sensitivity.
11. **How should discovery handle multiple zones or regions?**  
    Expected answer points: locality preference, cross-zone capacity, explicit failover, regional control planes, avoid retry overload.
12. **How does Kubernetes service discovery work conceptually?**  
    Expected answer points: stable Service/DNS identity backed by changing ready Pod endpoints and platform routing.
