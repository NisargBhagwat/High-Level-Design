# Request Validation

## 1. What Request Validation Is

Request validation checks whether incoming data is safe, structurally valid, semantically meaningful, authorized, and compatible with the operation before business effects occur.

Validation is layered:

~~~text
transport -> syntax -> schema -> semantic rules
-> authorization -> current-state invariant -> persistence constraint
~~~

No single JSON-schema check can replace all layers.

## 2. The Problem Before Validation

Without disciplined validation:

- Malformed data reaches deep code paths.
- Database errors become public behavior.
- Unexpected fields overwrite protected state.
- Expensive requests consume resources before rejection.
- Different services reject the same input differently.
- Error responses leak internals.
- Invalid side effects partially commit.

Validation creates an explicit trust boundary and predictable contract.

## 3. Transport-Level Validation

Before parsing business fields, validate:

- HTTP method and route
- TLS/authentication boundary
- Content-Type and supported charset
- Content-Length and maximum body size
- Header count and size
- Query-string and URL length
- Compression/content encoding
- Multipart file count and size
- Request timeout/deadline

Reject unsupported media:

~~~http
415 Unsupported Media Type
~~~

Apply limits while streaming. Reading an unlimited body and validating size afterward is too late.

## 4. Syntax Validation

Syntax asks whether the representation can be parsed:

- Well-formed JSON
- Valid UTF-8
- Valid multipart boundaries
- Correct date/number lexical form
- No duplicate keys if the parser/contract forbids them

Malformed JSON normally produces a 400-level error. Do not expose parser stack traces.

Parsing behavior should be consistent across gateway, framework, and service.

## 5. Schema Validation

Schema checks shape and primitive constraints:

~~~json
{
  "type": "object",
  "required": ["orderId", "amount", "currency"],
  "additionalProperties": false,
  "properties": {
    "orderId": {
      "type": "string",
      "minLength": 1,
      "maxLength": 64
    },
    "amount": {
      "type": "integer",
      "minimum": 1,
      "maximum": 100000000
    },
    "currency": {
      "type": "string",
      "enum": ["INR", "USD", "EUR"]
    }
  }
}
~~~

Typical checks:

- Required/optional fields
- Type and nullability
- Length/range
- Format
- Enum
- Array item and maximum count
- Object nesting depth
- Unknown fields

OpenAPI can describe request schemas; runtime validation must still be configured and tested.

## 6. Unknown Fields

Request:

~~~json
{
  "email": "user@example.com",
  "isAdmin": true
}
~~~

Silently mapping every field to a user model creates a mass-assignment vulnerability.

Options:

- Reject unknown fields for strict mutation APIs.
- Ignore unknown fields for forward-compatible clients.
- Store extension fields in a controlled namespace.

Regardless of policy, map allowed fields explicitly:

~~~text
input email -> command email
input displayName -> command displayName
never map role/isAdmin/tenantId from untrusted body
~~~

## 7. Semantic Validation

Schema can say amount is a positive integer. Semantic validation asks:

- Currency supports that amount/precision.
- Start time is before end time.
- Coupon applies to the selected product.
- Country and postal code combination is valid enough for the workflow.
- Exactly one of bank account or card is supplied.
- Date is within the product's permitted range.

Semantic rules belong near the domain because they evolve with business meaning.

## 8. Authorization Is Not Validation

Both may return 4xx responses, but they answer different questions:

- **Validation:** Is this request well-formed and meaningful?
- **Authorization:** May this caller perform this action on this resource?

Never trust body fields such as:

~~~json
{"tenantId": "another-tenant", "role": "ADMIN"}
~~~

Derive security context from authenticated credentials and server-side ownership data.

Be careful with validation ordering: revealing that a resource exists before authorization can leak information.

## 9. State and Concurrency Validation

Some rules depend on current state:

- Order can be canceled only before shipment.
- Inventory must remain nonnegative.
- Version must match for optimistic concurrency.
- Username must be unique.

An application pre-check is not enough:

~~~text
request A checks inventory = 1
request B checks inventory = 1
both subtract
~~~

Enforce critical invariants atomically with:

- Database constraint
- Conditional update
- Lock/transaction
- Compare-and-set/version
- Uniqueness constraint

Translate constraint failures into stable API errors.

## 10. Normalize Carefully

Useful normalization:

- Trim permitted surrounding whitespace.
- Normalize known case-insensitive identifiers.
- Parse a documented timestamp format.
- Convert Unicode only when the domain defines equivalence.

Risks:

- Lowercasing a case-sensitive password/token.
- Converting empty string to null unexpectedly.
- Rounding money.
- Time-zone assumptions.
- Unicode characters that look alike.
- Validation performed before normalization but storage after, or vice versa.

Define one order:

~~~text
parse -> bounded normalization -> validate canonical value -> authorize/use
~~~

## 11. Numbers, Money, and Time

### Money

Prefer integer minor units or decimal-safe representation:

~~~json
{"amount": 2500, "currency": "INR"}
~~~

Do not use binary floating point for exact financial values.

### Large integers

Some JSON clients cannot represent all 64-bit integers exactly. Consider strings for identifiers and very large integer values.

### Time

Use explicit formats and zones:

~~~text
2026-07-16T10:30:00Z
~~~

Validate range and business interpretation, not only regex shape.

## 12. Query Parameters

Validate:

- Page size and cursor/offset combination
- Allowlisted filters and sort
- Date/range width
- Repeated parameter behavior
- Boolean and enum syntax
- Search length/complexity

Never translate an arbitrary client field directly into SQL column/order syntax.

Use parameterized queries and a server-side map:

~~~text
"createdAt" -> orders.created_at
"total"     -> orders.total_minor
~~~

## 13. Files and Multipart Uploads

Check:

- Declared and actual size
- File count
- Allowed media/type based on content inspection where needed
- Filename handling
- Archive expansion ratio and nested depth
- Malware/content scanning according to risk
- Storage key generated by server

Do not trust extension or client Content-Type alone.

For large files, direct upload to object storage with constrained signed URLs may avoid proxying all bytes through application servers. Validate metadata and finalize only after verifying the uploaded object.

## 14. Regex and Parser Safety

Validation itself can be attacked:

- Catastrophic regex backtracking
- Deep JSON nesting
- Huge arrays/strings
- Zip/decompression bombs
- XML external entities in unsafe parsers
- Expensive email/URL/domain checks

Use:

- Linear-time/bounded regexes
- Parser depth and token limits
- Body/decompressed-size limits
- Timeouts and circuit breakers for external validators
- Asynchronous verification for expensive checks

## 15. Gateway vs Service Validation

### Gateway

Good for:

- Route, method, media type
- Body/header size
- Coarse schema
- Authentication/token shape
- Global policy

### Service

Required for:

- Domain semantics
- Resource authorization
- Current state and invariants
- Version-specific behavior

Defense in depth is reasonable, but duplicated schemas can drift. Generate/deploy gateway validation from the same governed contract where practical, and keep service validation authoritative.

## 16. Validation Error Design

Use stable machine-readable errors, for example RFC 9457-style problem details:

~~~http
422 Unprocessable Content
Content-Type: application/problem+json
~~~

~~~json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Request validation failed",
  "status": 422,
  "code": "VALIDATION_ERROR",
  "errors": [
    {
      "path": "/amount",
      "code": "OUT_OF_RANGE",
      "message": "Amount must be between 1 and 100000000"
    }
  ],
  "traceId": "trace-123"
}
~~~

Clients should branch on stable code/path, not parse human message text.

Do not expose:

- Stack traces
- SQL/schema internals
- Secret values
- Authorization-sensitive existence details

## 17. 400 vs 409 vs 422

One consistent policy:

- **400:** malformed syntax, invalid content type/encoding, invalid generic request.
- **422:** parsed representation violates field/domain validation.
- **409:** request is valid but conflicts with current resource state/version.

Standards and APIs vary. Document the policy and keep machine codes stable.

## 18. Batch Validation

For a batch:

### Atomic

Reject entire batch if any item is invalid.

**Use when:** all-or-nothing business transaction is required.

### Partial

Return per-item outcomes:

~~~json
{
  "results": [
    {"index": 0, "status": "ACCEPTED"},
    {"index": 1, "status": "REJECTED", "code": "INVALID_EMAIL"}
  ]
}
~~~

**Use when:** items are independent.

Define batch/item size, idempotency, ordering, and retry semantics. Do not return one vague 200 that hides partial failure.

## 19. Contract-First and Drift

OpenAPI/JSON Schema can support:

- Documentation
- Client/server generation
- Gateway validation
- Mocking
- Compatibility diff
- Test generation

Risks:

- Specification says one thing, implementation another.
- Generated validation handles schema but not domain rules.
- Format keywords may be annotation-only depending on tooling.

Run contract conformance tests in CI and production-safe probes.

## 20. Observability

Track:

- Validation failure rate by route and stable error code
- Body-too-large/media-type failures
- Unknown field frequency during migration
- Constraint/conflict rate
- Validation latency
- Rejected batch items
- Version/client cohort

Do not put raw values, user IDs, or full error messages into high-cardinality metric labels.

A sudden validation spike may indicate a broken client deployment or attack.

## 21. Real-World Example: Create Order

Request flow:

1. Gateway limits headers/body and verifies JSON media type.
2. Parser rejects malformed JSON and excessive depth.
3. Schema validates items, quantity, address shape, and unknown fields.
4. Service derives tenant/customer from token.
5. Domain validates sellable products and allowed address.
6. Transaction conditionally reserves inventory and creates order.
7. Unique idempotency key prevents retry duplication.
8. Constraint/conflict maps to stable problem response.

New problems:

- Gateway/service schema synchronization
- Expensive catalog checks
- Concurrent inventory changes
- Version-specific fields
- Privacy-safe validation logs

## 22. AWS Example

Amazon API Gateway can enforce request parameters, models, media types, and payload limits at the edge. Lambda/container/service code must still enforce domain validation and authorization. RDS constraints or DynamoDB condition expressions can protect concurrent invariants.

AWS services are examples; the layered trust-boundary model is general.

## 23. Request Validation Checklist

- Method, content type, encoding, and size are bounded before full parsing.
- Parser depth/complexity is limited.
- Request schema defines type, required, null, range, and arrays.
- Unknown-field policy is explicit.
- Allowed fields map into domain commands explicitly.
- Semantic rules are separate from schema.
- Authorization is never replaced by validation.
- Critical state invariants are atomic in storage.
- Normalization order is documented and tested.
- Query filters/sorts are allowlisted and parameterized.
- Error format has stable codes and no internals.
- Contract and runtime behavior are tested for drift.

## 24. Popular Interview Questions

1. **What layers of request validation exist?**  
   Expected answer points: transport, syntax, schema, semantics, authorization, state/invariants, persistence constraints.
2. **Why validate body size before parsing?**  
   Expected answer points: memory/CPU/DoS; streaming limit; post-read validation is too late.
3. **Schema validation versus business validation?**  
   Expected answer points: shape/types/ranges versus domain meaning/current rules; both needed.
4. **Why is authorization not validation?**  
   Expected answer points: valid request may be forbidden; identity/resource ownership; avoid information leak.
5. **What is mass assignment?**  
   Expected answer points: automatic mapping of untrusted fields to model; protected fields overwritten; explicit allowlist mapping.
6. **How do you enforce inventory cannot go negative?**  
   Expected answer points: conditional atomic update/transaction/constraint; pre-check alone races.
7. **400 versus 409 versus 422?**  
   Expected answer points: malformed/general invalid, current-state conflict, parsed semantic validation; consistency over dogma.
8. **Should unknown fields be rejected?**  
   Expected answer points: strict safety versus forward compatibility; choose policy; never mass-assign; version implications.
9. **What validation belongs at API Gateway?**  
   Expected answer points: method/media/size/coarse schema/auth; service remains authoritative for domain/state/resource auth.
10. **How do you validate file uploads safely?**  
    Expected answer points: streaming size/count, content inspection, filename/storage key, archive limits, scanning, object finalize.
11. **What makes validation itself a performance/security risk?**  
    Expected answer points: regex backtracking, deep parser, huge arrays, decompression bombs, expensive external checks.
12. **How should validation errors be designed?**  
    Expected answer points: correct 4xx, stable machine code/path, useful message, trace ID, no stack/SQL/secrets.

