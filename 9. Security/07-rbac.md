# Role-Based Access Control (RBAC)

## 1. Definition

RBAC assigns permissions to roles and roles to users/workloads.

```text
user -> role -> permission(action, resource type)
```

Example: `support-agent` has `ticket:read` and `ticket:comment`, while `support-admin` also has `ticket:assign`.

## 2. Problem It Solves

Directly assigning every permission to every user becomes unmanageable. RBAC groups permissions around job functions so onboarding, review, and revocation are consistent.

## 3. Core Model

- Users/principals
- Roles
- Permissions
- User-role assignments
- Role-permission assignments
- Optional hierarchy/constraints/scope

```mermaid
flowchart LR
    U["User"] --> R["Role"]
    R --> P1["Permission: orders.read"]
    R --> P2["Permission: orders.refund"]
```

## 4. Role vs Permission

A permission describes a narrow capability. A role groups permissions for responsibility.

Code should usually check `can("orders.refund")`, not hard-code `role === "admin"`, because role names and composition change.

## 5. Role Scope

Roles may be scoped:

```text
Nisarg is editor in Project A
Nisarg is viewer in Project B
```

Store assignment with organization/project/resource scope. A global `editor` boolean can cause cross-tenant access.

## 6. Role Hierarchy

Senior roles may inherit junior permissions, but deep inheritance becomes hard to reason about and can grant accidental privilege.

Prefer explicit effective-permission views and automated tests. Avoid cyclic hierarchy.

## 7. Static vs Dynamic Roles

- **Static/system roles:** defined by product/security team
- **Custom roles:** customers compose allowed permissions

Custom roles improve flexibility but require permission dependencies, forbidden combinations, migration/versioning, and clear display.

## 8. Separation of Duties

Constraints can prevent one actor from completing a sensitive workflow alone:

- Requester cannot approve own payment.
- Production deployer cannot alter audit policy.
- Two approvers required above threshold.

This often needs workflow/context checks beyond basic RBAC.

## 9. Role Explosion

Combining department, geography, tenant, resource, time, and sensitivity into role names produces thousands of roles.

Mitigate with scoped roles plus ABAC/context rules. Example: role=`manager`, attribute=`region=west` rather than `west-sales-manager-level-2`.

## 10. Least Privilege and Lifecycle

- Default no role/minimal role
- Approval for privileged assignment
- Time-limited elevation
- Regular access review/certification
- Remove role on transfer/offboarding
- Detect unused permissions
- Audit role/policy changes

Privilege creep is a lifecycle problem, not only initial configuration.

## 11. Authorization Flow

```text
authenticate principal
load scoped role assignments
derive effective permissions
check action and resource scope
check business state/ownership constraints
allow or deny
```

RBAC supplies coarse permission; object-level checks still apply.

## 12. Data Model Example

```text
users(id)
roles(id, tenant_id, name)
permissions(id, action, resource_type)
user_roles(user_id, role_id, scope_type, scope_id, expires_at)
role_permissions(role_id, permission_id)
```

Use constraints and tenant-scoped queries. Compute/cache effective permissions carefully.

## 13. Caching and Revocation

Role lookups can be cached or placed in short-lived tokens, but changes become stale.

Use policy/role version, event invalidation, short TTL, or online recheck for high-risk actions. Cache key includes user, tenant, scope, and policy version.

## 14. Microservices

Centralize role/permission definitions where possible, but services enforce domain permissions locally. Avoid each service interpreting `admin` differently.

Propagate stable permission/scopes or principal context; do not trust unsigned client role headers.

## 15. Deny Rules

RBAC is easiest with explicit grants and default deny. Mixing broad allow roles with many deny exceptions becomes difficult because precedence is unclear.

Use explicit conflict-resolution semantics and expose effective access to administrators.

## 16. AWS-Oriented Example

AWS IAM roles group policies for temporary assumption by trusted principals/workloads. Application roles such as `tenant-admin` remain separate from AWS infrastructure roles.

Do not use one broad cloud role for every service.

## 17. Observability and Testing

Audit role creation/change/deletion, assignment/removal, elevation, denied privileged actions, and effective-policy version.

Test permission matrix, tenant/scope boundaries, hierarchy, conflicts, role removal/cache invalidation, custom-role migrations, separation of duties, and default deny.

## 18. Advantages

- Understandable job-function grouping
- Easier onboarding/offboarding and review
- Reusable permission sets
- Good audit/compliance mapping

## 19. Limitations and New Problems

- Role explosion
- Coarse rules cannot capture dynamic context alone
- Hierarchy/conflict complexity
- Privilege creep/stale cache
- Role name checks can hide object authorization gaps

## 20. Common Mistakes

- One universal `admin` role
- Role boolean without tenant/resource scope
- UI-only checks
- Hard-coded role names everywhere
- No access review/expiry
- Deep inheritance without effective-access visibility
- JWT role trusted forever
- Role check instead of object ownership/state check

## 21. Design Checklist

- What narrow permissions exist?
- Which job responsibilities form roles?
- What tenant/project/resource scope applies?
- Are hierarchies/custom roles truly required?
- What separation-of-duty constraints exist?
- How are roles approved, time-limited, reviewed, and removed?
- How are caches/tokens invalidated?
- Are effective permissions explainable/tested?
- Where are object/workflow checks added?

## 22. Interview Summary

RBAC assigns permissions to roles and scoped roles to principals. Check permissions rather than scattered role-name conditionals, use default deny and least privilege, scope assignments by tenant/resource, and manage the full lifecycle. RBAC simplifies job-function access but does not replace object ownership or workflow checks. Role explosion indicates dynamic attributes may belong in ABAC.

## 23. Popular Interview Questions

### 1. What is RBAC?

Expected answer points:

- Permissions grouped into roles assigned to principals.
- Reduces direct per-user permission management.

### 2. Role vs permission?

Expected answer points:

- Permission is narrow action/resource capability; role is responsibility bundle.
- Code preferably checks capability.

### 3. What is scoped RBAC?

Expected answer points:

- Same role assignment limited to tenant/project/resource.
- Prevents global privilege from local membership.

### 4. What is role explosion?

Expected answer points:

- Too many roles encoding every attribute/context combination.
- Use scopes and ABAC/context where appropriate.

### 5. Does RBAC solve object authorization?

Expected answer points:

- No; permission may allow order read but ownership/tenant must be checked.
- Add domain/state checks.

### 6. How do role changes take effect quickly?

Expected answer points:

- Version/invalidation/short TTL/online check for sensitive actions.
- Revoke sessions/tokens when necessary.

### 7. What is separation of duties?

Expected answer points:

- Distinct actors required for sensitive steps; prevent self-approval.
- Needs workflow/context constraints beyond basic role membership.

### 8. How do custom roles change design?

Expected answer points:

- Customer flexibility plus permission dependencies/conflicts/version migration.
- Effective-access display and testing needed.

### 9. RBAC vs ABAC?

Expected answer points:

- Roles simpler/explainable; attributes handle dynamic context and reduce explosion.
- Hybrid often best.

### 10. How do you test RBAC?

Expected answer points:

- Role-permission-scope matrix, default deny, tenant boundaries, hierarchy/conflicts.
- Assignment removal, stale cache, custom roles, separation of duties.
