# Blue-Green Deployment

## 1. What Blue-Green Deployment Is

Blue-green deployment maintains two production-capable environments:

- **Blue:** currently serving production.
- **Green:** new version prepared and validated.

Traffic is switched from blue to green after green is ready.

~~~mermaid
flowchart LR
    C["Clients"] --> R["Traffic router"]
    R -->|"100% before"| B["Blue v1"]
    R -. "0% before" .-> G["Green v2"]
    B --> D[("Compatible data services")]
    G --> D
~~~

After cutover, blue is retained temporarily for rapid traffic rollback.

## 2. The Problem Before Blue-Green

In-place or rolling deployment modifies the serving environment:

- Old and new versions may share one fleet.
- A failed rollout requires replacing instances again.
- Environment-level changes can leave partially updated capacity.
- Pre-production checks may not use production-like infrastructure.

Blue-green creates an isolated new environment and makes release a routing decision.

## 3. Basic Flow

1. Blue serves production.
2. Provision/update green with new immutable artifacts and infrastructure.
3. Connect green to compatible data/dependencies.
4. Run smoke, integration, security, and performance checks.
5. Warm caches/connections safely.
6. Shift traffic to green.
7. Monitor technical and business outcomes.
8. Switch traffic back to blue if safe and required.
9. Keep blue for a defined observation period.
10. Decommission blue and promote green as new baseline.

## 4. Advantages

- Strong application-environment isolation
- Production-like validation before cutover
- Fast routing rollback for application/runtime defects
- Minimal application downtime when routing is fast
- Avoids a partially updated serving fleet
- Useful for immutable infrastructure replacement
- Clear old/new comparison

## 5. Limitations and New Problems

- Approximately duplicate compute/environment capacity temporarily
- Data tier is rarely duplicated or instantly reversible
- Environment drift can invalidate testing
- Traffic cutover can cause a large sudden load
- Cache, connection, and autoscaling warm-up
- Background workers/schedules can run twice
- DNS cutover may be slow/inconsistent
- In-flight sessions/connections remain on blue
- External side effects cannot be undone by routing back

"Instant rollback" applies only to traffic and compatible application state.

## 6. What Is Duplicated?

Possible boundaries:

### Application-only blue-green

Duplicate compute/services; share database, broker, cache, and storage.

**Pros:** lower cost, simple data continuity.  
**Cons:** shared schema/state must support both versions; shared failures affect both.

### Full-stack blue-green

Duplicate application and more infrastructure/data.

**Pros:** stronger isolation and infrastructure validation.  
**Cons:** data synchronization, cutover consistency, cost, and rollback become much harder.

Most systems duplicate stateless application infrastructure while using compatible shared durable stores.

## 7. Traffic-Switch Mechanisms

### Load balancer target switch

Fast centralized change; existing connections may remain on old targets.

### Weighted routing

Shift gradually, combining blue-green with canary.

### Service mesh/proxy route

Fine-grained internal routing; control/data-plane complexity.

### DNS

Broadly applicable but caches and TTL make convergence non-instant. Both environments must remain valid during the maximum realistic cache period.

### Kubernetes Service selector

Switch selector/route between labeled workloads. A mistaken broad selector can send traffic to both.

Choose based on convergence, rollback speed, session behavior, scope, and observability.

## 8. Database Compatibility

Blue and green commonly share one database, so both versions must operate concurrently.

Use expand-migrate-contract:

~~~text
schema expanded -> blue and green compatible
traffic switches -> verify green
blue retired -> later contract/removal
~~~

Avoid:

- Green requires a column blue cannot tolerate.
- Green changes existing field meaning.
- Green writes state blue cannot read during rollback.
- Schema cleanup occurs at the same time as cutover.

If green performs irreversible data migration, switching traffic back may not restore correctness.

## 9. Data Duplication and Synchronization

If blue and green have separate databases, decide:

- Source of truth before/during/after cutover
- Initial copy and change-data capture
- Replication direction
- Write freeze or dual-write behavior
- Consistency/freshness
- Conflict handling
- Validation/reconciliation
- Rollback direction

Bidirectional dual write is especially risky. Duplicate events, order conflicts, and clock/order issues can corrupt state.

For many applications, use shared backward-compatible data rather than attempting instant database blue-green.

## 10. Background Jobs and Consumers

Do not let both environments perform the same side effect unintentionally.

Options:

- Keep workers active only in the serving environment.
- Separate API and worker cutovers.
- Use one durable queue consumer group with controlled membership.
- Use leader/singleton lease for schedules.
- Make all handlers idempotent.
- Tag environment and suppress green side effects during validation.

Synthetic validation must not send real emails, charge cards, or mutate production state accidentally.

## 11. Validation Before Cutover

Validate green through a private/test route:

- Startup/readiness
- Dependency connectivity and authorization
- Database schema compatibility
- API/contract tests
- Synthetic critical journeys
- Security/policy checks
- Capacity/resource limits
- Observability and alerts
- Configuration/secrets versions
- Migration status

Pre-cutover tests cannot perfectly reproduce production traffic, data variety, and concurrency. Post-cutover monitoring remains essential.

## 12. Warm-Up

Green may start cold:

- Empty local/distributed cache
- New connection pools
- JIT compilation
- Lazy dependency loading
- Autoscaler at minimum
- DNS/TLS/session initialization

Warm safely:

- Preload immutable/reference data.
- Send synthetic or mirrored read-only traffic.
- Gradually weight production traffic.
- Pre-scale for expected cutover load.
- Bound cache prefill to avoid dependency overload.

Warming against production must not trigger unsafe writes.

## 13. Cutover Plan

Define:

- Change owner and approver
- Exact routing object/change
- Preconditions and health gates
- Traffic switch time/convergence
- In-flight request/connection behavior
- Observation window
- Rollback and roll-forward thresholds
- Communication and incident roles
- Blue retention period

Example:

~~~text
T-30 min: freeze unrelated infrastructure changes
T-20 min: scale/warm green
T-10 min: synthetic journeys and schema check
T: route 5% then 100% after verification
T+30 min: retain blue, monitor
T+24 h: decommission blue if rollback window closes
~~~

The 5% step makes this a blue-green environment strategy combined with canary exposure.

## 14. Rollback

Traffic rollback:

1. Stop new traffic to green.
2. Route to blue.
3. Confirm blue has capacity and compatible credentials/config.
4. Drain/stop green side effects.
5. Reconcile requests processed during green period.

Rollback may be unsafe if:

- Green wrote incompatible data.
- Database schema was destructively changed.
- Messages/events cannot be read by blue.
- Green changed external systems.
- Blue credentials/config expired.
- Blue scaled down or drifted.

Continuously test that retained blue can actually serve.

## 15. Sessions and Connections

For stateless sessions, new requests can switch easily.

For server-local session state:

- Users routed to green may appear logged out.
- Sticky connections remain on blue.
- Rollback may lose new session state.

Prefer external/shared session storage or compatible signed tokens.

For long-lived connections:

- Drain blue for bounded time.
- Notify clients to reconnect.
- Preserve protocol compatibility.
- Track connections by environment/version.

## 16. Environment Drift

If blue was patched manually and green is built from IaC, green may not match assumed production behavior.

Prevent drift:

- Build both from the same versioned modules.
- Use immutable images/machine templates.
- Recreate environments regularly.
- Compare IaC plans/config/policy.
- Avoid manual changes or reconcile them back to code.
- Keep data/dependency differences documented.

Blue-green is strongest when environments are disposable outputs of the same automation.

## 17. Capacity and Cost

Green must handle production traffic before cutover.

Account for:

- Duplicate compute/load balancers
- Database connections from both environments
- Cache and dependency load during warm-up
- IP/subnet capacity
- Registry/image pulls
- Observability volume
- Autoscaling lag

Keeping blue at full size for a long rollback window is expensive. Scaling it down weakens rollback speed. State the chosen trade-off.

## 18. Security and Secrets

- Green uses production-equivalent least-privilege identity.
- Do not copy secret plaintext into IaC or images.
- Blue credentials remain valid during rollback window.
- Rotate/revoke old environment identity after decommission.
- Prevent test routes from bypassing normal authentication.
- Audit routing and environment changes.
- Ensure green cannot run unauthorized production side effects during validation.

Duplicated environments increase the temporary attack surface and secret consumers.

## 19. Observability

Dimension telemetry by:

- Environment color
- Application version/digest
- Region/zone
- Route/tenant/client cohort

Compare:

- Rate, errors, tail latency, saturation
- Dependency behavior
- Resource use
- Business success/rejection
- Data reconciliation
- Queue/event effects

Do not combine blue and green into one average that hides a regression.

## 20. Blue-Green vs Rolling

| Dimension | Rolling | Blue-green |
|---|---|---|
| Environments | Shared fleet, gradual replacement | Two parallel environments |
| Temporary capacity | Configurable surge | Often near full duplicate |
| Version mixing | Yes in one fleet | Separated until traffic switch |
| Rollback | Roll old version through fleet | Route back if state compatible |
| Pre-cutover validation | Limited new subset | Full green environment |
| Cost | Usually lower | Usually higher |
| Data problem | Compatible mixed versions | Still compatible/shared or sync complexity |

## 21. Blue-Green vs Disaster Recovery

Blue-green environments are usually in the same production system/region and optimized for deployment rollback.

Disaster recovery handles loss/corruption of a larger failure domain and needs:

- Independent region/site
- Data replication/backup
- RTO/RPO
- Dependency and identity recovery

Do not count green as DR unless it meets the full independent failure and data-recovery design.

## 22. Kubernetes Example

Two Deployments:

~~~text
orders-blue  labels: app=orders, color=blue
orders-green labels: app=orders, color=green
~~~

Service before:

~~~yaml
spec:
  selector:
    app: orders
    color: blue
~~~

Cutover changes `color` to `green`.

Production systems should use versioned declarative changes, precondition checks, rollout tooling, and verified rollback. A manual selector typo can remove all endpoints or mix environments.

## 23. AWS Example

Possible AWS mechanisms:

- Two ECS task sets or EKS workloads behind an Application Load Balancer
- CodeDeploy blue-green deployment for supported compute
- Two Auto Scaling groups/target groups
- Route 53 DNS switch for broader environments
- Weighted ALB/Route 53 routing for gradual exposure

The application databases, queues, object storage, secrets, and IAM need compatible cutover behavior. CodeDeploy or load-balancer switching does not make data rollback automatic.

## 24. Common Mistakes

- Calling two versions blue-green without production-capable green
- Sharing a destructively changed database
- Assuming routing rollback undoes writes/side effects
- Running schedulers/workers twice
- Green not warmed or capacity tested
- DNS TTL treated as exact convergence
- Blue credentials/capacity removed too early
- Manual environment drift
- Synthetic checks perform real side effects
- No telemetry dimension by environment
- Keeping both indefinitely without lifecycle/cost owner
- Treating blue-green as disaster recovery

## 25. Blue-Green Checklist

- Blue and green boundary and shared resources are documented.
- Green is built from versioned immutable IaC/artifacts.
- Both versions are database/event/cache compatible.
- Green capacity, dependencies, credentials, and observability are ready.
- Background jobs/consumers cannot duplicate effects.
- Warm-up and production-safe validation are defined.
- Routing mechanism, convergence, in-flight behavior, and owner are known.
- Technical/business gates and observation period are explicit.
- Blue remains tested, compatible, and sufficiently provisioned for rollback.
- Data/external side effects have reconciliation/roll-forward plan.
- Environment identities/secrets are revoked after decommission.
- Cost and blue retention window are intentional.

## 26. Popular Interview Questions

1. **What is blue-green deployment?**  
   Expected answer points: parallel production-capable old/new environments; validate green then switch traffic, retain blue temporarily.
2. **What problem does it solve?**  
   Expected answer points: isolates new environment, minimizes cutover downtime, faster traffic rollback than rebuilding old fleet.
3. **Does blue-green duplicate the database?**  
   Expected answer points: usually duplicate stateless app and share compatible data; separate DB adds sync/source-of-truth/conflict complexity.
4. **Why is rollback not always instant or safe?**  
   Expected answer points: traffic switches fast, but data/schema/events/external effects may be incompatible or irreversible.
5. **How do you prevent duplicate background jobs?**  
   Expected answer points: active environment control, separate worker cutover, consumer group/leader lease, idempotency, safe validation.
6. **How can traffic be switched?**  
   Expected answer points: load balancer/weighted route, proxy/mesh, Service selector, DNS; convergence and existing connections differ.
7. **How do you warm green?**  
   Expected answer points: pre-scale, initialize pools/caches, safe synthetic/mirrored reads or gradual traffic; protect dependencies/side effects.
8. **Blue-green versus rolling?**  
   Expected answer points: isolated parallel environment and route rollback versus shared fleet batch replacement with lower capacity cost.
9. **How should database schema change?**  
   Expected answer points: expand-migrate-contract so blue/green coexist; delay destructive cleanup until rollback window closes.
10. **What causes environment drift?**  
    Expected answer points: manual patches/config differences; prevent with same IaC/modules, immutable artifacts, regular recreation/comparison.
11. **What metrics gate cutover?**  
    Expected answer points: readiness plus error/latency/saturation, dependencies, business outcomes, data/queue behavior separated by color/version.
12. **Is blue-green a DR strategy?**  
    Expected answer points: not automatically; DR requires independent failure domain, data recovery/replication, dependencies, tested RTO/RPO.
