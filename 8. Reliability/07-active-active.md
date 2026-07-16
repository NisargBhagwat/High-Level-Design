# Active-Active Architecture

## 1. Definition

In an active-active architecture, two or more independent instances, Availability Zones, cells, or Regions serve production traffic at the same time.

Active-active describes **traffic and authority**, not geography. A service can be active-active across processes in one AZ, across AZs, or across Regions.

## 2. Why It Exists

An active-passive system keeps spare capacity waiting and requires a promotion before it can serve. That causes:

- Failover delay
- Standby drift that is discovered only during an incident
- Poor utilization of expensive standby capacity
- Cold caches, connections, and autoscaling after promotion

Active-active keeps every site exercised by real traffic, so healthy sites can continue when one site fails.

## 3. What It Solves

- Removes or reduces explicit application-tier promotion
- Uses capacity in all sites during normal operation
- Supports regional user latency and data residency
- Continuously exercises deployments and dependencies in each site
- Can reduce recovery time for site failures

It does not automatically provide zero downtime or zero data loss.

## 4. Reference Architecture

```mermaid
flowchart TB
    U["Clients"] --> R["Health-aware router"]
    R --> A["Active site A"]
    R --> B["Active site B"]
    A --> DA["Data node A"]
    B --> DB["Data node B"]
    DA <--> S["Replication or ownership protocol"]
    DB <--> S
```

There are two separate questions:

1. Can both application sites serve requests?
2. Can both data sites accept writes for the same record?

A stateless active-active application with one database writer is not a globally multi-writer database.

## 5. Stateless Active-Active

Stateless services are the simplest form:

- A load balancer sends requests to all healthy instances.
- Durable state is externalized to a database, cache, or object store.
- Any instance can handle the next request.
- Failed instances are removed from routing.

This is the normal design for horizontally scaled APIs across multiple AZs.

## 6. Stateful Active-Active Is Harder

If multiple sites can mutate the same logical state, the system must define:

- Which node is authoritative
- How concurrent writes are ordered
- What happens during a network partition
- How conflicts are detected and resolved
- How duplicate requests are handled
- What consistency a client observes after switching sites

The difficult part of active-active is usually data semantics, not adding another server.

## 7. Common Data Models

### Single writer, active readers

Applications are active in all sites, but writes go to one database writer. This simplifies correctness but the writer remains a dependency.

### Partitioned ownership

Each tenant, account, cart, or entity has one home site. Every site is active, but only the owner writes that entity.

### Synchronous multi-writer

A quorum confirms writes across replicas. It offers stronger consistency but adds WAN latency and may reject writes during partitions.

### Conflict-resolving multi-writer

Sites accept local writes and reconcile later. It improves write availability but requires explicit conflict semantics.

## 8. Partitioned Ownership Example

```text
customer_id hash range 0-4999  -> Region A owns writes
customer_id hash range 5000-9999 -> Region B owns writes
```

Both Regions serve production, but a record has one normal writer. Ownership can be reassigned through a controlled, fenced transfer.

This is often safer than unrestricted writes from every Region.

## 9. Traffic Distribution

Traffic can be routed by:

- Round-robin or weighted share
- Lowest latency
- Geography or legal residency
- Tenant home site
- Cell assignment
- Current health and capacity

The routing policy must agree with the data-ownership policy. Sending a write to the nearest Region is wrong if another Region owns that record.

## 10. Health and Routing

Health checks should cover meaningful service ability, not just a running process.

Useful signals include:

- Error and timeout rate
- Dependency availability
- Queue depth and saturation
- Replication lag
- Ability to read/write a synthetic record
- Remaining capacity

Remove traffic gradually when possible. A binary switch based on one noisy metric can oscillate between sites.

## 11. Surviving-Site Capacity

If two sites each run at 70%, losing either site overloads the survivor.

For two equal sites with one-site-failure tolerance, each normally needs enough headroom to absorb the other's critical traffic. Alternatives are:

- Reserve capacity
- Rapid, proven scaling
- Shed optional traffic
- Degrade expensive features
- Route only priority workloads

Capacity is part of failover design, not a later optimization.

## 12. Consistency During Failure

During a partition, unrestricted multi-writer availability can create divergent histories. The design must choose per operation:

- Reject writes without quorum to preserve consistency.
- Accept writes and reconcile later to preserve availability.
- Keep one fenced owner per entity.
- Allow only commutative operations such as counters with merge rules.

Money transfer, unique username, inventory reservation, and social reactions do not have the same conflict tolerance.

## 13. Conflict Resolution

Possible policies include:

- Last-write-wins using a trustworthy version/time model
- Application-defined merge
- Field-level merge
- CRDT-based convergence
- Reject and require human reconciliation
- Escrow or reservation of limited resources per site

Last-write-wins can silently discard valid data and is unsafe for many business invariants.

## 14. Inventory Example

Suppose global stock is `5`, and two isolated Regions each sell `4`. Merging later cannot undo overselling.

Safer choices include:

- One writer for each SKU
- Synchronous quorum for reservation
- Allocate stock quotas per Region, such as A=`3`, B=`2`
- Accept orders as pending until centrally confirmed

The business invariant determines the architecture.

## 15. Split Brain and Fencing

Split brain occurs when multiple sites believe they are the sole authority.

Fencing prevents an old owner from continuing to write after ownership moves. Mechanisms include:

- Monotonic epochs or fencing tokens
- Consensus-backed leases
- Database generation numbers
- Storage-level rejection of stale writers

Routing alone is not fencing because stale clients and connections can still reach the old site.

## 16. Idempotency and Duplicates

Failover, client timeout, and retry can execute the same operation more than once.

For mutating operations:

- Require an idempotency key
- Store the operation result durably
- Scope the key by tenant and operation
- Enforce uniqueness atomically with the state change
- Retain keys for the maximum retry/replay window

Exactly-once delivery is usually built as at-least-once delivery plus idempotent processing.

## 17. Global Identifiers

Sites must generate IDs without collision. Options include:

- UUID/ULID-style identifiers
- Region/site bits plus local sequence
- Preallocated sequence ranges
- Database-generated globally unique keys

Do not rely on a single remote sequence service if Regions must operate independently.

## 18. Ordering

A single total order across Regions is expensive and often unnecessary. Prefer:

- Ordering per aggregate, account, partition, or entity
- Version numbers and optimistic concurrency
- Event sequence within one owner
- Explicit handling for late/out-of-order events

State the exact ordering boundary in the design.

## 19. Sessions and Authentication

Avoid site-local server sessions that pin a user to one site. Prefer:

- Short-lived signed access tokens
- Replicated or globally accessible session state
- Home-site routing with a tested failover path

Authorization changes, token revocation, keys, and identity providers must remain available during site loss.

## 20. Caches

Caches are usually site-local to avoid WAN latency.

Consequences:

- A user switching sites may see a cold or stale cache.
- Invalidations can arrive late or out of order.
- Cache must not be the only durable copy.
- Correctness-sensitive data should validate against its authority.

Versioned keys and short TTLs help, but do not replace a consistency decision.

## 21. Queues and Events

Decide whether the event system is:

- One global stream
- Independent regional streams
- Region-owned partitions replicated elsewhere

Consumers need globally unique event IDs, idempotency, replay boundaries, poison-message handling, and a policy for events produced during isolation.

## 22. Deployment Safety

Active-active can expand deployment blast radius if every site receives a bad release together.

Use:

- One site/cell as a canary
- Backward-compatible schema and events
- Staggered rollouts
- Automated health gates
- Fast rollback or roll-forward
- Independent regional deployment capability

Compatibility matters because sites may run different versions during rollout or recovery.

## 23. Shared Dependencies

Two active sites do not provide isolation if both depend on one fragile component, such as:

- One identity endpoint
- One regional database writer
- One secrets/config service
- One artifact registry
- One network egress path
- One third-party API account

Map the entire request dependency graph and identify common-mode failures.

## 24. Partial and Gray Failures

A site may be healthy for simple requests but fail one dependency or user segment.

Responses include:

- Route only affected operations away
- Stop writes but preserve reads
- Degrade the failed feature
- Circuit-break the dependency
- Shed traffic before the site collapses

Full regional evacuation may be more damaging than targeted mitigation.

## 25. Data Corruption

Active-active replicas rapidly copy application bugs, bad writes, and deletions. Therefore, active-active is not a backup strategy.

Keep immutable, independently protected backups and a tested point-in-time recovery path.

## 26. Failover

Application traffic may fail over automatically, but data authority still requires care:

1. Detect and classify the failure.
2. Confirm the destination has capacity and dependencies.
3. Fence unsafe writers if authority changes.
4. Adjust routing gradually.
5. Monitor errors, latency, saturation, and data correctness.
6. Reconcile any uncertain operations.

## 27. Failback

Do not route back simply because a site restarted.

First:

- Repair or rebuild the site
- Synchronize missed state/events
- Verify schema/config/secrets
- Resolve conflicts
- Warm caches and capacity
- Send canary traffic
- Increase weight gradually

Failback is a planned recovery operation.

## 28. Advantages

- Fast traffic continuation for many failures
- Real workload continuously exercises every active site
- Better infrastructure utilization than idle standby
- Can lower latency and support locality
- Supports cell/tenant isolation

## 29. Limitations and New Problems

- Stateful consistency and conflict complexity
- More difficult testing and operations
- Higher infrastructure and data-transfer cost
- Risk of split brain
- Global deployment/configuration blast radius
- Routing oscillation and overload after site loss
- Active replication spreads corruption

## 30. When to Use It

Good fit:

- Stateless services across AZs
- High availability with strict recovery time
- Global reads and region-owned writes
- Workloads whose updates can merge safely
- Systems mature enough to operate and test multiple sites

Avoid unrestricted multi-writer active-active when business invariants cannot tolerate conflicts and strong cross-site coordination is unacceptable.

## 31. AWS-Oriented Examples

- An Application Load Balancer distributes a stateless service across multiple AZs.
- Route 53 or Global Accelerator routes to healthy regional stacks.
- DynamoDB global tables provide multi-Region replication, but the application still needs conflict/idempotency semantics.
- S3 cross-Region replication supports replicated objects, while versioning/backups protect historical recovery.

AWS services are examples; the architectural decisions remain provider-independent.

## 32. Metrics

Monitor per site and globally:

- Request rate, errors, and latency percentiles
- Routing weights and rejected traffic
- Capacity/saturation and queue depth
- Replication lag and conflict count
- Stale-write/fencing rejection
- Retry and duplicate-operation rate
- Regional data divergence
- Time to evacuate and rebalance

## 33. Testing

Test more than total site loss:

- Loss of one AZ/site/Region
- Network partition with both sides running
- Slow database or partial dependency failure
- Replication lag and conflict
- Stale DNS and long-lived connections
- Peak traffic on surviving capacity
- Bad deployment in one and all sites
- Site recovery, resynchronization, and failback

## 34. Common Misconceptions

- **Both application sites serve traffic, so the database is active-active:** not necessarily.
- **Active-active means no RTO:** detection, rerouting, connections, and overload still take time.
- **Replication means no RPO:** acknowledged writes may not have reached another site.
- **Health routing prevents split brain:** only fencing protects write authority.
- **Two Regions remove every single point of failure:** shared global dependencies can remain.

## 35. Design Checklist

- What exactly is active: compute, reads, writes, or every dependency?
- What is the failure domain: instance, AZ, Region, or cell?
- Who owns each record/write?
- What happens during a network partition?
- Which conflicts are possible and how are they resolved?
- Is every mutating operation idempotent?
- Can survivors absorb peak critical load?
- How are stale writers fenced?
- Are backups isolated from replication?
- Can each site deploy and operate independently?
- Have failover and failback been tested under load?

## 36. Interview Summary

An active-active design keeps multiple sites serving production concurrently. It is straightforward for stateless compute and difficult for shared mutable state. A strong answer separates traffic routing from data-write authority, explains partition behavior, conflict handling, fencing, idempotency, surviving capacity, and recovery. Active-active improves recovery time and utilization but adds consistency and operational complexity.

## 37. Popular Interview Questions

### 1. What is active-active architecture?

Expected answer points:

- Multiple independent sites serve production simultaneously.
- Clarify whether compute, reads, and writes are all active.

### 2. Is a stateless API in two Regions with one primary database fully active-active?

Expected answer points:

- Compute is active-active; write authority is not.
- The primary database remains a dependency and affects failover/RTO.

### 3. Why is stateful active-active difficult?

Expected answer points:

- Concurrent writes, ordering, partitions, conflicts, and split brain.
- Business invariants determine whether reconciliation is safe.

### 4. How do you prevent overselling inventory across active Regions?

Expected answer points:

- Single owner, quorum reservation, or per-Region escrow/quota.
- Do not rely on last-write-wins for a limited resource.

### 5. What is split brain and how do you prevent it?

Expected answer points:

- Multiple nodes/sites incorrectly act as authority.
- Consensus/leases plus fencing tokens rejected by the resource.

### 6. How much spare capacity is needed?

Expected answer points:

- Survivors must absorb critical traffic for the chosen failure scenario.
- Include scale time, quotas, degradation, and load shedding.

### 7. How are conflicts resolved in multi-writer systems?

Expected answer points:

- Domain merge, CRDT, version/last-write-wins, rejection/manual resolution.
- Explain why each is or is not safe for the operation.

### 8. Why are idempotency keys essential?

Expected answer points:

- Timeout, rerouting, retry, and event replay create duplicate execution.
- Deduplicate atomically with the business mutation/result.

### 9. Does active-active replace backups?

Expected answer points:

- No; replication spreads corruption/deletion quickly.
- Keep isolated immutable backups and test restoration.

### 10. What would you test in an active-active design?

Expected answer points:

- Site loss, partition, lag/conflict, stale routes, survivor overload.
- Fencing, bad deployments, reconciliation, and controlled failback.
