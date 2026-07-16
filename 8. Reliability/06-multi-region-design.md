# Multi-Region Design

## 1. What Multi-Region Means

A Multi-Region system deploys workload components, data, or recovery capabilities in more than one geographic cloud Region.

It can be:

- Backup/restore in another Region
- Pilot light
- Warm/hot standby
- Active-active serving traffic
- Region-owned/partitioned workloads

Multi-Region describes location. It does not automatically mean active-active or zero downtime.

## 2. Why Use Multi-Region

Valid drivers include:

- Regional disaster recovery requirement
- Extreme availability target beyond Multi-AZ
- Lower user latency through local serving
- Data residency/sovereignty
- Regional workload isolation/cells
- Business continuity across providers/sites

Most workloads should first use a robust Multi-AZ design. Multi-Region adds large consistency, operational, and cost complexity.

## 3. Problem It Solves

Multi-AZ components still share a Region and some regional/global dependencies.

```mermaid
flowchart LR
    U["Users"] --> A["Region A"]
    A -. "regional disaster" .-> X["Unavailable"]
    U --> B["Region B"]
```

The alternate Region can restore or continue service when Region A is not usable, provided it is independent, current enough, and operationally ready.

## 4. New Problems It Creates

- Higher network latency between Regions
- Asynchronous data lag or synchronous-write latency
- Multi-writer conflicts/split brain
- Global routing and stale DNS/connections
- Duplicated capacity/cost
- Configuration/schema drift
- Cross-region transfer cost
- Harder deployments, testing, observability, security, compliance
- Failover/failback coordination
- Hidden global/shared dependencies

## 5. Choose a Regional Strategy

### Primary + backup

Only recovery points exist in Region B.

### Active-passive

Region A serves; B is pilot light/warm/hot standby.

### Active-active

Both serve; data may be globally writable or region-owned.

### Partitioned active-active

Each tenant/entity has a home Region; both Regions are active for different data.

Partitioned ownership often avoids arbitrary concurrent writes while retaining global availability/latency.

## 6. Reference Architecture

```mermaid
flowchart TB
    U["Global clients"] --> G["Global routing / edge"]
    G --> A["Region A: Multi-AZ app"]
    G --> B["Region B: Multi-AZ app"]
    A --> DA["Data authority/replica A"]
    B --> DB["Data authority/replica B"]
    DA <--> R["Cross-region replication/conflict model"]
    DB <--> R
```

Each Region should itself be Multi-AZ. Multi-Region does not excuse single-AZ design inside each Region.

## 7. Regional Independence

To tolerate Region A failure, Region B should not require Region A for normal failover data-plane service.

Avoid:

- Synchronous API calls back to A
- Source-only identity/secrets/config
- Container artifacts only in A
- One regional queue/event bus used by both
- Primary-only database for every write
- On-premises network path through A
- Global control operation required before any request

## 8. Global Entry and Routing

Options include:

- DNS health/latency/geolocation routing
- Anycast/global accelerator
- CDN/edge routing
- Client endpoint selection
- Application-level home-Region routing

Define:

- Health source and threshold
- Propagation/caching behavior
- Session/connection handling
- Regional capacity
- Fail-open/fail-closed behavior
- Routing during partial dependency failure

## 9. DNS Considerations

DNS is useful but:

- Resolver/client caches delay change.
- Existing connections stay on old endpoint.
- Low TTL increases query traffic and still is not instant.
- Health checker may not see every client path.

Use health-aware global routing with clients that have deadlines/reconnect logic. Fence old write authority so stale routing cannot create conflicting writes.

## 10. Data Replication Choices

### Asynchronous

- Lower write latency
- Region can often operate independently
- Nonzero lag/RPO
- Conflict if both accept writes

### Synchronous across Regions

- Lower acknowledged-data-loss risk for covered failures
- High WAN write latency
- Network partition can block/reduce availability
- Quorum placement and consistency policy are complex

### No shared replication

- Region-owned data/tenants
- Explicit transfer/aggregation events
- Failure can require moving ownership/replaying backups

## 11. CAP/PACELC Trade-Off

During inter-region partition, a multi-writer system must choose behavior:

- Preserve consistency by rejecting writes without quorum/authority.
- Preserve regional write availability and resolve conflicts later.

Even without partition, stronger cross-region consistency adds latency (PACELC). State the business invariant and choose per operation/data type.

## 12. Single-Writer Home Region

Each entity has one write authority:

```text
customer-1 home = Region A
customer-2 home = Region B
```

Requests route to home for writes; reads can use local replicas if staleness permits.

Benefits:

- Avoids normal concurrent conflicts per entity.
- Distributes load globally.

Costs:

- Remote writes for traveling users.
- Ownership migration/failover needs fencing and catch-up.

## 13. Globally Active Multi-Writer

Both Regions accept writes to same logical data.

Requires conflict semantics:

- Last-writer-wins with reliable version/time assumptions
- Conditional version and reject/retry
- CRDT/commutative merge
- Operation/event deduplication
- Domain-specific merge/manual review
- Strong global quorum

Do not use last-writer-wins for money/inventory without proving invariant safety.

## 14. Conflict Examples

### Profile bio

Last-writer-wins or version merge may be acceptable.

### Shopping cart

Set-union/quantity operations can merge with business rules.

### Account balance

Concurrent overwrite is unsafe; use ledger/escrow/strong authority.

### Inventory

Use home authority, regional allocation/escrow, reservation, or quorum to prevent oversell.

Conflict policy is a domain decision, not merely a database toggle.

## 15. Global IDs and Idempotency

Generate collision-safe identifiers without one regional sequence bottleneck:

- UUID/ULID-like IDs
- Region/worker/time-safe schemes
- Database service global identifiers

Every cross-region retried operation/event should have stable idempotency/event ID. Region failover can replay requests whose result is unknown.

## 16. Event and Queue Design

Decide:

- Regional queues with cross-region event replication
- One event log per Region plus aggregator
- Global service where supported
- Consumer ownership and failover checkpoints
- Duplicate/order behavior
- DLQ/replay location

Avoid synchronous cross-region request chains when asynchronous propagation meets business needs.

## 17. Cross-Region Ordering

There is generally no simple total order across independent regional producers.

Use:

- Per-entity home Region/partition
- Aggregate sequence/version
- Causation IDs
- Vector/logical clocks where justified
- State-based conditional updates

Wall-clock timestamps are insufficient because of skew and concurrent writes.

## 18. Database Patterns

- Primary in A, async read/DR replica in B
- Managed global database with one writer and regional readers
- Global multi-writer table with defined conflict behavior
- Application-sharded home Region
- Event-sourced regional streams with projections

Evaluate exact consistency, failover, conflict, lag, schema, backup, and failback semantics of the chosen database.

## 19. Object Storage

Cross-region object replication is normally asynchronous.

Design:

- Immutable versioned keys
- Replication status/lag
- Destination KMS/policy/ownership
- Delete-marker/version behavior
- Existing-object backfill
- Current-pointer metadata
- Failover/failback authority

Replication does not replace protected versioned backups.

## 20. Cache Strategy

Keep caches regional:

- Populate from regional authoritative/replicated source.
- Do not synchronously replicate every cache entry globally.
- Include version/TTL.
- Plan cold-cache surge after failover.

Global cache invalidation can lag; critical decisions query authoritative state.

## 21. Session Strategy

Options:

- Stateless signed session usable in both Regions
- Globally replicated session store with lag semantics
- Home-Region session routing
- Re-authentication after regional loss

Ensure signing/encryption keys exist and rotate safely in all Regions. Do not encode region-only backend references without migration.

## 22. Deployment and Schema Compatibility

Multi-Region rolling deployments can run different versions longer.

Use:

- Backward/forward-compatible APIs/events/schemas
- Same artifact promotion pipeline
- One Region/cell canary
- Automated drift comparison
- Feature flags with safe defaults
- Database migration expand/backfill/contract

A bad global deployment is a correlated failure across every Region.

## 23. Configuration and Secrets

Replicate/version:

- Runtime configuration
- Secrets/certificates
- IAM roles/policies
- KMS keys/grants
- DNS/edge configuration
- Service discovery

Define source of truth and propagation delay. Region B must operate if A's configuration system is down.

## 24. External Dependencies

Check whether third parties support:

- Both regional source IPs/allow lists
- Regional endpoints and capacity
- Idempotency across regional callers
- Data residency
- Callback/webhook routing after failover
- DNS/certificate changes

A single-region payment/provider/on-premises path can limit the whole design.

## 25. Data Residency

Multi-Region may be required or constrained by law/contracts.

Design:

- Which fields may cross borders?
- Regional storage/backup/log/analytics boundaries?
- Encryption/key ownership?
- Support/operator access location?
- Deletion and subject requests across replicas?
- Metadata versus payload movement?

Latency routing must not violate residency policy.

## 26. Capacity Model

### Active-active

Each Region must absorb redistributed traffic after one fails, or degradation/load shedding must preserve priority workflows.

### Active-passive

Standby must be pre-sized or scale within RTO and quotas.

Include:

- Peak traffic
- Retry surge
- Replication/backlog catch-up
- Cold cache
- Regional differences

## 27. Control Plane and Static Readiness

Low-RTO designs pre-create:

- Networks/subnets/routes/endpoints
- Load balancers/certificates
- IAM roles/KMS grants
- Database replicas
- Minimum compute/capacity
- Monitoring and alarms
- Quota headroom

Do not make emergency recovery depend on first-time deployment of every resource.

## 28. Partial Regional Failure

Region can be partially impaired:

- Database slow, compute healthy
- One service API unavailable
- Some AZs affected
- Internet path impaired for one geography

Whole-Region failover can be worse than local degradation. Define component/application/dependency-graph failover and safe combinations.

## 29. Split Brain and Fencing

During partition, Region A may still serve some clients after B is promoted.

Use:

- Single write authority/epoch
- Quorum/lease
- Conditional write fencing token
- Global routing plus storage enforcement
- Disable old credentials/replication direction where needed

Routing alone cannot guarantee old writers stopped.

## 30. Failover Procedure

1. Confirm business/regional impact.
2. Assess destination health, capacity, lag, consistency.
3. Decide/approve possible data loss.
4. Fence old write authority.
5. Promote/restore destination data.
6. Scale/enable services in dependency order.
7. Validate critical journeys.
8. Shift global routing.
9. Monitor and reconcile.

Automate repeatable steps and include the decision time in RTO.

## 31. Failback

After Region A returns:

- Treat Region B as current authority.
- Rebuild/catch A up from B.
- Resolve divergent writes.
- Restore replication direction.
- Validate configurations/data.
- Shift traffic gradually with fencing.

Do not assume old primary is safe/current merely because infrastructure recovered.

## 32. Observability

Monitor per Region and globally:

- User journey availability/latency
- Traffic distribution/routing health
- Capacity/saturation/quotas
- Replication lag/conflicts
- Last applied event/transaction position
- Data divergence/reconciliation
- Config/artifact/schema versions
- Dependency health
- Cross-region transfer/cost
- Failover/failback milestones

Central observability must remain accessible if one Region fails.

## 33. Testing

- Route controlled traffic to each Region continuously.
- Test loss of primary Region/data path.
- Simulate replication lag/network partition.
- Run peak load in surviving Region.
- Verify stale DNS/long-lived clients.
- Exercise split-brain fencing.
- Test missing secret/key/artifact/quota.
- Recover from backup when both replicas are corrupt.
- Test failback and conflict reconciliation.

## 34. AWS Examples

- Route 53 health/latency/geolocation routing
- AWS Global Accelerator anycast traffic routing
- CloudFront edge delivery/origin failover patterns
- Aurora Global Database, RDS cross-region replicas, DynamoDB Global Tables depending data model
- S3 cross-region replication
- AWS Backup cross-region/account copies
- Multi-region infrastructure pipelines and regional observability

Exact product guarantees must be checked against current documentation.

## 35. Cost and Complexity

Costs include:

- Duplicate compute/database/storage
- Cross-region replication/transfer
- Global routing/observability/security
- Licenses and backup copies
- Lower utilization from failover headroom
- Engineering/testing/on-call complexity
- Slower releases and schema coordination

Multi-Region can reduce one failure class while increasing software/operational failure probability if poorly managed.

## 36. Failure Scenarios

### Region B application is healthy but KMS key missing

Replicated data is unreadable. Replicate/create destination keys and test decrypt permissions.

### Both Regions accept inventory writes during partition

Oversell/conflict. Use single authority, escrow allocation, or strong quorum/domain-safe merge.

### Global routing moves traffic but B overloads

Insufficient static capacity/quota/cold-cache planning. Shed/degrade and pre-size/test.

### Queue events replicate twice/out of order

Use event IDs/idempotent consumers/entity versions and defined regional ownership.

### A bad release breaks both Regions

Stagger canary, compatibility, independent rollback, and change isolation.

### Failback loses B writes

A was not rebuilt from current authority. Reverse replicate/reconcile before switch.

## 37. Advantages

- Regional disaster recovery
- Potential lower global user latency
- Geographic/data-residency placement
- Regional fault isolation/cells
- Very low RTO possible with ready capacity

## 38. Limitations and New Problems

- Data consistency/conflict/lag
- WAN latency and transfer cost
- More infrastructure and operational surface
- Split brain/failback complexity
- Drift and correlated deployments
- Harder testing and observability
- Hidden global dependencies
- Higher total cost

## 39. Common Misconceptions

### "Multi-Region is always more reliable"

It can introduce conflicts, drift, and operational failures. Use only for clear requirements and test it.

### "Active-active means both Regions write every record"

It can be region-owned/partitioned while both actively serve their own entities.

### "Cross-region replica means zero RPO"

Most remote replication is asynchronous unless explicitly designed otherwise.

### "DNS routing prevents split brain"

Cached clients/old endpoints can write; enforce authority/fencing at data layer.

### "Multi-Region replaces Multi-AZ"

Each active/standby Region should still tolerate routine zonal failures.

## 40. Design Checklist

- Explicit driver: regional DR, latency, residency, isolation?
- Why Multi-AZ alone is insufficient?
- Backup/pilot/warm/hot/active-active strategy?
- Each Region independently Multi-AZ?
- Global routing health, caching, connections?
- Per-entity write authority or multi-writer conflict model?
- Sync/async replication and measured RPO/lag?
- IDs, idempotency, event order/dedup?
- Data residency/security/KMS/identity/secrets?
- Regional queues/caches/object/current pointers?
- Artifacts/IaC/schema/config drift controls?
- Third-party/on-premises dependencies in both Regions?
- Existing capacity/quota under loss and cold-cache/retry load?
- Split-brain fencing and failover unit?
- Backups for logical corruption?
- Regular failover/failback/conflict game day?

## 41. Official References

- [AWS multi-Region requirements guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-multi-region-fundamentals/fundamental-1.html)
- [AWS multi-Region operational readiness](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-multi-region-fundamentals/fundamental-4.html)
- [AWS Well-Architected location selection](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_fault_isolation_select_location.html)

## 42. Interview Summary

Multi-Region deploys recovery or active workload capabilities in separate Regions for regional DR, extreme availability, latency, residency, or isolation. First choose backup/pilot/warm/hot/active strategy and a write authority model. Asynchronous replication lowers latency but has lag/RPO; synchronous global consistency raises latency and can reject writes during partitions. Prefer single home Region per entity or domain-safe conflict semantics over blind multi-writer updates. Make each Region Multi-AZ and independently operable with routing, identity, keys, artifacts, queues, dependencies, quotas, capacity, observability, backups, fencing, and tested failover/failback.

## 43. Popular Interview Questions

### 1. When is Multi-Region justified?

Expected answer points:

- Regional disaster/extreme availability, global latency, residency or isolation requirements.
- First determine whether Multi-AZ meets goals; weigh cost/complexity.

### 2. Does Multi-Region mean active-active?

Expected answer points:

- No; backup/restore, pilot light, warm/hot standby and active-active are options.
- Location and serving mode are separate decisions.

### 3. How do you manage multi-region writes?

Expected answer points:

- Single home authority/partitioned ownership, strong quorum, or domain-specific conflict merge.
- Stable IDs, versions, idempotency and fencing.

### 4. Async versus sync cross-region replication?

Expected answer points:

- Async lower latency/greater partition availability but lag/data loss/conflicts.
- Sync lower covered RPO but WAN latency and partition unavailability/quorum complexity.

### 5. How do you prevent split brain?

Expected answer points:

- Quorum/lease/single epoch and conditional fencing at storage.
- Routing alone is insufficient due to cached/stale clients.

### 6. What hidden dependencies break regional DR?

Expected answer points:

- Identity, KMS/secrets, artifact registry, config, DNS, queues, on-prem/third party, quotas.
- Region must operate without primary data plane.

### 7. How do you route global users?

Expected answer points:

- DNS/anycast/CDN/client routing with health and home/data residency policy.
- Account for caches/connections and destination capacity.

### 8. Why retain backups in active-active?

Expected answer points:

- Replication copies corruption/deletion/ransomware across sites.
- Historical immutable clean recovery remains necessary.

### 9. How do you test Multi-Region?

Expected answer points:

- Regional loss/partition/lag, peak surviving capacity, routing/stale clients, conflicts/fencing.
- Missing keys/dependencies, backup recovery, failback/reconciliation.

### 10. What is difficult about failback?

Expected answer points:

- DR Region now holds newest authority; old Region may diverge/stale.
- Rebuild/reverse replicate, resolve conflicts, validate, fence and switch gradually.

