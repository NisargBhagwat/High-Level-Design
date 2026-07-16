# Deployment and Infrastructure for High-Level System Design

Deployment and infrastructure design turns source code into a trusted, observable, recoverable production system. A strong design covers the artifact, infrastructure, configuration, secrets, rollout, capacity, failure handling, and ownership as one lifecycle.

This module begins with container packaging, Docker, and Kubernetes; compares rolling, blue-green, canary, and feature flags; then connects CI/CD, Infrastructure as Code, autoscaling, configuration, and secrets.

AWS services appear only as examples. The principles are cloud-neutral.

## 1. Learning Path

### Stage 1: Package and Run Workloads

1. [Containers](./01-containers.md)
2. [Docker Basics](./02-docker-basics.md)
3. [Kubernetes Basics](./03-kubernetes-basics.md)

Learn image versus container, namespaces/cgroups, immutable artifacts, storage/network/resources, secure Dockerfiles, registries, Compose, Kubernetes reconciliation, Pods, workload controllers, Services, scheduling, probes, storage, security, and autoscaling.

### Stage 2: Control Release Risk

4. [Rolling Deployment](./04-rolling-deployment.md)
5. [Blue-Green Deployment](./05-blue-green-deployment.md)
6. [Canary Deployment](./06-canary-deployment.md)
7. [Feature Flags](./07-feature-flags.md)

Learn the difference between replacing capacity, switching environments, controlling traffic/cohorts, and controlling behavior inside a deployed version.

### Stage 3: Automate Desired State

8. [CI/CD](./08-ci-cd.md)
9. [Infrastructure as Code](./09-infrastructure-as-code.md)

Learn build-once promotion, pipeline security, contract and migration gates, progressive delivery, artifact provenance, declarative infrastructure, state, locking, modules, drift, policy, and infrastructure recovery.

### Stage 4: Operate Runtime Control Planes

10. [Autoscaling](./10-autoscaling.md)
11. [Configuration Management](./11-config-management.md)
12. [Secrets Management](./12-secrets-management.md)

Learn feedback-control capacity, metric and delay design, config schemas/versioned rollout, identity-first secret delivery, rotation, revocation, and control-plane failure behavior.

## 2. Central Mental Model

For every release, answer:

| Question | Design concern |
|---|---|
| What exact bytes run? | Immutable artifact digest |
| Where did they come from? | Source, build provenance, SBOM, signature |
| What infrastructure runs them? | IaC desired state and ownership |
| Which behavior differs by environment? | Versioned non-secret configuration |
| How does the workload authenticate? | Workload identity and secrets |
| How is traffic exposed? | Rolling, blue-green, canary, feature flag |
| Can old and new coexist? | API/event/data/cache/session compatibility |
| What capacity is available? | Requests/limits, replicas, autoscaling, quotas |
| How is health judged? | Probes plus SLO and business metrics |
| How is failure reversed? | Pause, rollback, roll forward, reconciliation |
| Who owns the outcome? | Service/platform/security/data/on-call ownership |

A deployment is not complete when a process starts. It is complete when the intended version serves safely, business outcomes remain correct, and recovery remains possible.

## 3. Architecture Evolution

### Level 0: Manual server

~~~text
developer builds locally -> copies files to server -> restarts process
~~~

**Strength:** simple for one small system.  
**Problem:** drift, non-repeatable builds, secrets on hosts, downtime, weak audit.

### Level 1: Scripted VM deployment

~~~text
CI builds package -> script updates several VMs -> load balancer
~~~

**Solves:** repeatable basic deployment.  
**New problem:** host dependencies drift, partial updates, manual infrastructure and capacity.

### Level 2: Immutable containers

~~~text
CI -> image digest -> registry -> orchestrated replicas
~~~

**Solves:** application/runtime packaging and replaceable instances.  
**New problem:** registry, orchestration, networking, storage, and image security.

### Level 3: Declarative platform and IaC

~~~text
Git desired state -> plan/review -> reconcile infrastructure/workloads
~~~

**Solves:** repeatable environments, self-healing, review, scale.  
**New problem:** state/control-plane/security complexity and faster blast radius.

### Level 4: Progressive delivery

~~~text
deploy bounded exposure -> compare signals -> promote/pause/reverse
~~~

**Solves:** reduces release blast radius and tests production reality.  
**New problem:** mixed-version compatibility, routing, analysis, and delayed effects.

### Level 5: Self-service platform

Standard secure templates, identity, pipelines, observability, policies, rollout, cost and recovery let service teams deploy independently.

The platform should remove repeated undifferentiated work without making one central team a ticket bottleneck.

## 4. End-to-End Delivery Architecture

~~~mermaid
flowchart LR
    DEV["Developer / source"] --> PR["Review + CI"]
    PR --> ART[("Artifact registry: digest, SBOM, signature")]
    PR --> IAC["IaC/config plan"]
    ART --> CD["CD / progressive delivery"]
    IAC --> CD
    SEC["Identity / secret manager"] --> RUN["Runtime platform"]
    CFG["Versioned config"] --> RUN
    CD --> RUN
    RUN --> LB["Router / load balancer"]
    LB --> USERS["Users / callers"]
    RUN --> OBS["Metrics, logs, traces, business outcomes"]
    OBS --> CD
    DEMAND["Demand metrics"] --> SCALE["Autoscaler"]
    SCALE --> RUN
~~~

Important separation:

- CI builds and verifies.
- Artifact registry stores immutable release bytes.
- IaC defines infrastructure desired state.
- Config changes non-secret runtime behavior.
- Secret system delivers confidential capability through identity.
- CD controls deployment and release.
- Runtime reconciles instances.
- Observability gates promotion and supports recovery.
- Autoscaling controls capacity, not release correctness.

## 5. Artifact Contract

A production artifact should be:

- Immutable
- Addressed by digest/version
- Traceable to reviewed source
- Built in a controlled environment
- Tested and scanned
- Accompanied by SBOM/provenance
- Signed/verified where risk requires
- Available through rollback and DR windows
- Free of environment secrets

Promote:

~~~text
orders@sha256:abc123
~~~

Do not promote:

~~~text
orders:latest
~~~

because a mutable tag does not prove which bytes were tested.

## 6. Artifact, Configuration, Secret, and Data Boundary

| Concern | Example | Change path |
|---|---|---|
| Artifact | Application binary/image | Build once, promote digest |
| Infrastructure | VPC, cluster, load balancer | IaC plan/apply |
| Configuration | Timeout, endpoint, concurrency | Versioned validated rollout |
| Secret | Password, key, credential | Identity/secret lifecycle |
| Feature flag | New behavior cohort | Targeted runtime release |
| Business data | Product/order/payment state | Domain API/database workflow |

Misclassification creates risk:

- Secret in config leaks.
- Price in config bypasses domain audit.
- Environment code rebuild breaks artifact promotion.
- Permission in client flag bypasses server authorization.

## 7. Containers Decision Framework

Use containers when you need:

- Portable dependency packaging
- Repeatable immutable releases
- Efficient process isolation/density
- Fast replacement/horizontal scheduling
- Standard image registry and security workflow

Do not assume:

- Container equals VM security.
- Container makes state disposable.
- Container makes an application a microservice.
- Docker Engine is required wherever the image runs.
- Containerization solves deployment and observability.

## 8. Container Production Contract

Every workload defines:

~~~text
image digest and architecture
entry command / PID 1 behavior
ports and protocol
CPU/memory request and limit
writable paths and durable storage
startup/readiness/liveness
termination/drain deadline
identity and network permissions
config/secret inputs
logs/metrics/traces
replica and scaling model
~~~

Without this contract, an orchestrator can start the image but cannot operate it safely.

## 9. When to Use Kubernetes

Strong reasons:

- Many container workloads and teams
- Need declarative scheduling/reconciliation
- Kubernetes ecosystem/API portability is valuable
- Complex placement, policies, operators, or multi-cloud/on-prem needs
- Platform team can secure, upgrade, observe, and support it

Weak reasons:

- Containers automatically require Kubernetes.
- The system has only a few simple workloads.
- The team expects Kubernetes to fix application architecture.
- No one owns cluster add-ons, upgrades, or incidents.

Compare managed functions, application platforms, and simpler container orchestrators.

## 10. Kubernetes Object Map

~~~text
Container image
  -> Pod (runtime/scheduling unit)
     -> Deployment/StatefulSet/DaemonSet/Job (lifecycle controller)
        -> Service (stable endpoint)
           -> Ingress/Gateway/load balancer (external routing)

ConfigMap/Secret -> Pod inputs
ServiceAccount/RBAC -> workload identity/API permissions
PVC/PV/StorageClass -> persistent storage
HPA -> workload replica target
Node autoscaler -> machine capacity
~~~

The API object expresses desired state. A controller/provider must implement many behaviors such as routing, storage, and policy enforcement.

## 11. Deployment Strategy Matrix

| Strategy | Controls | Extra capacity | Main benefit | Main risk |
|---|---|---:|---|---|
| All-at-once | Entire fleet | Low | Fast/simple | Full downtime/blast radius |
| Rolling | Instance batches | Low/moderate surge | Continuous service with lower cost | Mixed versions, slow rollback |
| Blue-green | Parallel environments | Often high | Isolation and fast route switch | Data compatibility/sync and cost |
| Canary | Traffic/cohort exposure | Small/moderate | Production learning with bounded impact | Sample/routing/analysis complexity |
| Feature flag | Runtime behavior | Usually none | Deploy separate from release/kill switch | Code-path debt and propagation |
| Shadow | Copied non-authoritative traffic | Processing duplicate | Production-shaped comparison | Duplicate side effects/load/privacy |

These mechanisms combine. Example: create green environment, send 5% canary traffic, enable a feature flag only for that cohort, then switch fully.

## 12. Deployment Strategy Decision Tree

~~~mermaid
flowchart TD
    S["New compatible artifact"] --> I{"Need full environment isolation or infrastructure replacement?"}
    I -->|"Yes"| BG["Blue-green"]
    I -->|"No"| C{"Need production exposure analysis before broad release?"}
    C -->|"Yes"| CAN["Canary, then rolling/full promotion"]
    C -->|"No"| R{"Enough replicas and mixed-version compatibility?"}
    R -->|"Yes"| ROLL["Rolling"]
    R -->|"No"| M["Create compatibility/capacity or use controlled maintenance"]
    CAN --> F{"Need behavior release independent of binary?"}
    BG --> F
    ROLL --> F
    F -->|"Yes"| FLAG["Add temporary governed feature flag"]
    F -->|"No"| DONE["Verify and observe"]
~~~

No strategy makes an incompatible database change safe. Fix compatibility first.

## 13. Rolling Deployment Summary

Use when:

- Stateless replicas
- Old/new versions coexist safely
- Duplicate environment cost is undesirable
- Gradual instance replacement is acceptable

Design:

- Capacity and surge/unavailable math
- Meaningful readiness and warm-up
- Load-balancer drain and signals
- Session/stream/worker overlap
- Version-attributed metrics
- Rollback through another rollout

Rolling is not automatically a canary because progression may occur without comparative traffic gates.

## 14. Blue-Green Summary

Use when:

- Environment/runtime change needs isolation
- Fast traffic rollback is valuable
- Duplicate capacity is affordable
- Green can be validated safely

Design:

- Decide which resources are duplicated/shared.
- Keep database/events compatible with both.
- Prevent duplicate workers/schedules.
- Warm and capacity test green.
- Define router convergence and in-flight behavior.
- Keep blue capable through rollback window.

Routing back does not undo green writes or external effects.

## 15. Canary Summary

Use when:

- Production-only risks exist.
- Version/cohort can be identified.
- Stable and canary can coexist.
- Metrics and traffic volume support comparison.

Design:

- Deterministic/representative cohort
- Stages with time and sample minimum
- Absolute SLO plus relative baseline
- Technical, business, data, and security gates
- Stable capacity for immediate return
- Delayed-effect observation

One healthy new instance without analysis is not a canary strategy.

## 16. Feature Flag Summary

Use when:

- Code deployment should precede behavior release.
- Controlled user/tenant targeting is needed.
- A fast operational kill switch adds value.
- Temporary old/new code paths remain compatible.

Design:

- Typed flag and owner/expiry
- Deterministic assignment
- Local cache/last-known-good
- Explicit fallback
- Propagation/mixed-state safety
- Audit and variant telemetry
- Cleanup after rollout

Flags are not authorization and should not become permanent hidden architecture.

## 17. Version Coexistence Contract

During rollout, expect:

~~~text
old client/service -> new provider
new client/service -> old provider
old consumer -> new event
new consumer -> old retained event
old app -> state written by new app
new app -> old cache/session value
~~~

Required:

- Additive API/event evolution
- Tolerant readers
- Versioned cache/session/serialized data
- Stable idempotency
- Expand-migrate-contract database change
- Feature defaults supported by every active version
- Defined maximum version-skew window

## 18. Database Release Pattern

~~~mermaid
flowchart LR
    E["Expand schema"] --> A["Deploy compatible application"]
    A --> B["Backfill / dual behavior if needed"]
    B --> S["Switch reads/writes gradually"]
    S --> V["Verify and reconcile"]
    V --> C["Contract old schema later"]
~~~

Rules:

- One migration execution owner
- Avoid migration on every replica startup
- Bound lock, transaction, and backfill load
- Monitor progress/errors
- Keep old binary able to operate during rollback window
- Treat data restore/repair separately from artifact rollback

## 19. CI/CD Reference Pipeline

~~~text
pull request
 -> format/lint/type/unit
 -> dependency/license/secret/SAST
 -> component/integration/contracts
 -> build immutable artifact
 -> image/package scan
 -> SBOM/provenance/sign
 -> publish digest
 -> IaC/config plan
 -> staging/synthetic/resilience
 -> progressive production deploy
 -> technical/business analysis
 -> promote/pause/rollback/forward
 -> post-release observation
~~~

Move cheap checks early, parallelize independent checks, and preserve clear evidence.

## 20. CI/CD Trust Boundaries

### Untrusted

- Pull-request code from forks
- Dependency install scripts
- Third-party workflow components
- Build outputs before verification

### Privileged

- Artifact signing
- Production deployment
- Infrastructure apply
- Secret/config administration

Controls:

- Ephemeral runners
- No production secrets for untrusted code
- Short-lived federated identity
- Separate build/deploy roles
- Immutable pinned actions/plugins
- Signed artifact promotion
- Environment/branch restrictions
- Audit and incident revoke

## 21. Infrastructure as Code Workflow

~~~text
write -> validate/security/policy -> current plan
-> review add/change/destroy/replacement
-> protected apply with lock
-> verify actual behavior
-> detect drift
~~~

IaC state requires:

- Remote durable storage
- Encryption/versioning
- Least-privilege access
- Locking
- Backup/restore
- Scope by ownership/lifecycle/blast radius

A plan that replaces a database is not safe merely because syntax validation passed.

## 22. IaC State Boundaries

Possible scopes:

| Scope | Examples |
|---|---|
| Organization foundations | Accounts, audit, identity baseline |
| Regional platform | Network, cluster, shared routing |
| Service infrastructure | Queue, database, workload resources |
| Environment | Production/test isolation |

One global state creates broad lock and blast radius. Extremely fragmented state creates dependency and ownership complexity.

Split where teams and resource lifecycles are independent; keep tightly coupled changes together.

## 23. Drift and Emergency Changes

During an incident, an operator may change production manually.

After stabilization:

1. Preserve evidence.
2. Determine desired final state.
3. Update/import IaC or reconcile actual resource.
4. Review security and dependencies.
5. Remove temporary access/override.
6. Verify drift is gone.

Blind automatic reconciliation can undo an active incident mitigation; permanent untracked change recreates configuration drift.

## 24. Configuration Strategy

For each config key define:

- Type, unit, range, default
- Owner and purpose
- Secret/non-secret classification
- Static restart or dynamic reload
- Precedence
- Schema/application version
- Distribution and propagation SLO
- Failure fallback/expiry
- Rollout and rollback
- Telemetry dimension

Prefer an immutable validated snapshot and atomic reload. Never make each user request depend on a remote config-control-plane call.

## 25. Secret Strategy

Preferred:

~~~text
workload/CI identity -> short-lived authorized access
-> exact secret/resource -> bounded use/cache -> rotate/revoke/audit
~~~

Avoid:

- Secret in source/image/IaC plan/log/URL
- Shared long-lived cloud key
- Broad wildcard retrieval
- Production secret exposed to pull requests
- Rotation without old/new overlap
- Recovery region dependent on failed region

The secret manager is a lifecycle/control system, not an encrypted `.env` file.

## 26. Autoscaling Control Design

For every policy define:

~~~text
resource to scale
metric and why it represents work
minimum / desired / maximum
target or thresholds
measurement/evaluation/startup delay
scale-out and scale-in behavior
downstream capacity limit
graceful removal
missing-metric behavior
cost and quota
test scenarios
~~~

Effective capacity arrives after metric, controller, provisioning, image, startup, readiness, and routing delays.

## 27. Queue Worker Scaling Example

Requirements:

~~~text
oldest message < 60 seconds
one worker processes 25 messages/second
database supports at most 200 concurrent worker operations
~~~

Design:

- Scale from backlog age and arrival/completion rate.
- Bound workers/concurrency by database capacity.
- Pre-scale for known batch.
- Use idempotent handling.
- Stop claiming and drain during scale-in.
- Alert when maximum reached or arrival exceeds sustainable throughput.

Adding unlimited consumers would overload the database and increase retries.

## 28. End-to-End Release Walkthrough

Example: deploy Orders v12 with a new optional shipping estimate.

1. Developer merges reviewed compatible code behind a disabled release flag.
2. CI runs unit, contract, database compatibility, integration, security, and image tests.
3. CI creates one image digest, SBOM, provenance, and signature.
4. IaC plan shows no destructive infrastructure change.
5. Config v42 validates timeout and concurrency ranges.
6. CD applies database expand migration through one job.
7. Canary pool starts from the digest with workload identity and approved secret references.
8. Startup/readiness pass; 1% deterministic accounts route to canary.
9. Error, p99, order success, estimate correctness, DB load, and resource use compare with stable.
10. Traffic increases to 5%, 25%, then full with minimum volume/time gates.
11. The feature flag enables for employees, then cohorts, then all users.
12. HPA scales on requests/concurrency within database connection bound.
13. Post-release monitoring covers delayed queue/cache effects.
14. After rollback window, old code/flag/schema support is removed in later releases.

Each step has an owner, evidence, and recovery action.

## 29. Failure Analysis

| Failure | Response |
|---|---|
| Bad image cannot start | Readiness blocks traffic; halt rollout; inspect image/config |
| Registry unavailable | Running instances continue; pause scale/deploy; use registry HA/replication |
| New version error rises | Stop promotion; route stable; reconcile effects |
| Wrong business result with HTTP 200 | Business guardrail halts release; investigate/reconcile |
| Database migration locks table | Timeout/stop migration, protect app, forward/restore plan |
| Config service unavailable | Continue last-known-good; alert staleness; no empty config |
| Secret rotation partially propagates | Provider accepts overlap; retry refresh; observe old use |
| Autoscaling reaches maximum | Load shed/queue, alert, protect dependencies; capacity incident |
| HPA creates Pending Pods | Node/quota/affinity/IP diagnosis; headroom/pre-scale |
| Telemetry unavailable during canary | Pause according to policy; do not assume healthy |
| Rollback binary cannot read new data | Disable exposure and roll forward/reconcile |
| IaC apply partially completes | Refresh/reconcile state and actual resources before resume |

## 30. Availability and Disaster Recovery

Deployment infrastructure dependencies include:

- Source repository
- CI runners
- Artifact registry
- IaC state/lock
- Config/flag control plane
- Secret manager and keys
- Runtime control plane
- DNS/load balancer
- Observability

DR requires:

- Artifacts available in recovery region
- IaC and state/bootstrap recoverable
- Data backups/replication
- Secrets/keys/identity available independently
- Config and DNS ownership
- Capacity/quota
- Tested deployment and failover runbook

Containers and IaC recreate runtime topology, not application data automatically.

## 31. Security and Supply Chain

Protect stages:

### Source

Review, branch protection, ownership, dependency update controls.

### Build

Ephemeral isolated runner, no production secret, pinned tools, reproducible inputs.

### Artifact

Immutable digest, scan, SBOM, provenance, signing, controlled registry.

### Deploy

Verify artifact/policy, short-lived identity, least privilege, audit, progressive exposure.

### Runtime

Non-root, minimal capabilities, network/workload identity, secrets manager, resource limits, patching.

### Operations

Continuous vulnerability inventory, rotation, anomaly detection, incident revoke/rebuild.

## 32. Observability for Deployment

Dimension by:

- Service
- Artifact digest/version
- Config/flag version
- Environment/color/canary cohort
- Region/zone/cell
- Pipeline/deployment ID

Measure:

- Release progress and instance readiness
- Error, tail latency, saturation
- Dependencies/retries
- Resource use and autoscaling
- Business correctness/outcomes
- Database migration/reconciliation
- Queue lag/DLQ
- Security/auth failures

Metrics detect broad regression, traces locate critical paths, logs explain details, and business reconciliation detects silent incorrect success.

## 33. Ownership Model

### Service team

- Application artifact and contracts
- Workload config
- SLO, dashboards, on-call
- Capacity profile
- Deployment and rollback/forward
- Data migration

### Platform team

- Runtime, registry, CI/CD templates
- Identity, base images, policies
- Observability and deployment primitives
- Self-service paved path

### Security

- Threat/policy requirements
- Identity and supply-chain controls
- Secret/key standards and incident response

### Infrastructure/data owners

- Network/shared services
- Database/storage availability, backup, restore

Shared responsibility must be explicit; "managed service" is not an owner.

## 34. Platform Standardization

Standardize:

- Base image/runtime support
- Service manifest/module
- CI checks and artifact metadata
- Workload identity/secrets
- Logs/metrics/traces
- Probes and graceful shutdown
- Deployment strategies
- Policy/security
- Cost/ownership tags

Allow exceptions through a reviewed, owned, expiring process. A platform with no escape path blocks legitimate needs; unlimited customization recreates operational inconsistency.

## 35. Cost Model

Include:

- CI runner minutes and artifact storage
- Registry egress/replication
- Kubernetes/control-plane/node overhead
- Sidecars/agents per replica
- Blue-green/canary duplicate capacity
- Autoscaling headroom and cold starts
- Logs/metrics/traces
- IaC/config/secret platforms
- Platform/on-call engineering

Optimize cost per reliable business outcome, not only instance count. Cutting headroom can increase latency, errors, retries, and incident cost.

## 36. Common Interview Mistakes

- Saying Docker and Kubernetes are the same
- Describing a container as a lightweight VM without kernel nuance
- Listing Kubernetes objects without desired-state/failure flow
- Claiming rolling guarantees zero downtime
- Claiming blue-green rollback restores database state
- Calling one new instance a canary without gates
- Using feature flags as authorization
- Rebuilding the artifact per environment
- Ignoring CI runner and artifact supply-chain security
- Saying IaC means infrastructure is backed up
- Scaling on CPU without workload/dependency analysis
- Treating ConfigMap as secret encryption
- No graceful shutdown or mixed-version compatibility
- No business metrics, data migration, or recovery plan

## 37. System Design Interview Method

### Step 1: Clarify workload

- Stateless API, stream, worker, job, or stateful system?
- Traffic, regions, availability, latency?
- Deployment frequency and risk?
- Compliance and tenant isolation?

### Step 2: Define artifact/runtime

- Container/function/VM and why?
- Immutable artifact and registry
- CPU/memory/storage/network
- Health and shutdown

### Step 3: Define infrastructure

- Compute/orchestrator
- Load balancing/discovery
- Multi-zone placement
- IaC ownership/state
- Configuration/identity/secrets

### Step 4: Define release strategy

- Rolling/blue-green/canary/flag
- Capacity and routing
- Old/new compatibility
- Database/event migration

### Step 5: Define verification

- Technical SLO
- Business correctness
- Security and data signals
- Minimum exposure/time

### Step 6: Define scaling

- Metric and safe per-instance capacity
- Min/max and startup delay
- Downstream bottleneck
- Scale-in drain

### Step 7: Walk failures

- Bad image/config/secret
- Dependency/control-plane outage
- Migration failure
- Telemetry missing
- Max capacity
- Rollback-incompatible data
- Zone/region loss

### Step 8: State trade-offs and trigger

Explain why chosen complexity is justified now and what signal would change the design.

## 38. How to Explain a Deployment Trade-Off

Use:

~~~text
We choose <strategy> because <specific risk/constraint>.
It improves <availability/blast radius/rollback/cost>.
It requires <capacity/compatibility/observability>.
Its main failure is <new risk>.
We control that with <mechanism and metric>.
Rollback is safe only while <data/contract condition>.
~~~

Example:

~~~text
We use rolling deployment for the stateless Orders API because ten compatible
replicas make duplicate full environments unnecessary. maxSurge preserves capacity,
readiness and draining avoid request loss, and expand-first schema supports old/new
versions. We first canary 5% because payment behavior needs production validation.
If business success regresses, traffic returns to stable; data side effects are
reconciled because routing rollback alone cannot undo them.
~~~

## 39. Design Review Checklist

### Artifact and supply chain

- Exact artifact is immutable and traceable to source/build/tests.
- SBOM/scanning/provenance/signing and registry retention are appropriate.
- No environment secret/config is baked into artifact.

### Runtime

- Workload type/controller and storage match lifecycle.
- Requests/limits, replicas, zones, probes, and drain are tested.
- Identity, network, filesystem, and privilege are minimal.

### Infrastructure and control planes

- IaC state, scopes, plan, replacement, drift, and bootstrap are protected.
- Config is typed/versioned/cached and rolled out safely.
- Secrets use identity, least privilege, rotation, revoke, and DR.

### Deployment

- Strategy is named precisely and capacity is available.
- Old/new APIs, events, state, cache, session, and flags coexist.
- Database uses expand-migrate-contract.
- Workers/schedules/streams handle overlap.

### Verification and recovery

- Technical, business, data, and security gates are version-attributed.
- Missing telemetry pauses safely.
- Rollback and roll-forward include data/external effects.
- Artifacts, config, secrets, infrastructure, and data are recoverable.

### Scaling

- Metric reflects work and bottleneck.
- Delay, min/max, quota, downstream capacity, and scale-in are defined.
- Spike, hot key, max reached, and missing metric are tested.

## 40. Further Reading

Primary references:

- [Docker documentation: What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)
- [Docker documentation: What is an image?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/)
- [Kubernetes documentation: Containers](https://kubernetes.io/docs/concepts/containers/)
- [Kubernetes documentation: Workload management](https://kubernetes.io/docs/concepts/workloads/controllers/)
- [Kubernetes documentation: Managing workloads and updates](https://kubernetes.io/docs/concepts/workloads/management/)
- [Kubernetes documentation: Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [Kubernetes documentation: ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Kubernetes documentation: Good practices for Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [OpenFeature: Feature flag concepts](https://openfeature.dev/docs/reference/intro/)
- [GitHub documentation: Continuous deployment](https://docs.github.com/en/actions/get-started/continuous-deployment)
- [HashiCorp: Terraform and the core IaC workflow](https://developer.hashicorp.com/terraform/intro)
- [AWS: Deployment strategies](https://docs.aws.amazon.com/whitepapers/latest/introduction-devops-aws/deployment-strategies.html)

Product documentation explains mechanisms. In an interview, connect each mechanism to requirements, failure modes, compatibility, ownership, and recovery.

## 41. Popular Interview Questions

1. **Containers versus virtual machines?**  
   Expected answer points: containers share host kernel with process isolation/density/startup; VMs have guest kernel/stronger boundary and OS flexibility.
2. **Docker versus Kubernetes?**  
   Expected answer points: Docker build/run/registry workflow versus Kubernetes multi-node declarative orchestration/reconciliation; compatible images need not use Docker Engine.
3. **What happens when a Kubernetes Pod fails?**  
   Expected answer points: workload controller creates replacement to desired state, Service routes ready endpoints; local state is lost unless external/persistent.
4. **Rolling versus blue-green deployment?**  
   Expected answer points: batch replacement/shared fleet/lower cost versus parallel environments/route switch/isolation and data compatibility cost.
5. **Canary versus feature flag?**  
   Expected answer points: traffic/cohort to new artifact versus behavior within deployed artifact; combine and govern separately.
6. **How do you achieve zero-downtime deployment?**  
   Expected answer points: replicas/headroom, meaningful readiness, graceful drain, old/new API/data compatibility, healthy routing/dependencies; not guaranteed by tool.
7. **How do you deploy database changes?**  
   Expected answer points: one-owner expand-compatible migration, deploy both-version code, backfill/switch/verify, contract later; rollback data separately.
8. **What makes a good CI/CD pipeline?**  
   Expected answer points: fast deterministic integration, risk-based tests/security/contracts, one immutable artifact, progressive production verification, audit and recovery.
9. **How do you secure a software supply chain?**  
   Expected answer points: reviewed source, isolated short-lived build identity, pinned deps/tools, scan/SBOM/provenance/sign, verify digest at deploy, continuous inventory.
10. **What is Infrastructure as Code state and why protect it?**  
    Expected answer points: maps declaration to actual resources/attributes and may contain sensitive data; remote encryption/lock/version/access/backup.
11. **How do you choose an autoscaling metric?**  
    Expected answer points: correlate with limiting work per capacity, timely/reliable and falls per replica; consider delay, min/max and downstream limits.
12. **What happens if configuration control plane fails?**  
    Expected answer points: validated local last-known-good/default, alert staleness, backoff/jitter, no partial/empty replacement; explicit expiry.
13. **How do workloads retrieve secrets safely?**  
    Expected answer points: platform/workload identity, least-privilege manager access, short lifetime/cache, rotation/revoke/audit; not image/source.
14. **Why can rollback fail?**  
    Expected answer points: new incompatible data/schema/events, external side effects, missing old artifact/config/credentials; may need stop/reconcile/roll forward.
15. **How would you design deployment for a high-traffic API?**  
    Expected answer points: immutable signed artifact, multi-zone replicas, IaC/config/identity, canary plus rolling/blue-green, DB compatibility, SLO/business gates, autoscaling and recovery.
