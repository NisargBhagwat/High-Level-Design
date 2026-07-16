# Disaster Recovery

## 1. What Disaster Recovery Is

Disaster Recovery (DR) is the planned ability to restore an acceptable business service after a major disruption destroys or disables the normal operating environment.

Disasters can include:

- Region/site outage
- Destructive cyberattack
- Large-scale data corruption
- Natural disaster
- Network/provider isolation
- Account/identity compromise
- Critical operator/configuration error

DR includes architecture, data, automation, people, communication, procedures, testing, and return to normal operations.

## 2. Reliability, HA, and DR

- **Reliability:** system consistently performs correctly over time and recovers from failures.
- **High availability:** minimizes interruption from expected component/AZ failures.
- **Disaster recovery:** restores service after a major failure that exceeds normal HA boundaries.

Multi-AZ HA can handle an AZ failure. Multi-Region DR addresses failure/corruption beyond the Region/control boundary when business requirements justify it.

## 3. DR Versus Business Continuity

DR focuses on technology/service recovery. Business Continuity includes:

- Alternative business processes
- Staff/work locations
- Customer/regulator communication
- Vendor and supply-chain continuity
- Financial/legal decisions

Technical restoration can succeed while the business remains unable to operate.

## 4. Start With Business Impact

Classify business capabilities, not only servers:

| Tier | Example | Target |
|---|---|---|
| Critical | Payments, emergency access | Very low RTO/RPO |
| Important | Order history, support | Moderate targets |
| Deferrable | Analytics, recommendations | Hours/days acceptable |

Each tier can use a different DR strategy. Making every system active-active is expensive and operationally risky.

## 5. Recovery Objectives

Define:

- RPO: acceptable data loss
- RTO: acceptable recovery time
- Availability/continuity target
- Data integrity and consistency requirements
- Maximum degraded period
- Recovery order/dependency objectives
- Compliance/data-residency constraints

Targets must be measurable and approved by business owners.

## 6. DR Strategies

Common cloud strategies ordered by cost/readiness:

```text
backup and restore -> pilot light -> warm standby -> hot standby / multi-site active-active
```

Lower RTO/RPO usually requires more continuously running capacity, replication, automation, and operational testing.

## 7. Backup and Restore Strategy

```mermaid
flowchart LR
    P["Primary Region"] -->|"protected backups"| B["DR Region/account"]
    B -. "during disaster" .-> I["Provision infrastructure"]
    I --> R["Restore data and start service"]
```

Normal state:

- DR application infrastructure is minimal/not running.
- Data backups/copies are protected in destination.

Recovery:

- Provision full stack.
- Restore data.
- Validate and route traffic.

Lowest cost, highest RTO/RPO among common strategies.

## 8. Pilot Light Strategy

Critical core is always present, especially replicated data/configuration; application fleet is stopped or absent and starts during disaster.

```mermaid
flowchart LR
    P["Primary full stack"] -->|"continuous data replication"| D["DR database/core"]
    D --> S["Templates/artifacts ready; compute scaled from zero/minimal"]
```

Faster than backup/restore because data/core is warm. It still depends on control-plane provisioning, quotas, images, and scale-up.

## 9. Warm Standby Strategy

A complete but scaled-down functional stack runs in the DR Region.

```mermaid
flowchart LR
    P["Primary at full scale"] -->|"replication"| W["DR full stack at reduced scale"]
    W -. "disaster" .-> U["Scale up + route traffic"]
```

Benefits:

- Can be continuously health-checked/tested.
- Lower RTO than pilot light.

Risks:

- Scaling during incident may hit quotas/control-plane constraints.
- Reduced capacity may overload before scale-up.

## 10. Hot Standby

A full-capacity or near-full-capacity alternate is running but normally receives little/no production traffic.

It reduces scale-up dependency and can meet low RTO, but costs nearly as much as active-active while the passive data path may be less exercised.

Route synthetic/canary traffic and regularly switch to prove readiness.

## 11. Multi-Site Active-Active

Multiple sites/Regions actively serve production.

```mermaid
flowchart LR
    U["Global users"] --> G["Global routing"]
    G --> A["Region A active"]
    G --> B["Region B active"]
    A <--> D["Cross-region data model"]
    B <--> D
```

Potentially lowest RTO, but hardest data consistency, conflict, routing, deployment, capacity, and operational model. It is not automatically zero data loss.

## 12. Strategy Comparison

| Strategy | Running DR stack | Data state | Relative RTO | Relative cost |
|---|---|---|---|---|
| Backup/restore | None/minimal | Backups | Highest | Lowest |
| Pilot light | Critical core | Replicated/warm | High/moderate | Moderate |
| Warm standby | Full, scaled down | Replicated/live | Low | High |
| Hot standby | Full/near full passive | Replicated/live | Very low | Very high |
| Active-active | Full and serving | Multi-site data | Potentially lowest | Highest complexity/cost |

Actual objectives depend on design and tests, not labels.

## 13. Dependency Mapping

Build a dependency graph for each business journey:

```mermaid
flowchart LR
    C["Checkout"] --> ID["Identity"]
    C --> O["Order"]
    C --> P["Payment"]
    O --> DB["Order DB"]
    P --> PSP["Payment provider"]
    O --> Q["Event/queue"]
    Q --> I["Inventory"]
```

Include:

- Databases/caches/queues/object storage
- Identity, DNS, certificates, keys/secrets
- Third parties
- Networks/endpoints
- CI/CD/artifact repositories
- Control planes/quotas
- People/access/communication

## 14. Recovery Unit

Choose whether to fail over:

- One component
- One application
- Complete dependency graph/user journey
- Portfolio/site

Fine-grained recovery offers flexibility but creates many combinations to test. Broad recovery is simpler conceptually but has larger blast radius and may move healthy services unnecessarily.

## 15. Data Replication

For each store define:

- Synchronous or asynchronous
- Direction: one-way or multi-writer
- Replication lag/monitoring
- Deletes and schema changes
- Encryption/key access
- Conflict resolution
- Checkpoints/failover position
- Failback/reverse replication

Asynchronous copies have nonzero data-loss risk. Synchronous cross-region writes increase latency and can reduce availability during partitions.

## 16. Data Consistency Across Services

Restoring each database to its latest independent point can create impossible business state.

Use:

- Service-owned authoritative state
- Durable domain events/outbox logs
- Recovery checkpoints
- Idempotent replay
- Reconciliation reports
- Saga/manual resolution

Define acceptable recovery consistency for paid, reserved, shipped, and refunded workflows.

## 17. Backups in DR

Even active-active needs backups because corruption/deletion can cross Regions.

DR backups should be:

- Copied to independent account/Region
- Immutable/retained
- Encrypted with recoverable destination keys
- Cataloged
- Restorable without source Region
- Tested for clean-point recovery

## 18. Infrastructure as Code

Use versioned IaC for:

- Networks/routing/security
- Compute/load balancers
- Databases/storage configuration
- Queues/topics
- IAM roles/policies
- Monitoring/alarms
- DNS/certificates where possible

Templates must be deployable in DR Region with regional differences, quotas, AMIs/images, and service availability handled.

## 19. Configuration Drift

DR site drifts when:

- Primary deployment skips standby.
- Manual hotfix occurs only in one Region.
- Schema/config/secret differs.
- Certificate expires.
- IAM/KMS policy changes.
- Quota/feature is missing.

Use one deployment pipeline, configuration comparison, canaries, policy checks, and regular operation from standby.

## 20. Artifacts and Dependencies

DR must access:

- Container images/packages
- Application binaries
- Database migration tools
- IaC state/modules/providers
- Runbooks
- Dependency mirrors

Replicate or make artifacts independently available. A source-region-only container registry can block recovery.

## 21. Identity, Secrets, and Keys

Validate:

- Operators can authenticate during primary identity outage.
- Workload roles exist in DR.
- Secrets are replicated/rotatable.
- Certificates cover DR endpoints.
- KMS keys and grants decrypt replicated data.
- Break-glass access is secured and tested.

Do not copy secrets insecurely just to simplify DR.

## 22. Network and DNS

DR needs:

- VPC/subnets/routes/endpoints/firewalls
- Private connectivity/on-premises routes
- Third-party allow lists
- DNS records/health checks
- TLS certificates
- Egress/NAT capacity and IP reputation

Partners may allow only primary Region IPs. Test end-to-end external communication.

## 23. Quotas and Capacity

Before incident:

- Request destination quotas.
- Reserve/confirm instance/database capacity if needed.
- Pre-create scarce resources.
- Size standby for arrival plus retries/backlog.
- Test scale-up time.

A plan that calls "create 1,000 instances" during a regional event may fail because control plane/capacity is constrained.

## 24. Static Stability

Lower-RTO designs keep enough data-plane resources running so service can survive without urgent control-plane actions.

Warm standby that must scale 20x may technically exist but is not statically ready for immediate peak. Decide how much pre-provisioning the RTO justifies.

## 25. DR Orchestration

A workflow can automate:

1. Confirm/declare event.
2. Freeze dangerous writes and fence old primary.
3. Select recovery checkpoint.
4. Promote/restore data.
5. Start/scale services in dependency order.
6. Validate synthetic and business checks.
7. Change global routing.
8. Monitor errors/capacity/lag.
9. Communicate status.

Make steps idempotent, observable, resumable, and reversible where possible.

## 26. Declaration and Decision Authority

Document:

- Who declares disaster?
- What evidence/threshold is required?
- Who approves possible data loss?
- Who can use break-glass permissions?
- Who communicates to customers/regulators/vendors?
- What happens if leaders are unavailable?

Ambiguous authority creates avoidable RTO delay.

## 27. Runbook

Runbook should contain:

- Preconditions and current architecture
- Exact commands/workflows and expected output
- Roles/permissions/contact list
- Replication/RPO check
- Fencing and traffic sequence
- Validation queries/user journeys
- Rollback/abort conditions
- Communication cadence
- Failback steps

Store it outside the failed environment and keep it executable/current.

## 28. Testing Levels

### Tabletop

Walk roles/decisions without changing systems.

### Component restore

Restore a database/file and validate.

### Isolated full recovery

Build DR environment and run workflows without production routing.

### Planned regional switch/game day

Serve real or controlled traffic from DR, then fail back.

Each level finds different problems. Only realistic full exercises validate end-to-end RTO.

## 29. Test Without Destroying Evidence

Use non-destructive test environments/accounts and isolated DNS. Do not overwrite production or consume the only backup.

Test data handling must preserve privacy and security. Clean up restored copies after validation according to policy.

## 30. Observability During DR

Ensure monitoring works independently in DR:

- Synthetic user journeys
- Regional health/error/latency
- Replication lag and recovery point
- Service/dependency readiness
- Capacity/quota/saturation
- Queue/backlog age
- Data reconciliation
- Routing distribution
- RTO timeline milestones

Central monitoring itself needs resilient access and logs.

## 31. Communication

Prepare:

- Incident command roles
- Internal channels outside failed system
- Customer status page
- Support scripts
- Regulatory/vendor notifications
- Update cadence and approval

Avoid declaring success before technical and business validation.

## 32. Failback

After primary Region recovers:

1. Decide whether/when to return.
2. Rebuild it from current DR authority.
3. Establish reverse replication/catch-up.
4. Validate configuration/data/capacity.
5. Plan traffic switch and fence.
6. Monitor/reconcile.
7. Restore original replication direction.

Failback can be more complex than failover because data changed in DR.

## 33. Multi-Region AWS Examples

- Route 53, Global Accelerator, and CloudFront for global entry/routing use cases.
- Cross-region database replicas/global databases/tables according to selected service.
- S3 cross-region replication and protected backups.
- AWS Elastic Disaster Recovery for supported server recovery.
- AWS Backup cross-region/cross-account recovery points.
- Infrastructure deployment via CloudFormation/CDK/Terraform pipelines.
- AWS Fault Injection Service/game days for controlled resilience tests.

Service features do not replace workload-level data semantics and runbooks.

## 34. Cost Model

Cost includes:

- Standby compute/database/storage
- Data replication and cross-region transfer
- Duplicate observability/security services
- Backup retention
- Licenses
- Engineering/testing/on-call complexity
- Opportunity cost of multi-region release operations

Compare this with business cost of outage/data loss. Use tiered strategies rather than one universal design.

## 35. Failure Scenarios

### DR database is current but application cannot start

Artifact, config, secret, role, quota, or network dependency missing. Recover full dependency graph and test it.

### Failover succeeds but newest writes are missing

Async replication lag exceeded RPO. Measure/approve loss and reconcile from logs/external systems.

### Warm standby collapses under production load

Scale-up/control-plane time or quotas were not tested. Pre-provision more and load-test failover capacity.

### Both Regions share one identity/control dependency

Hidden shared fate defeats regional isolation. Build independent data-plane operation and break-glass access.

### Old Region returns and accepts writes

Missing fencing creates split brain. Isolate/epoch-protect old writer before promotion.

### Failback overwrites DR changes

Original was not rebuilt from current authority. Reverse replicate and reconcile first.

## 36. Common Misconceptions

### "Multi-AZ is always disaster recovery"

It handles many local/AZ failures; regional/cyber/data disasters may require broader boundaries and backups.

### "Multi-Region means active-active"

Backup/restore, pilot light, warm/hot standby, and active-active are all multi-region possibilities.

### "Copying the database is enough"

Identity, keys, artifacts, network, queues, dependencies, configuration, and people must recover.

### "DR testing risks production so we should avoid it"

Use isolated and progressively realistic testing. Untested DR is a larger risk.

### "RTO begins after the team decides"

Business downtime includes detection and decision delay.

## 37. Design Checklist

- Business capability tiers and impact?
- Approved RTO/RPO/data integrity/degraded objectives?
- Disaster threats and recovery boundary?
- Backup/restore, pilot light, warm/hot standby, or active-active?
- Dependency graph and recovery unit/order?
- Per-store replication, lag, conflicts, checkpoints, backups?
- Fencing/split-brain and source-of-truth authority?
- IaC, artifacts, schemas, configuration drift control?
- Identity/secrets/certificates/KMS/break-glass?
- Network/DNS/partner allow lists?
- Destination quotas/capacity/static readiness?
- Declaration authority, runbook, communication?
- Synthetic/business validation and reconciliation?
- Failback/reverse replication?
- Test cadence and measured evidence?

## 38. Official References

- [AWS disaster recovery strategy guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-database-disaster-recovery/defining.html)
- [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [AWS multi-Region operational readiness](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-multi-region-fundamentals/fundamental-4.html)

## 39. Interview Summary

Disaster recovery restores business service after failure beyond normal HA boundaries. Start with business-tier RTO/RPO and dependency graphs, then select backup/restore, pilot light, warm/hot standby, or active-active based on cost and readiness. Protect and test data copies, but also reproduce identity, keys, artifacts, configuration, networking, quotas, observability, and third-party access. Automate an idempotent dependency-ordered workflow with fencing, validation, routing, communication, and failback. Multi-Region is not a substitute for backups or operational testing.

## 40. Popular Interview Questions

### 1. What is disaster recovery?

Expected answer points:

- People/process/technology plan to restore acceptable business service after major disruption.
- Includes data, infrastructure, dependencies, validation, routing, communication, failback.

### 2. HA versus DR?

Expected answer points:

- HA handles expected component/AZ failures with minimal interruption.
- DR restores after larger site/Region/cyber/data disaster.

### 3. What are the four common DR strategies?

Expected answer points:

- Backup/restore, pilot light, warm standby, multi-site/active-active; hot standby as high-readiness passive variant.
- Lower RTO/RPO generally raises cost/complexity.

### 4. Pilot light versus warm standby?

Expected answer points:

- Pilot light keeps critical data/core while app fleet starts on disaster.
- Warm standby runs complete scaled-down functional stack and scales up.

### 5. Why does DR need backups if data is replicated?

Expected answer points:

- Replication copies deletion/corruption/ransomware.
- Immutable historical clean recovery points address logical compromise.

### 6. How do you design DR for microservices?

Expected answer points:

- Map user-journey dependencies and recovery unit/order.
- Service-owned data recovery, event replay/projection rebuild, cross-service reconciliation.

### 7. What causes DR configuration drift?

Expected answer points:

- Primary-only deployments/hotfixes, schemas, secrets, policies, certificates, quotas.
- One pipeline, IaC, comparison, canaries and regular switching.

### 8. How do you test DR?

Expected answer points:

- Tabletop, component restore, isolated full build, planned regional game day.
- Measure end-to-end RTO/RPO, data/business validity, failback.

### 9. What is important during failback?

Expected answer points:

- Current DR site is authority; rebuild old site, reverse replicate/catch up, validate and fence.
- Controlled switch, reconciliation and rollback path.

### 10. Why can a DR plan fail even with current database replica?

Expected answer points:

- Missing network, identity, key, secret, artifact, configuration, quota, dependency or capacity.
- DR is full stack and operational process, not only data.

