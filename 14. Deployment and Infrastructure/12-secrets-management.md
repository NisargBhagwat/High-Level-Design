# Secrets Management for Deployment and Infrastructure

## 1. What a Secret Is

A secret is confidential data that grants access or cryptographic capability.

Examples:

- Database password
- API credential
- Private key
- OAuth client secret
- Signing/encryption key
- Short-lived access token
- Certificate private key

Secrets management controls creation, storage, access, delivery, use, rotation, revocation, audit, backup, and recovery.

## 2. The Problem Before Secret Management

Hard-coded or manually copied secrets leak through:

- Source and Git history
- Container image layers
- CI logs and artifacts
- `.env` files and laptops
- Shell history/process arguments
- Shared documents/chat/tickets
- Backups and crash dumps

They are hard to inventory, rotate, revoke, attribute, and recover.

A secret manager centralizes lifecycle and access, but also becomes critical security and availability infrastructure.

## 3. Prefer Identity Over Stored Secrets

Preferred hierarchy:

1. Workload identity with short-lived credentials
2. Dynamically issued short-lived secret
3. Centrally stored rotating static secret
4. Shared/hard-coded long-lived secret (avoid)

Example:

~~~text
Pod/task proves workload identity
-> cloud issues short-lived role credential
-> workload accesses only approved database secret/bucket/queue
~~~

Eliminating a long-lived credential is better than storing it carefully.

## 4. Secret Lifecycle

~~~mermaid
flowchart LR
    G["Generate"] --> S["Store encrypted"]
    S --> A["Authorize and deliver"]
    A --> U["Use / cache briefly"]
    U --> R["Rotate"]
    R --> V["Revoke old"]
    V --> D["Delete / archive metadata"]
    A --> O["Audit and detect"]
    R --> O
    V --> O
~~~

Every secret needs:

- Owner
- Purpose
- Environment
- Authorized consumers
- Creation and expiry
- Rotation method/frequency
- Revocation procedure
- Recovery classification

## 5. Bootstrap Problem

A workload needs an identity to retrieve its first secret.

Bad:

~~~text
universal secret in image -> retrieve other secrets
~~~

Better bootstrap:

- Cloud instance/task/Pod role
- Kubernetes workload identity
- Node identity plus attested workload
- Short-lived CI OIDC federation
- Machine certificate provisioned by trusted platform

Bootstrap identity must be narrowly scoped and revocable.

## 6. Storage Architecture

~~~mermaid
sequenceDiagram
    participant W as Workload
    participant I as Identity system
    participant S as Secret manager
    participant D as Database
    W->>I: Prove workload identity
    I-->>W: Short-lived credential
    W->>S: Authorized request for named secret
    S-->>W: Current secret version / dynamic credential
    W->>D: Authenticate
~~~

Secret storage should provide:

- Encryption with managed key policy
- Least-privilege API
- Versioning
- Rotation integration
- Audit
- Replication/backup where required
- Deletion/recovery controls

Encryption at rest is insufficient if every workload can read every secret.

## 7. Delivery Patterns

### Runtime API fetch

Workload authenticates and fetches. Fresh and auditable, but adds client/cache/outage behavior.

### Agent/sidecar or CSI-mounted file

Local component retrieves and writes protected file. Supports rotation notification but adds lifecycle and filesystem permissions.

### Environment variable

Simple, but:

- Fixed for process lifetime
- Can appear in diagnostics, child processes, crash dumps
- Rotation usually needs restart

### Dynamic credential broker

Issues short-lived per-workload credentials. Smaller theft window, with issuance/renewal dependency.

Choose according to platform threat model, rotation, application reload, and availability.

## 8. Secrets in Container Images

Never put secrets in:

~~~dockerfile
ARG NPM_TOKEN
ENV DATABASE_PASSWORD=...
COPY .env /app/.env
~~~

Even if deleted in a later layer, earlier layer/history/cache may retain them.

For private build dependencies:

- Use controlled ephemeral build secret mount.
- Ensure build output/log does not contain value.
- Separate build credential from runtime credential.
- Scope it to read-only package access.
- Scan image/layers/artifacts.

Image registry credentials are also secrets; use runtime/node credential providers and rotation.

## 9. Secrets in CI/CD

Threat boundary:

~~~text
untrusted source code -> CI runner -> production credential
~~~

Controls:

- Pull-request jobs from forks do not receive production secrets.
- Use short-lived OIDC/federated cloud identity.
- Scope by repo, branch, environment, workflow, and job.
- Separate build and deployment roles.
- Use ephemeral runners.
- Mask logs but assume masking can fail.
- Pin/review third-party actions.
- Audit retrieval and deployment.
- Revoke credentials after runner compromise.

Do not pass a secret on a command line where shell tracing/history/process list exposes it.

## 10. Kubernetes Secrets

Kubernetes Secret is an API object for confidential data, but base64 is encoding, not encryption.

Production controls:

- Enable encryption at rest for secret data.
- Restrict `get/list/watch` through RBAC.
- Restrict who can create Pods that mount secrets.
- Mount only into the container that needs it.
- Use namespace/tenant isolation.
- Avoid plaintext manifests in Git.
- Integrate external secret store/CSI/operator where appropriate.
- Restrict `exec`, debug, and privileged access.

A user allowed to create an arbitrary Pod under a powerful ServiceAccount may indirectly access its secrets.

## 11. Secret Caching

Caching reduces manager latency/load and supports short outages, but extends:

- Revocation delay
- Rotation convergence
- Plaintext lifetime

Design:

- Bounded TTL shorter than credential expiry
- Refresh before expiry with jitter
- Single-flight refresh
- Current/previous version overlap
- Clear behavior when refresh fails
- Metrics for version and expiry, never value

Do not cache indefinitely on disk unless it is a separately protected design.

## 12. Rotation Without Downtime

General overlap process:

1. Create new credential/version.
2. Make provider accept old and new.
3. Allow consumers to retrieve/reload new.
4. Move new connections/requests.
5. Observe old-version use reaches zero.
6. Revoke old.
7. Remove old after recovery window.

Rotation is a distributed deployment. Providers, clients, pools, caches, and regions do not switch atomically.

## 13. Database Password Rotation

Single username/password replacement can break existing/new connections during propagation.

Safer dual-user pattern:

~~~text
app_user_a active
create/rotate app_user_b
update consumers to b
drain pools using a
verify no a authentication
revoke/rotate a for next cycle
~~~

Alternative managed rotation depends on database/driver behavior.

Test:

- Long-lived connection pools
- Transaction/retry behavior
- Manager outage during rotation
- Rollback overlap

## 14. Signing-Key Rotation

For JWT/signature keys:

1. Publish new public verification key with unique key ID.
2. Keep old public key available.
3. Start signing with new private key.
4. Wait for all old signed artifacts to expire plus skew.
5. Remove/revoke old verification key according to policy.

Consumers select verification key by ID. Never change key material behind the same ambiguous identifier.

Encryption-key rotation may require key wrapping/re-encryption strategy; deleting an old key can make old data unrecoverable.

## 15. Certificates

Certificate lifecycle includes:

- Private-key generation/storage
- CSR/issuance
- Trust chain
- Distribution
- Renewal before expiry
- Reload without downtime
- Revocation where applicable

Monitor expiry from the consumer's view. A certificate file can renew while the process continues serving the old in-memory certificate.

## 16. Secret Manager Availability

Manager/control plane outage:

- Existing processes may continue with bounded cache/connection.
- New process startup may fail.
- Autoscaling and disaster recovery may fail.
- Rotation/renewal can miss expiry.

Design:

- Multi-zone service and regional strategy
- Bounded cached credentials
- Startup retry/backoff with deadline
- Minimum warm capacity
- Alert before credential expiry
- No hard-coded universal fallback

Security and availability trade off: a longer cache survives outage but delays revoke.

## 17. Dynamic Secrets

A broker may issue database/cloud credentials with short lease:

~~~text
workload identity -> request scoped DB credential
-> credential expires in 30 minutes
~~~

Benefits:

- Automatic expiry
- Better attribution
- Smaller compromise window
- No shared static password

Costs:

- Issuance/renewal availability
- Application/driver integration
- Lease and connection-pool behavior
- Revocation semantics
- Higher request volume to broker

## 18. Multi-Region and Disaster Recovery

Recovery region needs access to:

- Required secret versions
- Decryption/signing keys
- Workload identity and policies
- Certificates/trust
- Secret manager endpoint

Define:

- Primary authority
- Replication lag/order
- Rotation coordination
- Regional independent startup
- Emergency revoke
- Data residency

The recovery region must not call the failed region to retrieve its startup credential.

Backup:

- Encrypted secret metadata/versions where required
- Key policies/material according to key design
- Access configuration
- Restore/decrypt test

## 19. Revocation and Incident Response

When a secret leaks:

1. Revoke/rotate immediately according to impact.
2. Identify affected identity, scope, versions, and environments.
3. Review access/use audit logs.
4. Replace dependent connections/artifacts.
5. Remove from source/history/images/artifacts where appropriate.
6. Rebuild images if any layer contained it.
7. Reconcile unauthorized actions/data access.
8. Improve prevention/detection.

Deleting the current Git line does not remove history or revoke capability.

## 20. Audit and Detection

Log metadata, never secret value:

- Create/update/delete
- Read/retrieve
- Policy/access changes
- Rotation/revocation
- Failed/denied access
- Old version use
- Unusual region/workload/volume
- Break-glass use

Alerts need context and owner. Some high-volume legitimate retrieval should use anomaly/rate detection rather than alert every read.

## 21. Break-Glass

Emergency access must be:

- Rare and documented
- Strongly authenticated
- Time-limited
- Least privilege
- Dual-approved where risk requires
- Immediately alerted/audited
- Reviewed afterward
- Regularly tested

Break-glass credentials stored beside normal credentials and never tested will fail when needed or become a bypass.

## 22. Secret Values in Memory and Logs

Once a process legitimately receives a secret, a full process compromise can often read it.

Reduce impact:

- Short lifetime/scope
- Do not log or include in errors/traces
- Avoid unnecessary copies
- Protect debug/core dumps
- Restrict child processes
- Clear buffers where practical
- Use hardware-backed key operations when key must not be exportable

Redaction is defense in depth, not permission to log secrets first.

## 23. Secret vs Config vs Encryption Key

- **Config:** non-confidential behavior value.
- **Secret:** confidential capability.
- **Encryption key:** secret with stronger lifecycle, algorithm, rotation, backup, and often HSM/KMS boundary.
- **Reference:** non-secret identifier/path to secret.

Store references in deployment configuration:

~~~text
DATABASE_SECRET_ID=/production/orders/database
~~~

not the secret value.

## 24. AWS Example

Possible design:

- ECS task role or EKS workload identity provides bootstrap identity.
- AWS Secrets Manager stores/version/rotates supported secrets.
- Systems Manager Parameter Store handles appropriate parameters.
- AWS KMS protects encryption keys and can perform cryptographic operations.
- AWS Certificate Manager manages supported certificates.
- CloudTrail records access/control changes.

Workload policy grants only named secret/version actions required. Secrets Manager plus KMS does not help if IAM allows every task to retrieve every secret.

## 25. Common Mistakes

- Secret in source, image, client bundle, URL, or log
- Base64 called encryption
- Long-lived universal bootstrap key
- Broad wildcard secret read
- CI exposes production secret to pull request
- Rotation without overlap/reload
- Cache never expires
- Old signing key removed before token expiry
- Secret manager outage not tested
- Recovery region depends on failed region
- No owner/expiry/inventory
- Break-glass unaudited or unusable

## 26. Secrets Checklist

- Can workload identity eliminate the stored secret?
- Owner, purpose, consumers, scope, expiry, and classification are known.
- Bootstrap uses short-lived platform identity.
- Secret is absent from source, images, plans/state, logs, and client bundles.
- Storage/API and encryption keys use least privilege and audit.
- Delivery method and in-memory exposure fit threat model.
- Cache TTL, expiry, refresh, and manager-outage behavior are defined.
- Rotation supports old/new overlap and observed migration.
- CI untrusted code cannot access production secrets.
- Kubernetes/container debug, RBAC, mounts, and runtime permissions are controlled.
- Multi-region, backup/key recovery, revoke, and break-glass are tested.
- Leak response rebuilds/revokes and reconciles actual unauthorized use.

## 27. Popular Interview Questions

1. **What is secrets management?**  
   Expected answer points: lifecycle of confidential capability from generate/store/deliver/use through rotate/revoke/audit/recover.
2. **Why not store secrets in source or container images?**  
   Expected answer points: history/layers/caches/artifacts replicate values and rotation/revocation/audit are poor.
3. **What is the bootstrap problem?**  
   Expected answer points: identity needed to retrieve first secret; use platform/workload/OIDC short-lived identity, not universal embedded key.
4. **How do you rotate a database password without downtime?**  
   Expected answer points: dual versions/users, provider accepts, consumers reload/new pools, observe old use, revoke after drain.
5. **Are environment variables safe for secrets?**  
   Expected answer points: convenient but process/diagnostic/child/crash exposure and no live rotation; choose by threat model.
6. **What if the secret manager is unavailable?**  
   Expected answer points: bounded cache/existing connections, retry/backoff, minimum warm capacity, expiry alert, no hard-coded fallback.
7. **Why prefer dynamic secrets?**  
   Expected answer points: short expiry/attribution/smaller theft window; issuance/renewal/integration availability costs.
8. **How should CI access AWS/cloud?**  
   Expected answer points: OIDC/federated short-lived scoped role, branch/environment restrictions; no long-lived access key.
9. **Are Kubernetes Secrets encrypted?**  
   Expected answer points: base64 is not encryption and etcd encryption/RBAC/access-to-Pod creation/external manager controls are needed.
10. **How do you rotate JWT signing keys?**  
    Expected answer points: unique key ID, publish new public key, sign new, retain old verification through token lifetime/skew, then retire.
11. **What must DR include for secrets?**  
    Expected answer points: replicated/recoverable versions, keys/policies/identity/certs, regional independence and tested decrypt/startup.
12. **What do you do after a secret leak?**  
    Expected answer points: revoke/rotate, scope/audit use, rebuild/remove artifacts/history, reconcile impact, improve controls.
