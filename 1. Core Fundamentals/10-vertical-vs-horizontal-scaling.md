# Vertical vs Horizontal Scaling

## 1. Why Systems Need Scaling

A system starts with finite resources:

- CPU
- Memory
- Disk capacity and IOPS
- Network bandwidth
- Database connections
- Worker threads or event-loop capacity

As traffic, data, or computation grows, one or more resources become saturated. Scaling increases the system's useful capacity while keeping latency, errors, reliability, and cost within acceptable limits.

The two fundamental infrastructure strategies are:

- **Vertical scaling:** make a machine more powerful.
- **Horizontal scaling:** add more machines and distribute work.

## 2. Start with a Single Server

```mermaid
flowchart LR
    U["Users"] --> S["Single server"]
    S --> D[("Local database/storage")]
```

This design is often correct for an early system:

- Easy to build and operate
- No distributed coordination
- Low network overhead
- Simple transactions and debugging
- Low infrastructure cost

Problems appear as load or importance grows:

- Resource saturation increases latency.
- One server has a hard capacity limit.
- One failure causes an outage.
- Maintenance may require downtime.
- Application and database compete for resources.

Before scaling, measure the bottleneck. An inefficient query should usually be fixed before buying or distributing more hardware.

## 3. Vertical Scaling

Vertical scaling, or **scaling up**, increases the resources of one machine.

Examples:

- 4 CPU cores to 16 cores
- 16 GB memory to 128 GB
- Faster local storage
- Higher network bandwidth
- A larger managed database instance

Scaling down reduces those resources when they are no longer required.

```text
Small server -> Larger server -> Even larger server
```

## 4. What Problem Vertical Scaling Solves

When one server lacks CPU, memory, or I/O capacity, a larger machine can provide immediate headroom without redesigning the application to coordinate across nodes.

This is particularly useful for:

- SQL databases that benefit from more memory and CPU
- Legacy or monolithic applications
- Workloads that are difficult to partition
- Early-stage systems prioritizing simplicity

## 5. Advantages of Vertical Scaling

- Simple operational model
- Little or no application redesign
- Low coordination and network overhead
- Strong local transactions remain straightforward
- Easier debugging and monitoring
- Useful as an immediate capacity response
- Often cost-effective at small and medium scale

## 6. Disadvantages and Limits of Vertical Scaling

### Hardware ceiling

Machines have maximum CPU, memory, disk, and network configurations. Capacity cannot grow indefinitely.

### Larger failure impact

Concentrating work on one powerful machine increases the impact of its failure unless replicas or failover exist.

### Maintenance and resize interruption

Some vertical changes require restart, migration, or failover.

### Cost curve

Very large machines can become disproportionately expensive and may have limited availability.

### Resource coupling

Independent workloads share one machine and cannot scale separately.

### Does not inherently add availability

A bigger server may fail less under load, but it remains one failure target.

Vertical scaling eventually reaches a technical, economic, or availability boundary.

## 7. Horizontal Scaling

Horizontal scaling, or **scaling out**, adds more machines or instances.

```mermaid
flowchart LR
    U["Users"] --> LB["Load balancer"]
    LB --> S1["Server 1"]
    LB --> S2["Server 2"]
    LB --> S3["Server 3"]
    S1 --> D[("Shared data store")]
    S2 --> D
    S3 --> D
```

Scaling in removes instances when demand decreases.

## 8. What Problem Horizontal Scaling Solves

When one machine reaches its practical limit, independent work can be spread across several machines.

Horizontal scaling can provide:

- Higher aggregate capacity
- Failure tolerance at the instance level
- Incremental growth
- Independent scaling of application components
- Elastic response to variable demand

It works best when work can be partitioned or each request can be processed by any stateless instance.

## 9. Requirements for Horizontally Scaled Application Servers

### Load distribution

A load balancer, queue, partitioner, or client-side strategy must decide where work goes.

### Externalized state

If session state lives only in one server's memory, requests routed to another server may fail. Store shared state in a database or distributed cache, or use carefully justified affinity.

### Shared or partitioned data

Instances must access authoritative state consistently enough for the business requirement.

### Idempotency

Failures and retries across instances can duplicate operations. Important writes need idempotent behavior.

### Observability

Logs, metrics, and traces must be correlated across many instances.

### Safe lifecycle

Instances need health checks, readiness, connection draining, and graceful termination.

## 10. Advantages of Horizontal Scaling

- Capacity can grow beyond one machine's limit.
- Instances can be added incrementally.
- Failure of one instance need not stop the service.
- Stateless services can scale automatically with demand.
- Different services or workers can scale independently.
- Commodity-sized instances may provide flexible cost and placement.
- Deployment can proceed gradually across instances.

## 11. Disadvantages and New Problems

- Load balancing is required.
- Distributed state and cache coherence become concerns.
- Network calls add latency and failure modes.
- Concurrency races become more likely.
- Logs and traces are distributed.
- Deployments must handle mixed versions.
- Capacity can become uneven because of hot keys or partitions.
- More infrastructure increases operational cost.
- A shared database can remain the bottleneck.

Horizontal scaling exchanges single-machine simplicity for distributed-system flexibility.

## 12. Application Scaling vs Database Scaling

Application servers are often easier to scale horizontally because request processing can be stateless.

Databases hold persistent, shared state and must preserve consistency. Their scaling journey is usually more cautious:

1. Optimize schema and queries.
2. Add correct indexes.
3. Scale vertically.
4. Add caching.
5. Add replicas for eligible reads.
6. Partition tables or data.
7. Shard across database nodes when justified.

```mermaid
flowchart TB
    U["Traffic"] --> LB["Load balancer"]
    LB --> A1["App instance"]
    LB --> A2["App instance"]
    A1 --> C["Cache"]
    A2 --> C
    A1 --> P[("Database primary")]
    A2 --> P
    P --> R1[("Read replica 1")]
    P --> R2[("Read replica 2")]
```

Read replicas help read throughput where replication lag is acceptable. They do not scale writes to the same data. Sharding can scale writes but introduces routing and cross-shard complexity.

## 13. Workload Partitioning

Horizontal scaling requires a way to divide work.

### Request-level distribution

Any instance can process any independent request. Common for stateless APIs.

### Queue-based distribution

Workers compete for jobs from a queue. Common for background processing.

### Key-based partitioning

Requests with the same key go to the same partition.

```text
partition = hash(customerId) mod N
```

Useful for data locality and scoped ordering, but poor key distribution creates hotspots.

### Geographic partitioning

Route users or data to regions. This improves proximity but creates replication, consistency, failover, and data-sovereignty concerns.

## 14. Hotspots and Skew

Adding nodes does not help if traffic is concentrated on one key, tenant, partition, or lock.

Examples:

- One celebrity profile receives most reads.
- One tenant produces most writes.
- All current timestamps map to one range partition.
- One globally serialized counter handles every request.

Mitigations include caching, key redesign, subpartitioning, request coalescing, write sharding, adaptive partition splitting, rate limiting, and isolating large tenants.

Uniform node count is not the goal; balanced useful work is.

## 15. Autoscaling

Autoscaling adjusts instance count based on demand signals.

Possible signals:

- CPU or memory
- Requests per target
- Queue depth and oldest job age
- Concurrent connections
- Custom business workload metrics

New problems:

- Scaling takes time.
- Delayed metrics can cause oscillation.
- New instances need warm-up.
- Downstream systems may not scale with the application.
- Scale-in can interrupt connections or work.
- Sudden demand may exceed quota or startup speed.

Use minimum capacity, sensible limits, cooldown/warm-up awareness, predictive or scheduled capacity for known events, and safe connection draining.

## 16. Vertical and Horizontal Scaling Are Often Combined

A practical architecture uses appropriately sized machines and multiple instances.

Examples:

- Vertically scale a database primary while adding read replicas.
- Run several moderately sized application instances.
- Vertically scale a cache shard before increasing shard count.
- Scale worker count horizontally while increasing per-worker memory for larger jobs.

This combined approach is sometimes called diagonal scaling. The name matters less than making each change for a measured constraint.

## 17. Cost Considerations

### Vertical cost

- Simple operations can reduce engineering cost.
- Very large machines may have a premium price.
- Capacity is purchased in large steps.
- Idle resources may be expensive.

### Horizontal cost

- Smaller units allow gradual adjustment.
- Load balancers, cross-node traffic, replication, and orchestration add cost.
- Operational and engineering complexity can dominate infrastructure savings.
- Minimum redundancy may require several instances even at low traffic.

Optimize total cost, including people, reliability, and failure impact, not only hourly compute price.

## 18. Consistency Considerations

A single machine can coordinate writes locally. Distributed replicas or partitions require choices about:

- Which node accepts writes
- How replicas synchronize
- What a read may return after a write
- Behavior during network partition
- Conflict resolution
- Cross-partition transactions

Horizontal scale does not automatically imply eventual consistency, but strong coordination across distance usually increases latency and can reduce availability during partitions.

## 19. Real-World Example: E-commerce API

### Stage 1

One application and database support a small store.

### Stage 2

Traffic rises. Query optimization and a larger database remove immediate bottlenecks.

### Stage 3

The application CPU saturates. Multiple stateless instances are placed behind a load balancer.

### Stage 4

Product reads dominate database traffic. Product data is cached, and eligible read traffic may use replicas.

### Stage 5

Image processing causes spikes. Upload jobs move to a queue with horizontally scaled workers.

### Stage 6

Order data outgrows one database's write capacity. Data is partitioned by a carefully selected key, accepting the new cost of routing, rebalancing, and cross-partition operations.

Each stage follows a measured bottleneck and introduces only the next necessary complexity.

## 20. Decision Guide

Choose vertical scaling first when:

- The workload fits on a larger machine.
- Simplicity and strong local coordination are valuable.
- A quick capacity increase is required.
- The application is not ready for distribution.

Choose horizontal scaling when:

- One machine is near a practical ceiling.
- Work can be partitioned or processed statelessly.
- Instance-level failure tolerance is required.
- Demand varies enough to benefit from elasticity.
- Independent components need independent scaling.

Before either:

- Confirm the bottleneck.
- Fix obvious inefficiencies.
- Estimate the next growth horizon.
- Define availability and consistency requirements.
- Understand state and dependency limits.

## 21. Design Guidelines

- Measure before scaling.
- Optimize obvious query, algorithm, and configuration problems first.
- Use vertical scaling while it remains simple and economical.
- Make request-processing services stateless where practical.
- Keep durable state in systems designed for it.
- Size for failure, not only normal traffic.
- Ensure downstream capacity grows with the caller.
- Use bounded queues and backpressure.
- Select partition keys using access patterns and skew analysis.
- Make retries idempotent.
- Test scale-out, scale-in, and instance failure.
- Track cost per useful business operation.

## 22. Common Mistakes and Misconceptions

### "Horizontal scaling is always better"

It adds distributed coordination and operational complexity. Vertical scaling may be the right solution for years.

### "Adding application servers scales the database"

It can increase database pressure. The data tier must be measured and scaled independently.

### "More nodes guarantee availability"

Shared dependencies, correlated failures, insufficient headroom, or incorrect failover can still cause an outage.

### "Autoscaling handles sudden unlimited traffic"

Startup delay, quotas, metric lag, and downstream bottlenecks limit its response.

### "CPU below 100% means spare capacity"

The system may be limited by locks, I/O, connections, memory, a hot partition, or an external dependency.

### "Sharding is just adding database servers"

It changes data placement, query behavior, transactions, rebalancing, and failure handling.

## 23. Interview-Ready Summary

Vertical scaling increases one machine's resources and preserves simplicity, but has a ceiling and does not inherently remove a single point of failure. Horizontal scaling adds nodes and distributes work, providing higher aggregate capacity and potential instance-level availability, while introducing load balancing, state distribution, consistency, skew, and operational complexity. Stateless application tiers scale horizontally more easily than databases. A strong design measures the bottleneck, optimizes first, uses vertical scaling while practical, and introduces horizontal partitioning only when requirements justify it.

## 24. Popular Interview Questions

### 1. What is vertical scaling?

Expected answer: Increasing CPU, memory, storage, or network capacity of an existing machine. It is simple but has a hardware and cost ceiling.

### 2. What is horizontal scaling?

Expected answer: Adding machines or instances and distributing requests, jobs, or data among them.

### 3. Compare vertical and horizontal scaling.

Expected answer: Vertical scaling preserves simple local coordination but is bounded and can retain a single failure point. Horizontal scaling offers aggregate capacity and redundancy but adds distributed state, routing, and operational complexity.

### 4. Why are stateless services easier to scale horizontally?

Expected answer: Any instance can process any request, so traffic can be distributed freely and instances can be replaced without losing local user state.

### 5. Why is a database harder to scale horizontally than an API server?

Expected answer: The database owns persistent shared state and must handle consistency, concurrent writes, replication, transactions, partitioning, and rebalancing.

### 6. What happens after horizontally scaling the application tier?

Expected answer: The database, cache, external service, network, or another shared dependency often becomes the next bottleneck.

### 7. What is a hot partition?

Expected answer: One partition receives disproportionate traffic or data, so it saturates while other nodes remain underused. Choose or adapt partitioning and isolate hot workloads.

### 8. What is diagonal scaling?

Expected answer: Combining vertical and horizontal scaling, such as using several appropriately sized instances or a larger primary with additional replicas.

### 9. How do you choose an autoscaling metric?

Expected answer: Choose a metric that tracks demand per unit of capacity and changes early enough, such as requests per instance, queue backlog age, or concurrent connections, then account for warm-up and downstream limits.

### 10. Why does autoscaling not replace capacity planning?

Expected answer: Scaling is delayed and constrained by quotas, startup time, minimum capacity, failure scenarios, and downstream bottlenecks. Baseline headroom is still needed.

### 11. How do you scale a read-heavy database?

Expected answer: Optimize and index, cache safe data, scale vertically, and add read replicas for reads that tolerate replication behavior. Monitor write and lag impact.

### 12. How do you scale a write-heavy database?

Expected answer: Optimize writes and schema, batch where semantics allow, scale vertically, partition data, and eventually shard with a suitable key while handling transactions and rebalancing.

### 13. What should be checked before scaling?

Expected answer: Workload shape, latency percentiles, error rate, CPU, memory, I/O, locks, queues, connection pools, query plans, dependency capacity, growth forecast, and consistency needs.

### 14. How does horizontal scaling affect sessions?

Expected answer: Local in-memory sessions tie a user to one instance. Prefer external shared session storage or self-contained short-lived credentials; affinity is a limited workaround.

### 15. Can one system use both strategies?

Expected answer: Yes, and most production systems do. Use machines large enough for efficient operation and enough instances for aggregate capacity and failure tolerance.
