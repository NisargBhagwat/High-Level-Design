# Attribute-Based Access Control (ABAC)

## 1. Definition

ABAC makes authorization decisions from attributes of the subject, resource, action, and environment.

```text
allow if subject.department == resource.department
     and action == "read"
     and resource.classification <= subject.clearance
     and request.network == "corporate"
```

## 2. Problem It Solves

RBAC becomes unwieldy when access depends on tenant, ownership, geography, classification, device, time, and resource state. ABAC expresses these dynamic rules without creating a role for every combination.

## 3. Attribute Categories

- **Subject:** user ID, department, clearance, employment status
- **Resource:** owner, tenant, classification, project, state
- **Action:** read, export, approve, delete
- **Environment:** time, network, device assurance, Region, risk

Attributes must come from trusted authoritative sources.

## 4. Reference Architecture

```mermaid
flowchart LR
    E["Policy enforcement point"] --> D["Policy decision point"]
    D --> P["Policies"]
    D --> A["Trusted attribute sources"]
    D -->|"allow/deny + obligations"| E
    E --> R["Protected resource"]
```

## 5. Policy Example

```text
permit document.read when:
  subject.tenant_id == resource.tenant_id
  AND subject.clearance >= resource.classification
  AND subject.status == "active"
```

Default deny handles missing/unknown attributes safely.

## 6. Benefits Over Pure RBAC

- Dynamic context and resource state
- Fewer combinational roles
- Fine-grained tenant/classification policy
- Reusable organization-wide rules
- Conditional, time/network/device access

## 7. New Problems

- Policy and attribute complexity
- Missing/stale/conflicting attributes
- Harder explanation and debugging
- Decision latency/availability
- Testing combinatorial rules
- Privacy from collecting context

## 8. Attribute Trust

Never trust client-supplied claims such as `department`, `tenantId`, or `isTrustedDevice` unless cryptographically bound and validated from an authority.

Define owner, update process, freshness, type, allowed values, and revocation for every security attribute.

## 9. Missing Attributes

Missing data should normally deny. Three-valued outcomes (`permit`, `deny`, `indeterminate`) require explicit combining/error semantics.

Do not convert policy evaluation exception into allow.

## 10. Policy Combining

When multiple policies match, define precedence:

- Deny-overrides
- Permit-overrides
- First applicable
- Only-one-applicable

Deny-overrides is conservative but broad deny rules can unexpectedly block access. Keep policies modular and test conflicts.

## 11. Obligations

A decision may require conditions beyond allow:

- Mask sensitive fields
- Require MFA/step-up
- Add watermark
- Audit at higher detail
- Limit export rows

The enforcement point must honor every obligation or deny.

## 12. RBAC and ABAC Hybrid

Common design:

```text
role grants permission "document.read"
ABAC limits it to same tenant, adequate clearance, active account
```

RBAC gives understandable responsibility; ABAC supplies scope and context.

## 13. Relationship-Based Access

Some policy is naturally relational: document shared with user, manager of employee, member of project. Relationship-based authorization can complement ABAC, with relationship graph treated as authoritative resource attributes.

## 14. Policy Enforcement Points

Enforce at API/business operation and, where valuable, data/query layer. Frontend visibility is user experience only.

Gateways lack full object state, so services must evaluate fine-grained policy.

## 15. Performance and Caching

Cache only with all decision inputs:

```text
subject + action + resource + relevant attributes + policy version
```

Use short TTL/event invalidation for mutable attributes. Batch checks for lists; avoid one remote authorization call per row.

## 16. List Filtering

Checking after retrieving thousands of resources leaks counts/metadata and performs poorly. Translate policy into safe query filters where possible, or use authorized indexes/materialized access relationships.

Ensure the filter semantics exactly match individual checks.

## 17. Multi-Region and Availability

Replicated attributes/policies can lag. Decide which changes require immediate global effect, such as account disable or clearance removal.

Use versioned policy bundles, signed distribution, last-known-good rules for low-risk reads, and fail closed for high-risk unknown state.

## 18. Policy Change Lifecycle

- Version policies as code/data
- Peer review and automated analysis
- Test against recorded/synthetic decisions
- Shadow evaluate before enforcement
- Stage rollout and support rollback
- Audit who changed what and why

A policy deployment can have a global security blast radius.

## 19. AWS-Oriented Example

AWS IAM condition keys and resource/principal tags can implement ABAC for supported AWS resources. Example: allow actions when principal project tag equals resource project tag.

Application ABAC still needs trusted domain attributes and service enforcement.

## 20. Observability and Explainability

Record principal/resource references, action, policy version, decision, reason/rule IDs, missing attributes, obligations, latency, and request ID without dumping sensitive attribute values unnecessarily.

Administrators need "why allowed/denied" tooling.

## 21. Testing

Test boundaries and combinations: equal/different tenant, clearance just below/equal/above, missing/invalid/stale attribute, policy conflicts, time zones, device/risk changes, list filtering vs individual check, cache invalidation, and policy outage.

## 22. Advantages

- Fine-grained dynamic authorization
- Reduces role explosion
- Expresses resource/classification/context policy
- Supports centralized reusable rules

## 23. Limitations and New Problems

- Complex policy and attribute governance
- Higher decision/testing burden
- Staleness and distributed consistency
- Explainability/performance concerns
- Privacy and broad policy blast radius

## 24. Common Mistakes

- Trusting client attributes
- Default allow on missing/error
- Unclear policy precedence
- Cache missing context/version
- Remote check for every list item
- Policies too complex for humans to review
- No shadow rollout/explanation/audit
- Treating IP/location as strong identity alone

## 25. Design Checklist

- Which dynamic rules cannot be expressed cleanly with scoped RBAC?
- What are subject/resource/action/environment attributes?
- What authoritative source and freshness applies to each?
- What happens when attribute/policy is missing or stale?
- What policy-combining and obligation semantics apply?
- Where is decision made and enforced?
- How are list filtering, caching, and invalidation safe?
- How are policy changes reviewed, staged, rolled back, and audited?
- Can an administrator explain each decision?

## 26. Interview Summary

ABAC evaluates trusted subject, resource, action, and environment attributes for fine-grained dynamic access. It reduces role explosion but increases policy, attribute, testing, freshness, and explainability complexity. Use default deny, explicit combining semantics, versioned policy, trusted attribute sources, safe list filtering/cache keys, and local enforcement. A hybrid commonly uses RBAC for job permissions and ABAC for tenant, ownership, classification, and context.

## 27. Popular Interview Questions

### 1. What is ABAC?

Expected answer points:

- Policy based on subject/resource/action/environment attributes.
- Fine-grained and dynamic compared with role membership alone.

### 2. Give an ABAC example.

Expected answer points:

- Same tenant plus clearance >= classification plus active user.
- Attributes come from trusted authorities.

### 3. RBAC vs ABAC?

Expected answer points:

- Roles are simpler responsibility bundles; attributes add contextual precision.
- Hybrid often balances explainability and expressiveness.

### 4. What is attribute trust?

Expected answer points:

- Security attributes have authoritative sources, type, owner, freshness.
- Never trust arbitrary request fields.

### 5. What happens when an attribute is missing?

Expected answer points:

- Normally deny/indeterminate handled as deny.
- Explicit error/combining semantics, never accidental allow.

### 6. What are policy obligations?

Expected answer points:

- Required actions such as masking, MFA, audit, row limit.
- Enforcement must honor all or deny.

### 7. How do you cache ABAC decisions?

Expected answer points:

- Include all principal/action/resource/context and policy/attribute versions.
- Short TTL/event invalidation according to risk.

### 8. How do you authorize list queries?

Expected answer points:

- Translate policy into safe filtering/authorized index rather than post-filter N checks.
- Prove equivalence with individual decision.

### 9. How do policy changes deploy safely?

Expected answer points:

- Version/review/test, shadow evaluation, staged rollout, rollback, audit.
- Monitor changed allow/deny outcomes.

### 10. What are ABAC trade-offs?

Expected answer points:

- Expressive fine-grained rules vs complexity, stale attributes, performance, testing, explanation.
- Use only where dynamic requirements justify it.
