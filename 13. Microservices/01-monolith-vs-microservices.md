# Monolith vs Microservices

## 1. What a Monolith Is

A monolith is an application whose major capabilities are built and deployed as one unit.

~~~mermaid
flowchart LR
    C["Clients"] --> A["Monolithic application"]
    A --> D[("Shared application database")]
~~~

It may contain many packages, modules, layers, and background jobs. "Monolith" describes the deployment/runtime boundary, not necessarily poor code quality.

## 2. What Microservices Are

Microservices are independently owned and deployable services organized around business capabilities. Each service exposes explicit contracts and owns its behavior and data.

~~~mermaid
flowchart LR
    C["Clients"] --> G["Gateway"]
    G --> O["Order service"]
    G --> U["User service"]
    G --> P["Product service"]
    O --> OD[("Order data")]
    U --> UD[("User data")]
    P --> PD[("Product data")]
~~~

The defining qualities are not merely small codebases:

- Clear service boundary
- Independent deployment and scaling
- Explicit network/message contracts
- Data ownership
- Team ownership
- Failure isolation

## 3. The Problem Microservices Try to Solve

As a monolith and organization grow:

- A small change requires deploying the whole application.
- Many teams modify the same code and schema.
- Release coordination slows.
- One hot capability requires scaling the entire process.
- A failure can affect every capability.
- Different domains need different availability or data technologies.
- Ownership becomes unclear.

Microservices divide those change, deployment, scaling, and failure boundaries.

The new architecture creates network, consistency, operations, security, and organizational complexity. It is valuable only when those costs are lower than the coordination cost it removes.

## 4. Monolith Advantages

- One build and deployment
- In-process calls are fast and reliable
- One transaction can protect multiple modules
- Simple local development/debugging
- Fewer network and security boundaries
- Easier end-to-end refactoring
- Lower infrastructure and observability overhead
- Simpler testing and deployment for a small team

For a new product with uncertain domain boundaries, these are major benefits.

## 5. Monolith Disadvantages at Scale

- Whole-application deployment blast radius
- Shared release cadence
- Code/database ownership contention
- Coarse scaling
- Longer build/test pipelines
- Accidental coupling across modules
- Difficult technology/runtime changes
- One process/resource failure can affect unrelated features

These are tendencies, not guarantees. A well-structured monolith can serve a large business; a poorly designed microservice system can be worse.

## 6. Microservices Advantages

### Independent change and deployment

A team can release order behavior without coordinating a full-system deployment, if contracts remain compatible.

### Independent scaling

Search can scale separately from account management.

### Failure isolation

Optional recommendation failure need not crash checkout, if timeout/degradation boundaries are designed.

### Domain and team ownership

One team can own a capability, API, data, SLO, and operations.

### Technology specialization

A search service may use a search index while an order service uses a relational database.

Every advantage is conditional. Shared databases, lockstep contracts, and synchronous call chains can remove them.

## 7. Microservices Costs

- Network latency and partial failure
- Service discovery and load balancing
- API/event versioning
- Authentication and workload identity
- Distributed tracing and centralized telemetry
- Eventual consistency and sagas
- Duplicate/out-of-order messages
- More deployment pipelines and infrastructure
- Harder local/end-to-end testing
- Higher cloud and platform cost
- On-call/ownership for many runtime components

Microservices move complexity from code/process boundaries into the distributed system and organization.

## 8. The Distributed Monolith

A distributed monolith has many deployments but monolithic coupling.

Symptoms:

- All services must deploy together.
- Services read/write one shared schema.
- One request synchronously calls many services.
- One service cannot be tested without the entire environment.
- Shared libraries force coordinated upgrades.
- A change in one response breaks many consumers.
- Teams cannot own services end to end.

~~~text
more network calls + same coordination = distributed monolith
~~~

This keeps microservice costs without achieving independent change.

## 9. Comparison

| Dimension | Monolith | Microservices |
|---|---|---|
| Deployment | One unit | Many independent units |
| Calls | In-process | Network/message |
| Transactions | Easier ACID across modules | Usually local per service |
| Scaling | Whole application | Per capability |
| Failure | Larger process blast radius | More failure boundaries, cascading risk |
| Data | Often shared database | Service-owned data |
| Development | Simple for small team | Team autonomy when mature |
| Testing | Easier integrated test | Contracts plus distributed E2E |
| Operations | Fewer moving parts | Platform/observability required |
| Refactoring | Easy across code | Contracts/migrations across owners |

## 10. Team and Organizational Scale

Architecture must match communication.

A five-person team usually gains little from operating 30 services. The same people remain the coordination boundary while maintaining 30 pipelines, dashboards, and deployments.

Microservices become more attractive when:

- Multiple autonomous teams exist.
- Capabilities have stable ownership.
- Teams can operate production services.
- Release coordination is a measured bottleneck.
- Platform automation makes a new service inexpensive.

Changing architecture without changing ownership often fails.

## 11. Scaling Requirements

Microservices help when components scale differently:

~~~text
catalog reads: 100,000 RPS
checkout writes: 2,000 RPS
admin tools: 50 RPS
~~~

A monolith can still scale horizontally, and internal workers can be separated without full microservices.

Ask:

- Is whole-process scaling actually too expensive?
- Is the bottleneck shared database/data?
- Can caching/queueing/worker separation solve it?
- Does independent scaling justify network/data complexity?

Do not decompose only because traffic is high.

## 12. Reliability Requirements

Microservices can isolate failures but also create more failures.

Monolith:

- In-process call rarely has network timeout.
- One crash can affect all capabilities.

Microservices:

- One service can fail independently.
- Callers need timeout, retry, circuit breaker, bulkhead, and degradation.
- Long synchronous chains multiply availability risk.

Reliability improves only when boundaries, capacity, and failure behavior are intentionally designed.

## 13. Data Consistency

In a monolith:

~~~text
transaction: create order + reserve inventory + write payment intent
~~~

can use one local database transaction.

With service-owned data:

~~~text
order service -> inventory service -> payment service
~~~

there is no simple cross-service ACID transaction. Use local transactions, idempotency, outbox, saga/compensation, and reconciliation.

If the business requires many strongly consistent changes together, they may belong in one boundary.

## 14. Development and Debugging

Monolith:

- One process/debugger
- One local database
- Stack trace across modules
- Fast in-process integration tests

Microservices:

- Need contract mocks/test environments
- Failures span logs/traces
- Version combinations matter
- Local setup can be large
- Network timing/retries create nondeterminism

Distributed tracing and standardized local/test tooling are prerequisites, not optional polish.

## 15. Deployment

Monolith deployment can be safe with:

- Automated tests
- Rolling/blue-green/canary releases
- Backward-compatible database migration
- Feature flags
- Fast rollback

Microservices need those controls for every service plus:

- Compatible inter-service contracts
- Per-service pipeline
- Dependency-aware verification
- Independent rollback
- Platform configuration and ownership

More deployment units do not automatically mean faster delivery.

## 16. Technology Choice

Polyglot services can choose ideal runtime/storage.

Benefits:

- Fit to workload
- Team specialization
- Independent upgrades

Costs:

- Many build/security/monitoring stacks
- Operational skill fragmentation
- Duplicated libraries and tooling
- Incident response complexity

Use a paved road with a small supported technology set. Allow exceptions for measured needs.

## 17. Security

Monolith:

- Fewer network identities and endpoints
- A compromised process may access broad data

Microservices:

- Smaller data/permission boundaries possible
- More network endpoints, credentials, policies, and supply-chain artifacts

Microservices require:

- Workload identity
- Least privilege
- Service-to-service authentication/authorization
- Secret/certificate rotation
- Network policy
- Consistent patching and inventory

## 18. Cost

Microservice cost includes:

- Minimum replicas per service
- Load balancers/gateways
- Broker/cache/discovery/mesh
- Telemetry volume
- CI/CD pipelines
- Nonproduction environments
- Engineering/on-call effort

Independent scaling can save resources for uneven workloads, but many idle services can cost more than one efficient process.

Measure cost per business outcome, not only instance count.

## 19. When a Monolith Is the Better Choice

- New domain/product is changing rapidly.
- Team is small.
- Strong transactions span many capabilities.
- Traffic/scaling profile is similar.
- Operational/platform maturity is low.
- Deployment coordination is not a bottleneck.
- Low latency requires many fine-grained in-process calls.

Prefer a **modular monolith**, not an unstructured codebase.

## 20. When Microservices Are Justified

- Stable business boundaries are understood.
- Multiple autonomous teams need independent release ownership.
- Capabilities have different scale/availability/security needs.
- Shared deployment is a measured delivery bottleneck.
- Service data can be owned independently.
- Organization can operate distributed systems.
- Automation, observability, security, and contract governance exist.

These are signals, not a checklist that forces decomposition.

## 21. Evolution Strategy

~~~mermaid
flowchart LR
    A["Simple monolith"] --> M["Modular monolith"]
    M --> E["Measure coupling and change"]
    E --> X["Extract one justified capability"]
    X --> V["Verify independent data/deploy/operations"]
    V --> N["Extract further only when valuable"]
~~~

Common migration:

1. Make internal module boundaries explicit.
2. Identify capability with independent ownership/scaling.
3. Put an internal interface around it.
4. Separate data ownership.
5. Add contract and observability.
6. Route traffic/events to extracted service.
7. Remove old path.

This strangler-style evolution reduces big-bang risk.

## 22. Real-World Example

An e-commerce startup begins with one application:

~~~text
users + catalog + cart + checkout + orders
~~~

At first:

- Eight engineers
- One release pipeline
- Shared relational transaction
- Product boundaries change weekly

A modular monolith is appropriate.

Later:

- Search traffic dominates CPU.
- Search team needs independent ranking releases.
- Search can consume catalog events and own an index.
- Search failure can degrade to basic catalog browsing.

Extract search first.

Do not immediately extract order, payment, and inventory if they still require constant cross-team transaction changes. Their boundary and saga need deliberate design.

## 23. AWS Example

A monolith might run on EC2, ECS, EKS, Elastic Beanstalk, or Lambda-backed APIs. Extracted services might use separate ECS/EKS services or Lambda functions, API Gateway/ALB, Cloud Map, SQS/SNS/EventBridge, and service-owned RDS/DynamoDB/OpenSearch data.

AWS services do not determine whether boundaries and ownership are correct.

## 24. Decision Checklist

- Is the current pain measured: deployment, ownership, scaling, reliability, or technology?
- Are business capabilities/bounded contexts understood?
- Can each extracted service own its data?
- Can it deploy without coordinated consumer changes?
- Are synchronous call chains bounded?
- Are eventual consistency and workflows acceptable/designed?
- Do teams own build-to-production operations?
- Are discovery, observability, security, and CI/CD automated?
- Is the cost of another service justified?
- Would a modular monolith or worker extraction solve the problem?
- Is migration incremental and reversible?
- Are success metrics defined?

## 25. Popular Interview Questions

1. **What is the difference between monolith and microservices?**  
   Expected answer points: one deployment/in-process/shared data versus independently owned/deployed networked services with data boundaries.
2. **What problem do microservices solve?**  
   Expected answer points: organizational/change/deployment/scaling/failure boundaries; not simply code size.
3. **What is a distributed monolith?**  
   Expected answer points: many services but shared data/lockstep deployment/chatty synchronous coupling; distributed cost without autonomy.
4. **Why start with a monolith?**  
   Expected answer points: uncertain domain, small team, simple transactions/debug/deploy, lower operations; make modular.
5. **When should you choose microservices?**  
   Expected answer points: stable boundaries, autonomous teams, different NFR/scale, measured coordination pain, platform maturity.
6. **Can a monolith scale horizontally?**  
   Expected answer points: yes; stateless replicas/cache/queues; decomposition not required solely for traffic.
7. **How do microservices affect data consistency?**  
   Expected answer points: local transactions, eventual consistency, saga/outbox/idempotency/reconciliation; no shared ACID by default.
8. **Do microservices automatically improve reliability?**  
   Expected answer points: no; isolation possible but network/partial/cascade failures increase; resilience controls required.
9. **What operational prerequisites are needed?**  
   Expected answer points: automated deploy, observability/tracing, service identity/security, discovery, ownership/on-call, contract testing.
10. **How do you migrate a monolith safely?**  
    Expected answer points: modularize, measure, extract one capability/data, strangler routing/events, compatibility, verify then continue.
11. **Why can microservices cost more?**  
    Expected answer points: replicas, network/platform/broker/telemetry/pipelines/environments and engineering operations.
12. **How does team structure affect the decision?**  
    Expected answer points: services enable autonomous capability teams; one small team gains little; architecture and ownership must align.

