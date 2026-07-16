# Active-Passive Architecture

## 1. Definition

In an active-passive architecture, one site is the current production authority while another is prepared to take over after failure or planned switchover.

The passive side may be cold, pilot light, warm, or hot. "Passive" does not necessarily mean powered off; it means it does not normally own the protected production workload.

## 2. Why It Exists

A single production site has no ready replacement. Restoring infrastructure, software, configuration, and data from scratch can take too long.

Active-passive adds a controlled alternate while keeping one clear writer/authority. It is often chosen when state consistency is more important than serving writes from every site.

## 3. What It Solves

- Site or Region recovery without building everything during the incident
- Clear ownership that reduces concurrent-write conflicts
- Planned maintenance through switchover
- Simpler application semantics than unrestricted active-active
- A range of cost versus recovery-time choices

## 4. Reference Architecture

```mermaid
flowchart TB
    U["Clients"] --> R["Router"]
    R --> A["Active site"]
    R -. "after failover" .-> P["Passive site"]
    A --> D1["Primary data"]
    D1 -->|"replication"| D2["Standby data"]
    P --> D2
    C["Orchestrator/runbook"] --> R
    C --> D2
```

Failover normally includes data promotion, application readiness, dependency checks, routing, and verification.

## 5. Passive Readiness Levels

### Backup and restore

Infrastructure/data is reconstructed from backups. Lowest steady cost, longest RTO.

### Pilot light

Critical data and a minimal core are continuously present; most compute scales or deploys during recovery.

### Warm standby

A smaller functional stack runs continuously and scales up during failover.

### Hot standby

A production-capable stack is ready with near-full capacity and current data. Fastest failover, highest cost.

These labels are useful only when backed by measured RTO/RPO.

## 6. Active-Passive vs Backup

A standby improves availability by taking over quickly. A backup preserves historical data for restoration.

A standby can replicate accidental deletion or corruption immediately. Therefore, active-passive still requires isolated backups and point-in-time recovery.

## 7. Data Replication

### Synchronous replication

The write is acknowledged after the required standby copy confirms it.

- Lower RPO for covered failures
- Higher latency
- May reduce availability during partition

### Asynchronous replication

The active acknowledges before the passive receives the write.

- Lower latency and looser coupling
- Replication lag creates nonzero RPO
- Promotion must choose a safe replay/cutoff point

State the actual acknowledgment boundary, not just "replicated."

## 8. Standby Readiness

A standby is ready only if all required elements are ready:

- Recent, recoverable data
- Compatible application and schema
- Configuration, secrets, and encryption keys
- Network routes, certificates, and DNS
- Identity and authorization dependencies
- Artifacts and deployment automation
- Capacity and service quotas
- Operational permissions and runbook

A database replica alone is not a complete standby system.

## 9. Standby Drift

Because passive infrastructure receives little production traffic, it can silently drift:

- Old software/configuration
- Missing secret or certificate rotation
- Schema incompatibility
- Insufficient quota/capacity
- Broken network policy
- Expired credentials
- Restore/replication errors

Continuously validate the standby and perform planned switchovers.

## 10. Detection and Decision

Automatic failover is appropriate only when health signals and promotion are trustworthy.

Questions include:

- Is the active truly unavailable or merely slow?
- Is failure local to one operation/dependency?
- Is the passive healthy and current enough?
- Can it absorb traffic?
- Will promotion violate RPO or create split brain?
- Who has authority to initiate failover?

False failover can be worse than a brief outage.

## 11. Failover Sequence

```mermaid
sequenceDiagram
    participant M as Monitor
    participant O as Orchestrator
    participant A as Active
    participant P as Passive
    participant R as Router
    M->>O: Failure threshold reached
    O->>A: Fence old authority
    O->>P: Apply logs and validate
    O->>P: Promote and scale
    O->>R: Route traffic to new active
    O->>P: Verify business operations
```

Exact order depends on whether the old active is reachable, but preventing two writers is mandatory.

## 12. Fencing

Promotion must revoke the old active's ability to mutate protected state.

Possible mechanisms:

- Consensus-backed leader term
- Fencing token/epoch checked by storage
- Storage lease
- Network isolation plus authoritative generation check
- Managed database promotion protocol

DNS change or removing a load-balancer target is not enough because existing connections can remain.

## 13. Split Brain

Split brain occurs if active and passive both accept writes without a safe multi-writer protocol.

It commonly arises when:

- Network partition looks like node failure
- Promotion happens before fencing
- Old active recovers with stale authority
- Two operators run conflicting procedures

Use one orchestrator/authority, quorum where appropriate, monotonic terms, and storage-enforced fencing.

## 14. Capacity

Passive capacity choices affect RTO:

- Full capacity: expensive but immediately ready
- Reduced capacity: scale-up time and quota risk
- No compute: deployment/provisioning dominates recovery

Autoscaling is not instant. Images, nodes, connections, caches, JIT/runtime warmup, and downstream limits can delay recovery.

## 15. Static Stability

A statically stable design already has enough capacity and dependencies to survive the planned failure without requiring emergency control-plane actions.

Where practical:

- Pre-provision critical capacity
- Reserve addresses/certificates/quotas
- Keep artifacts and keys local
- Avoid a failover path that depends on the failed site

## 16. Read Traffic on Passive

A standby may serve stale-tolerant reads while remaining passive for writes. This improves utilization but changes the design:

- Replication lag becomes user-visible.
- Read-your-writes may require routing to active.
- Failover load assumptions must include current reads.
- Heavy reads can delay replication.

Be precise: active-read/passive-write is not fully idle standby.

## 17. Routing

Failover routing may use:

- Load-balancer target change
- Service discovery update
- DNS failover
- Anycast/global traffic manager
- Client endpoint selection

Account for DNS caching, existing TCP connections, connection pools, mobile clients, and retries to the old endpoint.

## 18. Sessions

Site-local sessions can log users out or fail after switchover. Options:

- Signed short-lived access tokens
- Replicated session store
- Durable home-store with a fallback
- Accept reauthentication as an explicit degradation

Do not let session replication become a hidden blocker for critical operations.

## 19. Queues and In-Flight Work

During failover, some work is uncertain:

- Request completed but response was lost
- Message was processed but acknowledgment failed
- Scheduler fired in both sites
- Active produced events not yet replicated

Use idempotency, durable checkpoints, leases for schedulers, deduplication, and reconciliation reports.

## 20. Planned Switchover

A switchover is a controlled role reversal while both sites are healthy:

1. Validate passive readiness and capacity.
2. Quiesce or drain writes if required.
3. Wait for replication/catch-up.
4. Fence old active.
5. Promote passive.
6. Move traffic gradually.
7. Verify and establish the former active as standby.

Regular switchovers expose drift before a real emergency.

## 21. Failback

After failover, the passive is now authoritative. The recovered old site may be stale or divergent.

Safe failback usually means:

- Rebuild or re-seed the old site from the new authority
- Reapply compatible logs/events
- Validate data and dependencies
- Establish replication in the reverse direction
- Perform a planned switchover later

Do not automatically turn the old primary back on as writer.

## 22. Regional vs Zonal Active-Passive

The pattern can protect different boundaries:

- Process/instance standby
- Database standby in another AZ
- Complete application standby in another Region
- On-premises to cloud recovery

RTO, RPO, cost, latency, and operational complexity depend on the boundary.

## 23. Partial Failures

Do not promote an entire Region for every localized failure. Prefer targeted responses when safe:

- Replace one instance
- Fail over one database partition
- Circuit-break one dependency
- Disable an optional feature
- Shift only affected tenants or operations

Broad failover increases blast radius and can overload the destination.

## 24. Deployment and Schema Compatibility

Active and passive can run different versions. Ensure:

- Backward/forward-compatible database changes
- Compatible event contracts
- Identical infrastructure intent
- Versioned configuration
- Artifacts available in both sites
- Safe rollback and roll-forward

Schema drift can turn promotion into an unrecoverable incident.

## 25. Security and Keys

The standby needs access to required keys and secrets without weakening isolation.

- Replicate or independently provision keys according to policy.
- Test decryption in the recovery site.
- Separate backup credentials from application credentials.
- Ensure break-glass roles work and are audited.
- Keep certificate and secret rotations synchronized.

## 26. Observability

Monitor:

- Active and passive health independently
- Replication lag and last durable position
- Restore/replay failures
- Standby capacity and quota
- Configuration/schema version drift
- Recovery automation age and test result
- Promotion/fencing events
- Actual RTO/RPO from exercises

A green active site does not prove standby readiness.

## 27. Testing

Test:

- Active process/AZ/Region loss
- Network partition where old active still runs
- Maximum expected replication lag
- Failed or partial promotion
- Peak load after promotion
- Missing secret, key, image, quota, or dependency
- Stale clients and existing connections
- In-flight writes/events and duplicate handling
- Rebuild and failback

Use game days and scheduled switchovers, not only document reviews.

## 28. Advantages

- Simpler write consistency than unrestricted active-active
- Clear authority and conflict avoidance
- Flexible cost/RTO choices
- Suitable for stateful databases and legacy systems
- Easier controlled failover and reconciliation model

## 29. Limitations and New Problems

- Failover/promotion time
- Passive capacity cost and poor utilization
- Standby drift and cold components
- Replication lag/data loss
- Split-brain risk
- Destination overload
- Failback complexity

## 30. When to Use It

Good fit:

- A workload requires one clear writer
- Cross-site multi-writer conflicts are unacceptable
- Recovery in minutes is sufficient
- Warm/hot standby cost is acceptable
- Existing technology supports replica promotion

For extremely low RTO with local independent writes, consider active-active only after defining conflict and partition behavior.

## 31. AWS-Oriented Examples

- Amazon RDS Multi-AZ uses a standby for database availability; exact behavior depends on the selected deployment type.
- Cross-Region read replicas can support a regional standby, but promotion, application stack, routing, and recovery validation still need design.
- Elastic Disaster Recovery can maintain recovery capability for supported workloads.
- Route 53 or Global Accelerator can redirect clients after the destination is ready.

Managed failover reduces mechanics; it does not choose business RPO, reconcile uncertain writes, or test the full user journey.

## 32. Failure Scenarios

### Active lost, passive current and ready

Fence, promote, route, and verify. Recovery can be fast.

### Active unreachable, passive lagging

Choose between waiting for evidence/catch-up and accepting defined RPO loss. Record the decision and reconcile later.

### Active appears failed because of partition

Do not create two writers. Require quorum/authority and fence before promotion.

### Passive cannot scale

Prioritize critical workloads, degrade optional features, and shed excess load while adding capacity.

## 33. Common Misconceptions

- **Passive means no resources run:** warm/hot standbys run continuously.
- **Replication means backup:** corruption is replicated too.
- **Automatic failover is always safer:** false positives can create split brain/outage.
- **DNS completes failover instantly:** caches and connections delay migration.
- **Failback is the reverse command:** data authority and divergence must be resolved first.

## 34. Design Checklist

- What failure boundary is protected?
- Is the passive cold, pilot light, warm, or hot?
- What are measured RTO/RPO?
- Is replication synchronous or asynchronous?
- How is the old writer fenced?
- Is destination capacity already available?
- Are keys, config, artifacts, network, and quotas ready?
- What happens to in-flight operations?
- How are DNS and old connections handled?
- How often is switchover/failback tested?
- Are backups isolated from replicas?

## 35. Interview Summary

Active-passive keeps one production authority and a prepared replacement. Its main trade-off is standby cost/readiness versus failover time. A complete answer covers data replication and RPO, detection, fencing, promotion, capacity, routing, in-flight work, standby drift, testing, and safe failback. A replica is not a backup, and a database standby alone is not a complete DR system.

## 36. Popular Interview Questions

### 1. What is active-passive architecture?

Expected answer points:

- One site owns the workload; another is prepared to take over.
- Passive readiness ranges from backup/restore to hot standby.

### 2. What is the difference between cold, warm, and hot standby?

Expected answer points:

- Increasing pre-provisioned infrastructure/capacity and decreasing RTO.
- Cost and continuous validation increase with readiness.

### 3. What are the main failover steps?

Expected answer points:

- Detect/decide, fence old authority, catch up/validate, promote/scale.
- Route, verify, monitor, and reconcile uncertain operations.

### 4. Why is fencing necessary?

Expected answer points:

- Prevents old and new sites from both writing.
- Must be enforced by authoritative storage/lease/term, not routing alone.

### 5. How does asynchronous replication affect RPO?

Expected answer points:

- Acknowledged writes not yet copied can be lost on promotion.
- Measure lag/durable positions and define the business policy.

### 6. How do you prevent standby drift?

Expected answer points:

- IaC/versioned config, continuous checks, restore tests, synthetic traffic.
- Regular planned switchovers under realistic load.

### 7. Can a passive database serve reads?

Expected answer points:

- Yes, if stale reads are acceptable and replication is protected.
- Explain read-your-writes, capacity, and lag consequences.

### 8. Why can failback be harder than failover?

Expected answer points:

- New active owns newer state; old site is stale/divergent.
- Re-seed/reconcile, reverse replication, validate, then switch deliberately.

### 9. Does a hot standby eliminate downtime?

Expected answer points:

- No; detection, fencing, promotion, routing, connections, and verification remain.
- State actual tested RTO rather than claiming zero.

### 10. When would you choose active-passive over active-active?

Expected answer points:

- Clear single-writer invariants and conflicts are unacceptable.
- Moderate RTO is acceptable and simpler operation outweighs utilization.
