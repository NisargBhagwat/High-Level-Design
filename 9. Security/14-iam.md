# Identity and Access Management (IAM)

## 1. Definition

IAM is the system of identities, credentials, policies, roles, and governance that controls who or what can access infrastructure and services.

It covers workforce users, workloads, automation, external partners, accounts, resources, and privileged administration.

## 2. Problem It Solves

Shared administrator accounts and embedded access keys provide no least privilege, attribution, or reliable offboarding. IAM establishes named/federated principals and policy-controlled access.

## 3. IAM Building Blocks

- Principal: user, role, service/workload, federated session
- Credential: password, MFA, certificate, access token/key, temporary session
- Policy: actions/resources/conditions and allow/deny
- Resource policy: access attached to resource
- Trust policy: who may assume role
- Audit: who requested what, when, where, and result

## 4. Human Identity

Prefer workforce federation from a central IdP with MFA and short-lived sessions. This centralizes joiner/mover/leaver lifecycle and avoids many long-lived cloud users/keys.

Privileged access should be separate, time-bound, approved, and monitored.

## 5. Workload Identity

Workloads should assume roles/use platform identity to receive temporary credentials. Bind identity to deployment/service account and grant only required APIs/resources.

Do not distribute one static access key to every service.

## 6. Role Assumption

```mermaid
sequenceDiagram
    participant P as Principal/workload
    participant I as IAM/STS
    participant R as Cloud resource
    P->>I: Authenticate and request allowed role
    I->>I: Evaluate trust, policy, conditions
    I-->>P: Short-lived scoped credentials
    P->>R: Signed request
    R->>R: Evaluate identity/resource policies
    R-->>P: Allow or deny
```

Temporary credentials reduce long-term rotation/revocation burden but still require secure delivery and scope.

## 7. Least Privilege

Restrict:

- Actions
- Resource ARNs/identifiers
- Conditions: account, network, tag, MFA, time, source service
- Session duration
- Which principals may assume roles

Start with required access, use observed activity to refine, and remove unused permissions.

## 8. Policy Evaluation

At HLD level, understand:

- Multiple policy types may combine.
- Explicit deny generally overrides allow.
- Absence of allow is denied.
- Trust to assume role and permission after assumption are separate.
- Resource/account organization guardrails can restrict delegated admins.

Exact provider evaluation rules must be checked in official documentation.

## 9. Identity vs Resource Policies

- Identity policy grants what a principal may request.
- Resource policy states who may access that resource.

Cross-account access often requires compatible trust/resource/identity policy. Avoid broad public principals and wildcard resources.

## 10. Service Roles and Confused Deputy

A service with broad privilege may be tricked into acting for unauthorized caller. Bind delegated requests to intended tenant/resource and use conditions such as source account/resource/audience where supported.

Preserve both caller and service identity in audit.

## 11. RBAC and ABAC in IAM

- Roles map job/workload responsibilities.
- Tags/conditions enable attribute-based controls.

Tag-based ABAC requires governance: who can set principal/resource tags? If users can change authorization tags, they can escalate privilege.

## 12. Permission Boundaries and Guardrails

Organizations can delegate policy creation while enforcing a maximum permission boundary and organization-wide controls.

Guardrails do not grant access; they constrain possible grants. Test interactions so delegated roles are functional but cannot escape.

## 13. Privileged and Root Access

Protect root/break-glass credentials strongly, avoid routine use, require phishing-resistant MFA where possible, alert on use, and test recovery.

Separate production admin from normal developer identity and use just-in-time elevation.

## 14. Credential Lifecycle

- Inventory owners and purpose
- Prefer temporary credentials
- Rotate unavoidable long-lived keys
- Disable/remove unused credentials
- Revoke immediately on compromise/offboarding
- Monitor last use and anomalous source
- Never commit credentials

## 15. Cross-Account Architecture

Separate production, nonproduction, security/logging, and shared services into accounts/projects to reduce blast radius. Use central federation and role assumption rather than shared credentials.

Account boundary adds isolation but policies, logging, network, and incident response must span it.

## 16. AWS-Oriented Example

AWS IAM roles and STS issue temporary credentials. IAM Identity Center/federation supports workforce access. IAM Access Analyzer assists policy validation/access review; Organizations service control policies provide guardrails.

AWS recommends temporary credentials, MFA, least privilege, and regular removal of unused access.

## 17. Application IAM vs Cloud IAM

Cloud IAM controls infrastructure APIs/resources. Application RBAC/ABAC controls business resources such as orders and comments.

Do not expose cloud role names directly as the entire product authorization model.

## 18. Availability and Recovery

IAM/STS/IdP is a critical dependency. Existing temporary credentials may work until expiry; new sessions/role assumptions may fail.

Use regional/global endpoint strategy per provider, cached credentials only within valid lifetime, local data-plane authorization where supported, and tested break-glass. Never fail open.

## 19. Observability and Testing

Centralize immutable audit for sign-in, role assumption, policy/trust changes, key creation/use, denied calls, root/break-glass, cross-account, and privilege escalation indicators.

Test effective permission, explicit deny, trust-policy scope, cross-account access, tag mutation, unused permission removal, IdP/STS outage, key leak, and offboarding.

## 20. Advantages

- Named accountable identities
- Least privilege and temporary credentials
- Central federation/offboarding
- Policy guardrails and audit
- Account/resource isolation

## 21. Limitations and New Problems

- Policy complexity and hidden interactions
- Privilege creep/wildcards
- IAM/IdP dependency
- Cross-account trust mistakes
- Tag/policy administrator escalation
- Human review difficulty at scale

## 22. Common Mistakes

- Shared root/admin account
- Long-lived access keys for workloads
- Wildcard action/resource
- Role trust open to broad principals
- No MFA/federation/offboarding
- Treating permission boundary as grant
- Uncontrolled authorization tags
- Cloud IAM confused with app authorization
- Audit logs stored in same mutable admin boundary

## 23. Design Checklist

- Which human/workload/external principals exist?
- Can all use federation/roles/temporary credentials?
- What exact actions/resources/conditions are needed?
- Who can assume each role and set policy/tags?
- What account/project boundaries and guardrails apply?
- How are privileged/JIT/root/break-glass accesses controlled?
- How are credentials reviewed, rotated, revoked, offboarded?
- What happens during IdP/STS failure?
- Are audit logs centralized and protected?

## 24. Interview Summary

IAM governs infrastructure identities, temporary credentials, roles, trust, permissions, guardrails, and audit. Prefer federation with MFA for humans and workload roles for services, apply least privilege to action/resource/conditions, separate trust from permissions, and use account boundaries and organization guardrails. Protect root and privileged elevation, control who can edit policies/tags, remove long-lived/unused credentials, test cross-account trust, and centralize immutable audit. Application authorization remains a separate domain layer.

## 25. Popular Interview Questions

### 1. What is IAM?

Expected answer points:

- Identities, credentials, policies, roles, governance for infrastructure/resources.
- Covers humans and workloads with audit/lifecycle.

### 2. Why temporary credentials?

Expected answer points:

- Bounded lifetime/automatic expiry and no static distribution/rotation.
- Still scope and protect assumption/delivery.

### 3. User vs role?

Expected answer points:

- User is persistent identity; role is assumable permission/trust identity with temporary session.
- Prefer federation/role for humans/workloads.

### 4. Trust policy vs permission policy?

Expected answer points:

- Trust controls who can assume; permission controls what assumed role can do.
- Both must be narrow.

### 5. What is least privilege?

Expected answer points:

- Minimum action/resource/context/duration needed.
- Review observed use and remove unused access.

### 6. Explicit deny?

Expected answer points:

- Typically overrides allow; missing allow denies.
- Useful guardrail, but know provider evaluation details.

### 7. What is a permission boundary?

Expected answer points:

- Maximum permissions delegated principal/role can receive.
- Constrains but does not itself grant access.

### 8. How can tag-based ABAC escalate privilege?

Expected answer points:

- User who can set authorization tags may label self/resource into access.
- Restrict/tag governance and validate conditions.

### 9. Cloud IAM vs app RBAC?

Expected answer points:

- Cloud controls infrastructure APIs/resources; app controls business objects/actions.
- Integrate identity, keep domain policy explicit.

### 10. How secure break-glass/root?

Expected answer points:

- Rare use, strong MFA/dual control, protected recovery, alerts/audit.
- Test procedure and rotate after use.
