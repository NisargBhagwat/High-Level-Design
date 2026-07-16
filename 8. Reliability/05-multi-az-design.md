# Multi-AZ Design

## 1. What an Availability Zone Is

An Availability Zone (AZ) is an isolated infrastructure location within an AWS Region, designed with independent power, cooling, and physical infrastructure while connected to other AZs through regional networking.

AZs are failure-isolation boundaries, not merely labels for subnets.

## 2. What Multi-AZ Means

A Multi-AZ workload distributes critical components and data across two or more Availability Zones in one Region so failure of one zone does not stop the business capability.

```mermaid
flowchart TB
    U["Users"] --> LB["Regional load balancer"]
    LB --> A["App fleet AZ A"]
    LB --> B["App fleet AZ B"]
    LB --> C["App fleet AZ C"]
    A --> DB["Multi-AZ data layer"]
    B --> DB
    C --> DB
```

## 3. Problem Before Multi-AZ

Single-AZ design:

```text
AZ network/power/capacity failure -> compute + database + NAT fail together
```

Multiple instances in the same AZ protect against instance failure but share zonal dependencies.

Multi-AZ removes the AZ as a single point of failure for components designed and provisioned across zones.

## 4. Multi-AZ Versus Multi-Region

| Multi-AZ | Multi-Region |
|---|---|
| One Region, several AZs | Several Regions |
| Low inter-AZ latency | Higher inter-region latency |
| Common HA baseline | Extreme availability/DR/residency/global latency |
| Simpler data consistency | Harder replication/conflicts |
| Regional services/control boundary shared | More autonomous but more complex/costly |

AWS guidance notes most availability goals can be met using Multi-AZ; use Multi-Region for explicit broader requirements.

## 5. Stateless Application Tier

```mermaid
flowchart LR
    LB["Load balancer"] --> A1["AZ A instances"]
    LB --> B1["AZ B instances"]
    LB --> C1["AZ C instances"]
```

Requirements:

- Instances do not hold unique local state.
- Deployment spreads evenly across zones.
- Load balancer performs target health routing.
- Auto Scaling/orchestrator maintains per-zone instances.
- Session/file state lives in resilient shared services or can be recreated.

## 6. Why Three AZs Are Often Useful

With three zones, the service can lose one while retaining two independent locations, often useful for quorum and maintenance.

Two AZs can provide redundancy, but after one fails only one remains and quorum designs need an external witness/tie-breaker.

The correct count depends on Region/service support, cost, capacity, quorum, and business target.

## 7. Static Stability

A statically stable Multi-AZ service already has enough capacity in healthy zones to handle peak after one AZ is removed.

For three equal zones tolerating one loss:

```text
normal total capacity >= peak load * 3 / 2
```

This means each zone is not normally run at its maximum. Autoscaling can heal later, but immediate availability does not depend on launching capacity during failure.

## 8. Zonal Capacity Balance

Even instance counts are not enough if:

- Instance types/capacity differ.
- One zone receives more traffic.
- One zone has slower downstream path.
- Deployments temporarily remove capacity.

Measure tested goodput per zone and ensure any allowed surviving set meets workload plus retry/backlog demand.

## 9. Load Balancer Health

The load balancer should stop routing to unhealthy targets.

Health checks should:

- Detect inability to serve critical request path.
- Avoid optional shared dependency that would remove every zone.
- Use thresholds/hysteresis.
- Expose zone-specific failures.
- Recover gradually to avoid flapping.

A process returning `200` while its thread/connection pool is exhausted is not ready.

## 10. Zonal Evacuation

Sometimes targets are individually healthy but an AZ network/dependency is impaired.

Zonal evacuation shifts traffic away from the zone at a higher level.

Design:

- Evidence and authorization
- Capacity in remaining zones
- Load balancer/routing controls
- Database/session implications
- Retry surge protection
- Re-entry criteria and gradual return

## 11. Zonal Independence

Avoid hidden shared dependencies:

- One NAT gateway in AZ A for all zones
- One self-managed DNS/proxy instance
- One EBS volume/local file system
- One cache node
- One deployment controller required for data plane
- One certificate/key endpoint with no resilient path

Each zone should have independent critical networking/compute paths where architecture requires it.

## 12. Subnet Design

Create application/data/public/private subnets in each used AZ as needed.

Ensure:

- Route tables are correct per zone.
- IP address capacity remains during scale/failover.
- Security policies are symmetric.
- Load balancer has subnets/targets across zones.
- Private endpoints/NAT/egress do not create cross-zone single points.

Running out of subnet IPs can block failover scaling despite healthy compute quotas.

## 13. NAT and Egress

If private workloads require internet/third-party access, a single zonal NAT path can create cross-AZ dependency and transfer cost.

Common design uses a NAT gateway or resilient egress path per AZ with local routes.

Also test:

- Partner IP allow lists for every egress IP
- NAT port/capacity limits
- DNS and endpoint failover
- Cost of cross-zone paths

## 14. Stateful Session Design

Do not keep authoritative session only in one app instance.

Options:

- Stateless token for suitable minimal claims
- Multi-AZ session store
- Database-backed session
- Accept re-authentication

Sticky sessions can reduce cache misses but should not make one zone required.

## 15. File and Object Storage

- EBS is zonal; attach to compute in same AZ. Use database/application replication or snapshots for other zones.
- EFS Regional provides multi-AZ file access according to service design; use mount targets in relevant AZs.
- S3 is a regional object service designed across multiple AZs for applicable classes; One Zone classes have different boundaries.

Know whether the selected service/class is zonal, regional, or one-zone.

## 16. Database Multi-AZ Patterns

### Active-passive primary/standby

```mermaid
flowchart LR
    P["Primary DB AZ A"] -->|"synchronous/managed replication"| S["Standby DB AZ B"]
    C["Clients"] --> P
    C -. "after promotion" .-> S
```

### Distributed/quorum database

Replicas span three AZs and a quorum commits/elects leaders.

### Application-managed replication

Each database node has zonal storage; database coordinates replicas, failover, and consistency.

Exact guarantees depend on engine/service.

## 17. RDS Multi-AZ Versus Read Replica

Conceptually:

- Multi-AZ standby is primarily for availability/failover and may not be a normal read-scaling target depending on deployment option.
- Read replica is primarily an asynchronously replicated read target and can sometimes be promoted, with lag/RPO implications.

AWS offers several database deployment models; check exact current service/engine behavior rather than treating all replicas alike.

## 18. Quorum Across AZs

With three replicas in three zones, a majority quorum can tolerate one zone loss:

```text
3 replicas -> quorum 2 -> one unavailable, two can progress
```

Trade-off:

- Write latency includes inter-AZ quorum path.
- Correlated overload/network failure can remove quorum.
- Placement/witness and leader distribution matter.

Quorum protects consistency/leadership under defined failures; backups still protect historical state.

## 19. Cache Multi-AZ

Cache choices:

- Cluster replicas across AZs with automatic failover.
- Partition/shard replicas across zones.
- Treat cache as disposable and warm from source.

After zone loss, cache capacity drops and misses surge to database. Provision remaining cache and database for cold-cache failover or degrade/load shed.

## 20. Queue and Stream Multi-AZ

Managed regional messaging services can replicate across AZs according to service design.

For self-managed brokers:

- Place replicas/quorum across zones.
- Ensure partition replica factor/leader election.
- Size inter-AZ traffic.
- Avoid losing quorum during maintenance plus AZ failure.
- Test consumer rebalance/backlog recovery.

## 21. Deployment Strategy

Avoid simultaneous correlated failure:

- Deploy one zone/cell at a time.
- Canary before broad rollout.
- Keep minimum healthy capacity.
- Stop/rollback on zone-specific errors.
- Separate deployment control from data plane.

A bad application version deployed everywhere can defeat perfect infrastructure redundancy.

## 22. Schema and Configuration Changes

Use backward/forward-compatible rollout:

1. Add compatible schema/config support.
2. Deploy readers/writers gradually across zones.
3. Migrate/backfill.
4. Remove old behavior later.

Avoid configuration pushed simultaneously to every zone. Validate and stagger.

## 23. Cross-AZ Traffic and Cost

Multi-AZ can add:

- Inter-AZ data transfer cost
- Database replication traffic
- Cross-zone load balancing
- Cross-AZ cache/file access
- Additional latency

Prefer local-zone endpoints/replicas where semantics permit, but never trade away redundancy silently for cost.

## 24. Failure Detection by Zone

Aggregate metrics can hide one failing zone.

Break down:

- Requests/errors/timeouts/latency by client and target AZ
- Capacity/saturation per zone
- Database/cache node health and replica lag
- Network/egress dependency by zone
- Synthetic checks from multiple zones

Use enough dimensions to detect gray zonal failure without uncontrolled metric cardinality.

## 25. Retry Behavior During AZ Loss

When one third of capacity disappears, retries can add load exactly when capacity is reduced.

Use:

- Fast connection/read timeouts within end-to-end deadline
- Retry different healthy endpoint where supported
- One retry layer
- Backoff/jitter and retry budget
- Circuit breaker
- Rate limiting/load shedding
- Idempotency

## 26. Graceful Degradation

During AZ loss:

- Disable expensive recommendations.
- Serve stale cached product data.
- Queue noncritical email/analytics.
- Protect checkout/login capacity.
- Reduce background workers competing for database.

Define these modes before incident and test them.

## 27. Multi-AZ Does Not Replace Backup

All zones can contain:

- Deleted records
- Corrupt schema/data
- Ransomware
- Bad deployment
- Compromised credentials

Keep protected historical backups and point-in-time recovery.

## 28. Multi-AZ Does Not Guarantee Regional Survival

AZ independence covers many infrastructure failures, but a Region-wide service/control/network event or account/security disaster can affect all AZs.

Use Multi-Region only when business requirement justifies its cost/complexity, and maintain backups outside the shared boundary.

## 29. Testing

Test:

- Terminate instances in one zone.
- Remove zone from load balancer.
- Block zonal network/dependency.
- Fail database/cache leader in one zone.
- Lose NAT/egress path.
- Cold-cache/retry surge.
- Deploy while one AZ is unavailable.
- Run at peak with only remaining zones.
- Reintroduce zone gradually.

## 30. Observability

Track:

- Distribution of traffic/instances/tasks by zone
- Tested/available capacity per zone
- Cross-zone error and latency
- Data replica/leader placement and lag
- Quorum health
- Cross-AZ bytes/cost
- IP/subnet/quota headroom
- Evacuation state and recovery time
- Cache miss/database load after loss
- Customer SLO by zone

## 31. AWS Reference Architecture

```mermaid
flowchart TB
    R53["Route 53 / regional endpoint"] --> ALB["Application Load Balancer"]
    ALB --> A["ECS/EC2 tasks AZ A"]
    ALB --> B["ECS/EC2 tasks AZ B"]
    ALB --> C["ECS/EC2 tasks AZ C"]
    A --> DB["RDS/Aurora Multi-AZ"]
    B --> DB
    C --> DB
    A --> CACHE["Multi-AZ cache"]
    B --> CACHE
    C --> CACHE
    A --> S3["Regional S3"]
    B --> S3
    C --> S3
```

Service choices depend on workload; the pattern is zone-independent capacity and data paths.

## 32. Failure Scenarios

### All instances were accidentally scheduled in one AZ

Architecture diagram said Multi-AZ but placement constraints/capacity did not. Enforce and monitor distribution.

### One AZ fails and remaining servers overload

No static headroom/load test. Pre-provision or rapidly shed/degrade; fix capacity model.

### App survives but database does not

Data layer was single-AZ. Use supported Multi-AZ replication/failover/quorum and backups.

### Database fails over but clients keep stale connections

Use driver endpoint/discovery, connection timeout/retry/idempotency, and pool refresh.

### One NAT failure breaks all zones

Route tables sent all egress through one zonal gateway. Use independent per-zone paths.

### Cache failover causes database outage

Cold-cache stampede. Capacity plan, request coalescing, gradual warming, rate/load shedding.

## 33. Advantages

- Removes single-AZ infrastructure dependency
- Low-latency regional redundancy
- Fast automated local failover
- Simpler than Multi-Region consistency/operations
- Supports maintenance and rolling deployment

## 34. Limitations and New Problems

- Additional capacity and cross-AZ cost
- Data replication/quorum complexity
- Zonal placement and hidden dependency risk
- Reduced capacity/retry surge after failure
- Correlated software/config/account/Region failures remain
- Need protected backups and game days

## 35. Common Misconceptions

### "Two instances means Multi-AZ"

Only if placed in independent zones with all critical dependencies redundant.

### "Autoscaling will replace failed-zone capacity immediately"

Control plane, quota, image startup, subnet IP, and regional capacity can delay it; keep static headroom.

### "Multi-AZ means no downtime"

Detection, promotion, connection reset, retry, and overload can cause interruption.

### "Regional services are always Multi-AZ in every class/mode"

Check exact service and storage/deployment class; one-zone options exist.

### "Multi-AZ protects against bad writes"

Replicas contain logical corruption; use backup/PITR and safe deployments.

## 36. Design Checklist

- Which components and dependencies are zonal/regional?
- Two or three+ AZs and why?
- Enforced even placement and per-zone health?
- Existing capacity after one zone loss at peak?
- Load balancer readiness and zonal evacuation?
- Subnet IP, routes, NAT/egress, endpoints per zone?
- Stateless sessions/files or resilient shared state?
- Database replication/quorum, failover, connection behavior?
- Cache cold-start and queue/broker placement?
- Cross-AZ latency, traffic, and cost?
- Staggered deployments/schema/config changes?
- Retry/circuit/degradation/load-shedding during reduced capacity?
- Backup/PITR and regional-disaster strategy?
- Peak game day with AZ removal and re-entry?

## 37. Official References

- [AWS Well-Architected location selection](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_fault_isolation_select_location.html)
- [Static stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)
- [AWS Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)

## 38. Interview Summary

Multi-AZ distributes every critical application and data dependency across independent zones in one Region. Stateless fleets run behind health-aware load balancing, data uses standby/quorum/replicated regional services, and networking/egress/session/cache paths avoid a single zone. Keep enough already-running capacity for peak after one AZ loss; autoscaling is healing, not the immediate survival plan. Monitor and test per-zone health, placement, quorum, cold-cache and retry surges, connection recovery, and re-entry. Multi-AZ handles normal infrastructure isolation but not logical corruption or every regional/account failure, so backups and justified DR remain necessary.

## 39. Popular Interview Questions

### 1. What is Multi-AZ architecture?

Expected answer points:

- Critical compute/data/network components distributed across independent zones in one Region.
- Survive one zone failure with health routing, replication and capacity.

### 2. Multi-AZ versus Multi-Region?

Expected answer points:

- Multi-AZ is regional HA with low latency/simpler consistency.
- Multi-Region addresses broader failures/latency/residency at greater cost/complexity.

### 3. What is static stability?

Expected answer points:

- Remaining zones handle traffic with existing resources, no immediate control-plane scaling.
- Provision headroom and test peak with one AZ removed.

### 4. Why are multiple instances in one AZ insufficient?

Expected answer points:

- Share power/network/zonal services/failure domain.
- Need independent placement and dependencies.

### 5. How do you make the database Multi-AZ?

Expected answer points:

- Primary/standby synchronous or distributed quorum/application replication across zones.
- Promotion/fencing, connection recovery, lag/consistency and backups.

### 6. Why might a Multi-AZ app still fail after AZ loss?

Expected answer points:

- Insufficient remaining capacity, single-AZ DB/NAT/cache, stale sessions, retries/cold cache, hidden dependency.
- Validate full dependency graph.

### 7. Two AZs versus three AZs?

Expected answer points:

- Three retain two locations after one loss and support majority quorum naturally.
- Cost/service/Region support and workload determine choice.

### 8. How do retries affect AZ failover?

Expected answer points:

- Amplify load while capacity is reduced.
- Deadline, bounded jittered retry, idempotency, circuit/load shedding and headroom.

### 9. Does Multi-AZ replace backup?

Expected answer points:

- No; deletion, corruption, ransomware, bad deployment replicate.
- Protected historical backup/PITR remains.

### 10. How do you test Multi-AZ readiness?

Expected answer points:

- Remove/isolate a zone at peak, fail stateful leaders/egress, observe retries/cold cache.
- Validate RTO, capacity, data, user journey and gradual re-entry.

