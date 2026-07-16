# Authorization

## 1. Definition

Authorization decides whether a principal may perform an action on a specific resource under current context.

```text
decision = allow?(principal, action, resource, context)
```

Authentication identifies the caller; authorization constrains its power.

## 2. The Problem Before Authorization

An authenticated user is not entitled to every record or administrative operation. Without per-action checks, changing `/orders/100` to `/orders/101` may reveal another user's order.

Authorization protects confidentiality, integrity, and business processes from outsiders and authenticated insiders.

## 3. Core Elements

- **Subject/principal:** user, service, role
- **Action:** read, update, approve, delete
- **Resource:** document, order, field, endpoint
- **Context:** tenant, ownership, time, network, device, risk
- **Policy:** rules producing allow/deny
- **Enforcement point:** code/gateway/database that blocks the action

## 4. Reference Flow

```mermaid
sequenceDiagram
    participant C as Caller
    participant E as Enforcement point
    participant P as Policy decision
    participant D as Resource store
    C->>E: Action + resource + credential
    E->>E: Authenticate and validate input
    E->>P: Principal, action, resource, context
    P-->>E: Allow or deny + obligations
    E->>D: Perform only if allowed
    E-->>C: Result or safe denial
```

## 5. Deny by Default

Every protected operation should require an explicit grant. Missing rules, exceptions, unknown roles, and policy-service errors should not produce permission accidentally.

Public resources should be explicitly marked public rather than relying on absence of checks.

## 6. Least Privilege

Grant only permissions necessary for current responsibility, scope, and duration.

Apply to:

- End users
- Administrators/support staff
- Services/workloads
- Database accounts
- Deployment automation
- Break-glass roles

Privileges accumulate over time unless reviewed and removed.

## 7. Object-Level Authorization

Check access to the exact record, not only endpoint access.

Unsafe:

```js
const order = await db.order.findById(req.params.id);
return res.json(order);
```

Safer ownership/tenant-scoped query:

```js
const order = await db.order.findOne({
  id: req.params.id,
  tenantId: req.user.tenantId,
  customerId: req.user.id
});
```

Still apply role/business policy where ownership alone is insufficient.

## 8. Function-Level Authorization

Checking that a user can view orders does not permit refunding or using an admin endpoint. Enforce permission per business operation, including internal/admin APIs.

Do not rely on hidden buttons, routes, or frontend role checks; attackers call APIs directly.

## 9. Property-Level Authorization

Different users may read/update different fields.

Example:

- Customer can update shipping address before fulfillment.
- Support can view address but not payment token.
- Finance can update refund status through a specific workflow.

Use explicit input schemas/allowlists and output projection. Avoid mass assignment of request bodies.

## 10. Horizontal and Vertical Escalation

- **Horizontal:** user accesses another peer's resource.
- **Vertical:** user gains administrator/more privileged function.

Tests must cover both, across tenants, fields, workflow states, and indirect identifiers.

## 11. Common Models

- **ACL:** resource lists allowed subjects/actions
- **RBAC:** permissions grouped into roles
- **ABAC:** decisions from subject/resource/environment attributes
- **Relationship-based:** permissions from graph relationships
- **Policy-based:** centralized/declarative rules combining models

Choose based on policy complexity and explainability, not trend.

## 12. Multi-Tenant Isolation

Tenant scope should flow through authentication, request context, authorization, query, cache key, events, and logs.

Defenses include tenant-scoped repositories, database row policies where suitable, separate schemas/databases for stronger isolation, and tests that substitute every identifier.

## 13. Central Decision, Local Enforcement

Central policy definitions improve consistency. Enforcement must occur where the action happens.

Possible architecture:

- Policy decision point evaluates rule.
- Policy enforcement point blocks/allows operation.
- Policy information point supplies attributes.
- Policy administration point manages policy.

Do not let a gateway check be the only defense if internal paths can bypass it.

## 14. Authorization in Microservices

The edge authenticates and may apply broad scopes, but each service must authorize its own resources/actions.

Avoid trusting arbitrary identity headers from clients. The trusted gateway/service identity must cryptographically authenticate the forwarded context, and services should minimize propagated claims.

## 15. Stale Authorization Data

Roles, memberships, ownership, and account state change. Long-lived tokens/caches may preserve old permission.

Options:

- Short token/cache lifetime
- Policy version/security stamp
- Event-driven invalidation
- Online lookup for sensitive action
- Immediate session revocation

Choose freshness by risk; not every read needs a database lookup.

## 16. Time-of-Check to Time-of-Use

Resource state can change after permission check. For sensitive mutations, authorize and update atomically or revalidate inside the transaction.

Example: user is removed from organization between initial API check and database write.

## 17. Workflow Authorization

Permission can depend on state and separation of duties:

```text
creator cannot approve own payment
only pending order can be canceled
two distinct approvers required above threshold
```

Endpoint-level role checks alone cannot represent these invariants.

## 18. Service-to-Service Authorization

Authenticate workload identity and grant narrow service permissions. Do not assume all internal network traffic is trusted.

Distinguish:

- Service acting as itself
- Service acting on behalf of a user

Delegated context must retain audience, scope, user, and service identity without enabling confused-deputy abuse.

## 19. Failure and Availability

If policy data/service is unavailable:

- Fail closed for privileged mutations.
- Use bounded last-known-good policy only when risk permits.
- Preserve explicitly public operations.
- Avoid emergency bypasses hidden in application code.

Break-glass access should be time-limited, strongly authenticated, approved, and audited.

## 20. Performance

Reduce authorization overhead with local policy evaluation, batched decisions, scoped queries, and bounded cache.

Never cache only by resource ID if result also depends on user, tenant, action, role, state, or policy version.

## 21. AWS-Oriented Example

AWS IAM evaluates identity/resource policies and conditions for AWS resources. Application authorization can use Cognito claims plus application policy, but each API/service still validates resource ownership and business action.

IAM is an example of policy evaluation, not a replacement for application-domain authorization.

## 22. Observability and Audit

Log high-value allow/deny decisions with principal, action, resource identifier/type, tenant, policy/rule version, reason category, request ID, and outcome.

Avoid logging sensitive resource content or token credentials. Monitor unusual denial spikes and privileged grants.

## 23. Testing

Build a subject-action-resource matrix. Test unauthenticated, wrong role, wrong owner, wrong tenant, forbidden field, invalid state, stale role, service bypass, direct object IDs, policy outage, and administrator paths.

Property-based tests can generate principals/resources to find missing combinations.

## 24. Advantages

- Restricts authenticated and unauthenticated actors
- Enforces tenant/data isolation and business rules
- Supports least privilege and separation of duties
- Provides accountable policy decisions

## 25. Limitations and New Problems

- Policy complexity and privilege creep
- Stale attributes/caches
- Performance and availability dependency
- Inconsistent enforcement across services
- Difficult migration/testing for many combinations

## 26. Common Mistakes

- Frontend-only authorization
- Endpoint role check without object ownership
- Trusting client-supplied tenant/user/role
- Default allow or ignored policy errors
- Mass assignment/excessive data exposure
- Long-lived stale permission claims
- Gateway-only checks
- Cache keys missing authorization context

## 27. Design Checklist

- Who can perform which action on which resource?
- Are object, function, and property checks covered?
- Is tenant/ownership scope enforced in data access?
- Is default deny used?
- Where are policy decisions and enforcement performed?
- How fresh must role/resource attributes be?
- Are service and delegated-user identities distinguished?
- Are state transitions and separation of duties enforced atomically?
- How do policy outages and break-glass work?
- Is the authorization matrix tested and audited?

## 28. Interview Summary

Authorization evaluates principal, action, resource, and context after authentication. Enforce deny-by-default and least privilege at every protected business operation, including object and property scope. In microservices, each service enforces its resource policy; gateways are defense in depth. Handle stale roles, TOCTOU, workflow state, tenant isolation, delegated service identity, policy availability, and audit. RBAC and ABAC are models, not substitutes for complete enforcement.

## 29. Popular Interview Questions

### 1. Authentication vs authorization?

Expected answer points:

- Identity proof versus allowed action/resource/context.
- Authorization is required after authentication on each protected operation.

### 2. What is broken object-level authorization?

Expected answer points:

- Caller changes object ID and accesses another user's/tenant's record.
- Enforce ownership/tenant scope server-side, preferably in query/repository.

### 3. Horizontal vs vertical privilege escalation?

Expected answer points:

- Peer resource access versus higher-role/function access.
- Test both plus field/workflow authorization.

### 4. Why deny by default?

Expected answer points:

- Missing/unknown/error policy cannot accidentally grant access.
- Public behavior is explicit.

### 5. Gateway authorization enough for microservices?

Expected answer points:

- No; internal/bypass paths and resource context exist in service.
- Gateway provides broad defense, service enforces domain permission.

### 6. How do you handle role changes with JWTs?

Expected answer points:

- Short expiry, version/security stamp, invalidation/online check for sensitive action.
- Trade latency against revocation freshness.

### 7. What is TOCTOU in authorization?

Expected answer points:

- Resource/permission changes between check and mutation.
- Revalidate/authorize atomically in transaction or conditional update.

### 8. RBAC vs ABAC?

Expected answer points:

- Roles group permissions; ABAC evaluates subject/resource/context attributes.
- RBAC simpler; ABAC expressive but harder to reason/test.

### 9. What if the policy service fails?

Expected answer points:

- Fail closed for privileged actions; bounded last-known-good only by risk.
- Explicit public paths and audited break-glass.

### 10. How do you test authorization?

Expected answer points:

- Subject-action-resource matrix across owner/tenant/role/field/state.
- Negative/direct-ID/stale-policy/service-bypass tests and audit verification.
