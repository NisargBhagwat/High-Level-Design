# Secrets Management

## 1. Definition

A secret is confidential data that grants access or cryptographic capability: database passwords, API keys, private keys, OAuth client secrets, signing keys, and tokens.

Secrets management controls creation, storage, distribution, use, rotation, revocation, recovery, and audit.

## 2. Problem It Solves

Hard-coded secrets leak through source control, images, logs, CI output, backups, developer laptops, and copied configuration. They are difficult to inventory and rotate.

A centralized secret system provides controlled retrieval, encryption, policy, versioning, rotation, and audit.

## 3. Prefer No Long-Lived Secret

Best hierarchy:

1. Workload identity/role with short-lived credentials
2. Dynamically issued short-lived secret
3. Centrally managed rotating static secret
4. Hard-coded/shared long-lived secret (avoid)

Eliminating a stored credential is better than storing it more carefully.

## 4. Reference Flow

```mermaid
sequenceDiagram
    participant W as Workload
    participant I as Identity system
    participant S as Secrets manager
    participant D as Database
    W->>I: Prove workload identity
    I-->>W: Short-lived credential
    W->>S: Authorized secret request
    S-->>W: Current version or dynamic credential
    W->>D: Connect with bounded credential
```

Bootstrap should use workload/platform identity, not another static secret hidden beside the app.

## 5. Secret Lifecycle

- Generate using secure randomness
- Assign owner, purpose, scope, environment, expiry
- Store encrypted under controlled keys
- Deliver only to authorized workload
- Cache/use for minimal duration
- Rotate with overlap where needed
- Revoke on compromise/retirement
- Delete after dependencies/retention permit
- Audit every lifecycle operation

## 6. Storage and Access

Use a dedicated secrets manager/key vault/HSM as appropriate. Apply least-privilege permissions to exact secret paths/actions and separate administrators from consumers.

Encryption at rest is insufficient if every workload can call `GetSecretValue` for every secret.

## 7. Delivery Patterns

- Runtime API fetch using workload identity
- Sidecar/agent writing protected in-memory/file mount
- Platform injection into process/container
- Dynamic credential broker

Environment variables are convenient but can leak through diagnostics, process inspection, crash dumps, or child processes. Choose delivery based on platform threat model.

## 8. In-Memory Handling

Keep plaintext only as long as necessary, avoid copies/logging, restrict debug/core dumps, and clear buffers where language/runtime permits.

A fully compromised process can usually access secrets it legitimately uses; focus on blast radius, short lifetime, and detection.

## 9. Rotation

Safe static-secret rotation often needs two valid versions:

1. Create new credential.
2. Make consumer able to retrieve/use it.
3. Shift connections/traffic.
4. Verify old credential no longer used.
5. Revoke old credential.

Alternating-user database rotation can avoid changing the credential currently serving connections.

## 10. Dynamic Secrets

A broker issues short-lived database/cloud credentials per workload/request.

Benefits: automatic expiry, attribution, smaller compromise window. Costs: issuance dependency, integration complexity, lease renewal, and outage behavior.

## 11. Secret Versioning and Caching

Versioning supports overlap/rollback. Client caching reduces latency and secrets-manager load but extends revocation/rotation delay.

Use bounded TTL, refresh before expiry, single-flight refresh, fallback policy, and metrics. Never cache indefinitely.

## 12. Build and CI/CD Secrets

- Use CI identity/secret integration
- Restrict by repository/environment/branch/job
- Mask logs but assume masking is imperfect
- Prevent untrusted pull-request code accessing production secrets
- Use separate build and runtime credentials
- Scan source/history/images/artifacts for leaks

## 13. Secret Leakage Response

Do not only delete from current source; history and clones retain it.

1. Revoke/rotate immediately.
2. Find exposure scope and use.
3. Remove from code/history/artifacts where appropriate.
4. Review audit logs and downstream effects.
5. Improve scanning/policy/bootstrap.

## 14. Break-Glass and Recovery

Secrets manager can fail or access policy can lock everyone out. Maintain tightly controlled emergency procedures/credentials with dual control, offline/protected backup where required, expiry, alerts, and regular tests.

Backup encrypted secrets and key metadata; verify restore/decrypt in DR.

## 15. Multi-Region

Replicate only required secrets with controlled key/policy boundaries. Define lag, rotation order, primary authority, failover, and emergency revoke.

The recovery Region must not require the failed Region to retrieve its startup secrets.

## 16. Kubernetes and Containers

Base64-encoded Kubernetes Secret is not encryption by itself. Use encryption at rest, RBAC, workload identity/external secrets integration, namespace isolation, no image embedding, and avoid broad environment exposure.

Restrict who can exec/debug pods because they can read workload secrets.

## 17. AWS-Oriented Example

AWS Secrets Manager stores versions encrypted with KMS and supports rotation/integration. Workloads use IAM roles to fetch only named secrets. KMS key policy/encryption context can further constrain use.

Parameter Store can manage configuration/secrets for suitable cases; KMS/CloudHSM handle key-management boundaries. Choose by lifecycle and threat model, not only price.

## 18. Availability and Failure Policy

If the manager is unavailable, existing pooled connections/cached bounded secrets may continue. New retrievals can fail.

Do not fall back to a hard-coded universal credential. Design cache lifetime, retries with jitter, circuit breaker, startup behavior, and recovery around secret expiry/security risk.

## 19. Observability and Testing

Audit create/read/update/delete, policy changes, failed access, rotation, break-glass, unusual workload/Region, and old-version use without logging values.

Test rotation under live traffic, revoked credential, cache expiry, manager/KMS outage, bootstrapping, least privilege, leak scanning, DR restore, and break-glass.

## 20. Advantages

- Central inventory/policy/audit
- Encrypted controlled distribution
- Rotation/versioning and dynamic credentials
- Smaller hard-coded credential exposure

## 21. Limitations and New Problems

- High-value availability/security dependency
- Bootstrap identity problem
- Rotation compatibility and caching lag
- Running process can access needed plaintext
- Cost and operational complexity

## 22. Common Mistakes

- Secret in source/image/client bundle
- Base64 called encryption
- One bootstrap secret for everything
- Broad wildcard read permission
- Rotation without overlap/consumer reload
- Secret in URL/log/CLI history
- No owner/expiry/inventory
- Untested manager outage/break-glass/restore

## 23. Design Checklist

- Can workload identity eliminate this secret?
- Who owns it and which exact consumers need it?
- How is it generated, delivered, cached, rotated, revoked?
- Is bootstrap free of static universal secrets?
- Are CI/dev/test/prod separated?
- Can logs/debug/artifacts expose it?
- What is manager/KMS/Region failure behavior?
- How do leak response, break-glass, backup, and DR work?
- Are reads and policy changes audited?

## 24. Interview Summary

Secrets management is a lifecycle system, not an encrypted `.env` file. Prefer workload identity and dynamic short-lived credentials, otherwise centrally store, narrowly authorize, version, rotate, revoke, scan, and audit secrets. Bootstrap using platform identity, bound caches to revocation needs, design live rotation and manager outages, and protect CI, logs, containers, backups, DR, and break-glass. A compromised process can read secrets it uses, so minimize scope and lifetime.

## 25. Popular Interview Questions

### 1. Why not store secrets in source/environment files?

Expected answer points:

- Leak through history/images/logs/laptops and poor rotation/inventory.
- Runtime identity plus centralized manager gives policy/version/audit.

### 2. What is the bootstrap problem?

Expected answer points:

- Workload needs identity to retrieve first secret.
- Use platform/workload role/certificate, not another embedded universal secret.

### 3. Dynamic vs static secrets?

Expected answer points:

- Short-lived issued credentials expire/attribute naturally.
- Static needs overlap rotation/revocation and has larger theft window.

### 4. How rotate DB password without downtime?

Expected answer points:

- Create/allow new, update consumers/pools, verify, revoke old.
- Dual/alternating user or overlap with observed migration.

### 5. Are environment variables safe?

Expected answer points:

- Convenient but can leak via diagnostics/process/crash/children.
- Evaluate platform and prefer runtime API/protected mount when stronger boundary needed.

### 6. What if secrets manager is down?

Expected answer points:

- Bounded cache/existing connections may continue by policy.
- Retry/backoff, HA/DR, fail securely, no hard-coded fallback.

### 7. How respond to committed secret?

Expected answer points:

- Revoke/rotate first; deletion from latest code is insufficient.
- Investigate use/history/artifacts and improve scanning/policy.

### 8. How protect Kubernetes secrets?

Expected answer points:

- Base64 not encryption; at-rest encryption, RBAC, workload identity/external manager.
- Limit pod exec/debug and avoid image/env leakage.

### 9. What should be audited?

Expected answer points:

- Lifecycle/read/policy/rotation/break-glass/failures with identity/context.
- Never secret values.

### 10. Secrets vs encryption keys?

Expected answer points:

- Keys are high-value secrets often requiring KMS/HSM nonexportable controls.
- Secrets manager handles application credentials/lifecycle; boundaries can integrate.
