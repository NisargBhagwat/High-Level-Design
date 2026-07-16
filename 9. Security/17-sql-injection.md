# SQL Injection

## 1. Definition

SQL injection occurs when untrusted data changes the structure of a SQL command rather than remaining data. Attackers may read, modify, delete data, bypass authentication, or invoke dangerous database behavior.

## 2. Vulnerable Example

```js
const sql = `SELECT * FROM users WHERE email = '${req.body.email}'`;
```

Input is concatenated into SQL grammar, allowing quotes/operators/comments to alter the query.

## 3. Primary Defense: Parameterization

```js
const result = await db.query(
  "SELECT id, email FROM users WHERE email = $1",
  [req.body.email]
);
```

Prepared/parameterized queries keep SQL code separate from values. Use ORM/query-builder APIs that truly bind parameters.

## 4. Parameterization Limits

Parameters generally represent values, not identifiers/keywords such as table, column, sort direction, or operator.

For dynamic identifiers, map user choice through an allowlist:

```js
const columns = { newest: "created_at", price: "price" };
const column = columns[req.query.sort] ?? "created_at";
const sql = `SELECT id, name FROM products ORDER BY ${column} DESC`;
```

Never insert arbitrary identifier text.

## 5. Stored Procedures

Stored procedures can be safe when they use parameters and avoid dynamic string SQL. A procedure that concatenates input remains injectable.

Procedure execution accounts should have narrow permissions.

## 6. Input Validation

Validate type, length, range, format, enum, and business constraints. This reduces malformed inputs and attack surface but is not the primary SQL injection defense.

Names legitimately contain apostrophes; trying to blacklist characters is fragile.

## 7. Escaping

Manual escaping is database/encoding/context-specific and error-prone. Prefer parameter binding. Escaping may be an unavoidable legacy fallback only with database-vendor APIs and expert review.

## 8. Least-Privilege Database Account

Application account should access only required schemas/tables/actions. Separate read, write, migration, reporting, and admin roles.

Least privilege limits impact but does not make injection acceptable.

## 9. Multi-Tenant and Authorization

Parameterized query can still be unauthorized:

```sql
SELECT * FROM orders WHERE id = $1
```

Include tenant/ownership policy:

```sql
SELECT * FROM orders WHERE id = $1 AND tenant_id = $2
```

Injection and broken object authorization are separate problems.

## 10. Second-Order Injection

Malicious data may be safely stored first, then concatenated into a later admin/report query. Treat database data as untrusted at every SQL construction point.

## 11. Non-SQL Injection

Similar structural injection affects NoSQL query objects, shell commands, LDAP, templates, and search DSLs. Use structured APIs, schema validation, operator allowlists, and least privilege.

Reject client-controlled query operators unless explicitly supported.

## 12. Error Handling

Return generic errors, not SQL text, schema, stack, or driver detail. Log controlled diagnostic category/request ID with restricted access and input redaction.

Generic errors do not fix injection.

## 13. WAF

A WAF can block known payloads and provide telemetry/temporary mitigation, but encodings and valid complex inputs make signatures bypassable.

Parameterization in application remains required.

## 14. Performance and Query Safety

Parameterized queries can improve plan reuse, but also enforce statement timeout, row/result limits, pagination, bounded regex/search, and connection pools to prevent expensive-query abuse.

## 15. Data Access Architecture

Central repositories/query builders can make safe parameterization and tenant scoping the default. Raw SQL escape hatches require review and tests.

Migrations/admin tools need the same protections and stronger credentials isolation.

## 16. Observability and Testing

Use SAST/DAST, dependency/ORM review, code search for concatenated SQL/raw APIs, and database audit. Monitor syntax errors, unusual query shape/volume, denied access, and large exports without logging sensitive values.

Test every input including headers/jobs/events/stored values, dynamic sort/filter, list/array binding, Unicode/encoding, bulk endpoints, and least-privilege impact.

## 17. Advantages of Defenses

- Parameter binding removes value/code ambiguity
- Allowlists safely support bounded query structure
- Least privilege limits blast radius
- Central data layer improves consistent tenant policy

## 18. Limitations and New Problems

- Dynamic identifiers require careful mapping
- ORM raw-query/unsafe APIs remain
- Authorization and resource exhaustion are separate
- Legacy queries/procedures/migrations need inventory

## 19. Common Mistakes

- String concatenation/template SQL
- Input validation/escaping/WAF as primary defense
- Assuming ORM always parameterizes raw fragments
- Dynamic sort/table from user
- Broad DB admin credential
- Detailed DB errors to client
- Forgetting second-order/NoSQL injection
- Parameterized query without tenant authorization

## 20. Design Checklist

- Are all values bound as parameters?
- Are dynamic identifiers/operators mapped from allowlist?
- Do procedures/ORM raw APIs avoid concatenation?
- Are every input source and second-order path covered?
- Is DB account least privileged and separated by workload?
- Is tenant/object authorization embedded in data access?
- Are errors/logs safe?
- Are query time/result/resource limits defined?
- Do automated tests/scans review unsafe query construction?

## 21. Interview Summary

SQL injection is data changing SQL structure. Prevent it by parameterized/prepared queries for every value and strict allowlist mapping for dynamic identifiers/operators. Input validation, WAF, and least privilege are defense in depth, not substitutes. Treat stored and third-party data as untrusted, review raw ORM/procedure paths, scope queries by tenant/owner, hide database errors, and bound expensive queries. Similar principles apply to NoSQL and other interpreters.

## 22. Popular Interview Questions

### 1. What causes SQL injection?

Expected answer points:

- Untrusted data concatenated into SQL grammar.
- Attacker changes query structure.

### 2. Best prevention?

Expected answer points:

- Prepared/parameterized statements separating code and values.
- Use safe driver/ORM APIs consistently.

### 3. Can parameters bind column names?

Expected answer points:

- Usually no; parameters bind values.
- Map identifiers/sort/operators through fixed allowlist.

### 4. Are stored procedures safe?

Expected answer points:

- Only if parameterized and no dynamic concatenated SQL.
- Narrow execution permissions.

### 5. Is input validation enough?

Expected answer points:

- No; valid data can contain special characters and bypass blacklist.
- Useful defense in depth with parameterization.

### 6. Why least-privilege DB user?

Expected answer points:

- Limits tables/actions/administrative impact after injection.
- Does not prevent vulnerability.

### 7. What is second-order injection?

Expected answer points:

- Malicious value stored safely then later concatenated as SQL.
- Treat database data as untrusted at query construction.

### 8. Does ORM prevent injection?

Expected answer points:

- Safe binding APIs usually help; raw fragments/dynamic identifiers can remain unsafe.
- Review generated queries/escape hatches.

### 9. Parameterization vs authorization?

Expected answer points:

- Parameterization prevents grammar injection.
- Tenant/owner/action checks still required.

### 10. Does WAF solve SQL injection?

Expected answer points:

- No; signatures bypassable and business context absent.
- Telemetry/temporary defense while code uses parameterization.
