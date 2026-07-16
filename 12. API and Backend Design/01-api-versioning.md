# API Versioning

## 1. What API Versioning Is

API versioning is the controlled evolution of a client-server contract when a change cannot remain compatible with existing consumers.

An API contract includes more than field names:

- Routes, methods, parameters, headers, and status codes
- Request and response schemas
- Field meaning, units, nullability, defaults, and validation
- Authentication and authorization expectations
- Ordering, pagination, retry, and idempotency behavior
- Error codes and rate-limit behavior
- Side effects and consistency guarantees

Versioning gives old and new consumers a defined way to coexist while they migrate.

## 2. The Problem Before Versioning

Suppose an API changes:

~~~json
{
  "price": 2500
}
~~~

to:

~~~json
{
  "price": {
    "amount": 2500,
    "currency": "INR"
  }
}
~~~

Clients compiled against a numeric price may fail immediately. Mobile applications are especially difficult because the provider cannot force every installed client to update at once.

Without an evolution policy:

- A provider fears improving the API.
- Consumers break unexpectedly.
- Hidden clients block deployments.
- Old behavior remains forever without ownership.
- Multiple undocumented shapes appear.

Versioning makes incompatible change intentional, discoverable, testable, and temporary.

## 3. Compatible vs Breaking Changes

### Usually compatible

- Adding an optional response field
- Adding a new endpoint
- Adding an optional request field with a safe default
- Adding a new enum value only when clients are designed for unknown values
- Relaxing a validation constraint
- Adding a new optional capability

### Usually breaking

- Removing or renaming a field
- Changing a field type, unit, format, or meaning
- Making an optional request field required
- Changing nullability or default behavior
- Changing status/error semantics
- Changing ordering or pagination guarantees
- Tightening validation
- Reusing an enum value with different meaning
- Changing authentication or permission requirements
- Turning a synchronous operation into asynchronous without a compatible contract

"JSON can contain extra fields" does not guarantee compatibility. Generated clients, strict deserializers, exhaustive enum switches, or signatures over canonical payloads may reject additions.

## 4. Semantic Compatibility

The most dangerous breaking changes can keep the same schema.

Examples:

- `amount` changes from rupees to paise.
- Results change from newest-first to relevance order.
- `DELETE` changes from reversible soft delete to permanent deletion.
- A successful payment response is returned before durable commit.
- A timestamp changes from local time to UTC without changing type.

Schema diffing cannot detect these. Document semantics, invariants, examples, and consumer expectations.

## 5. Prefer Evolution Before a New Version

Before creating v2, ask whether the change can be additive:

1. Add the new field or endpoint.
2. Keep the old field during migration.
3. Populate both from one internal source.
4. Measure old-field usage.
5. Migrate clients.
6. Deprecate and later remove old behavior under a planned major version.

Example:

~~~json
{
  "price": 2500,
  "money": {
    "amount": 2500,
    "currency": "INR"
  }
}
~~~

This adds temporary duplication but avoids an immediate ecosystem split.

Do not accumulate compatibility fields indefinitely. Give them owners, telemetry, and removal criteria.

## 6. Major, Minor, and Patch Thinking

Public HTTP APIs do not need semantic-version strings, but the mental model is useful:

- **Major:** incompatible contract change; consumers choose/migrate.
- **Minor:** backward-compatible capability addition.
- **Patch:** compatible correction that preserves documented behavior.

Most version identifiers expose only the major version:

~~~text
/v1/orders
/v2/orders
~~~

Publishing every minor implementation revision as a client-visible API version creates unnecessary fragmentation.

## 7. URI Path Versioning

~~~http
GET /v1/orders/847
GET /v2/orders/847
~~~

### Advantages

- Visible and easy to understand
- Simple routing, documentation, metrics, and caching
- Easy for browsers and command-line clients

### Disadvantages

- Treats version as part of resource identity
- Links and routes change during migration
- Teams may clone the entire API instead of isolating differences

This is the most common practical choice for public REST APIs.

## 8. Header Versioning

Custom header:

~~~http
GET /orders/847
API-Version: 2026-07-16
~~~

Media-type negotiation:

~~~http
Accept: application/vnd.example.orders-v2+json
~~~

### Advantages

- Stable resource URI
- Version is representation/contract metadata
- Can support negotiated formats

### Disadvantages

- Less visible in links and browser testing
- Gateway, cache, and observability must vary on the header
- Documentation and client tooling can be harder
- Missing header needs a precise default or rejection policy

If a response depends on a request header, cache keys and `Vary` behavior must prevent one version from being served to another consumer.

## 9. Query and Host Versioning

Query:

~~~http
GET /orders/847?api-version=2
~~~

Host:

~~~text
v2.api.example.com/orders/847
~~~

Query versioning is visible but mixes representation contract with filters and can create caching mistakes.

Host versioning provides strong isolation but duplicates DNS, certificates, routing, security policy, and operational surfaces.

Choose one primary public strategy and apply it consistently. Supporting several version-selection mechanisms increases ambiguity.

## 10. Date-Based Versions

Example:

~~~http
API-Version: 2026-07-16
~~~

The date identifies a contract snapshot. This can help when many compatible and incompatible changes are bundled into known releases.

Trade-offs:

- Easy to order versions chronologically
- Does not communicate compatibility severity
- Many dates can become hard to support
- Consumers need clear upgrade differences

Date versioning still needs a compatibility, support-window, and deprecation policy.

## 11. Whole-API vs Capability Versioning

### Whole-API major version

All endpoints appear under v1 or v2.

**Benefit:** simple consumer story.  
**Cost:** unrelated endpoints may be duplicated and migrated together.

### Endpoint/resource versioning

Only changed resources receive a new contract.

**Benefit:** smaller migration.  
**Cost:** consumers may use a mixture of versions and need more documentation.

### Capability negotiation

Client requests a feature:

~~~http
Prefer: include-tax-breakdown
~~~

**Benefit:** useful for optional behavior.  
**Cost:** combinations multiply test cases.

Use a major version for genuinely incompatible contract families. Use optional capabilities sparingly for orthogonal behavior.

## 12. Internal Architecture for Multiple Versions

Avoid copying the entire business system:

~~~mermaid
flowchart LR
    V1["v1 transport adapter"] --> C["Canonical domain command/model"]
    V2["v2 transport adapter"] --> C
    C --> S["Shared business service"]
    S --> D[("Data stores")]
    S --> R1["v1 response mapper"]
    S --> R2["v2 response mapper"]
~~~

Keep version-specific parsing and representation near the boundary when domain behavior is shared.

Separate implementations may be justified when semantics differ deeply, but duplicated business logic creates:

- Divergent bug fixes
- Inconsistent authorization
- Twice the testing and operations
- Data migration complexity

## 13. Database and API Versions Are Different

Do not expose a database schema as the public contract.

An API v1 and v2 can share one evolving database through adapters. A database migration can also occur without an API version:

~~~text
expand schema -> write/read compatibility -> backfill
-> switch reads -> stop old writes -> contract schema
~~~

Versioning every API whenever a table changes is unnecessary coupling.

## 14. Default Version Behavior

Options:

- Require clients to specify a version.
- Use a documented default for unversioned requests.
- Pin each credential/application to a default account version.

Risks of silent "latest":

- A previously working client changes behavior without deployment.
- Cached and retried requests may receive different contracts.
- Incident rollback becomes difficult.

For external clients, explicit or account-pinned versions are safer than an automatically moving latest version.

## 15. Deprecation and Retirement Lifecycle

~~~mermaid
flowchart LR
    A["Announce replacement"] --> D["Mark deprecated"]
    D --> M["Measure consumer usage"]
    M --> N["Notify active owners"]
    N --> T["Test migration / dual run"]
    T --> S["Sunset old version"]
    S --> R["Remove code and data path"]
~~~

A policy should define:

- Support duration
- Announcement channels
- Migration guide and examples
- Deprecation and sunset dates
- Usage telemetry by authenticated consumer
- Exception process
- Behavior after retirement
- Rollback/emergency extension

The HTTP `Sunset` header can communicate a planned retirement time, but it does not replace direct communication and documentation.

## 16. Consumer Discovery

Before retirement, identify:

- API key, OAuth client, tenant, or partner
- Version and endpoint usage
- Last-used time and request volume
- Owner/contact
- Critical business flow

Avoid high-cardinality identifiers in general metrics; retain controlled access logs or aggregated per-consumer usage for migration.

Unknown consumers make removal risky. Registration, authentication, developer portals, and ownership metadata improve lifecycle control.

## 17. Contract Testing

Use several layers:

- OpenAPI/schema compatibility checks
- Provider integration tests for every supported version
- Generated-client compilation tests
- Consumer-driven contract tests for critical clients
- Replay of sanitized production requests
- Golden response examples
- End-to-end tests for semantics and side effects

Automated diff tools should flag removals, type changes, required fields, enum changes, status changes, and schema narrowing. Humans must review semantic changes.

## 18. Error and Pagination Compatibility

These are part of the version:

- Stable machine-readable error code
- HTTP status and retryability
- Pagination token format and ordering contract
- Rate-limit identity and quota meaning
- Idempotency-key retention and conflict behavior

Clients often contain logic around these details. Changing them casually can be more disruptive than adding a data field.

## 19. Webhook and Event Versioning

Outbound contracts also evolve.

Useful envelope:

~~~json
{
  "eventId": "evt_123",
  "eventType": "order.confirmed",
  "schemaVersion": 2,
  "occurredAt": "2026-07-16T10:30:00Z",
  "data": {}
}
~~~

Options:

- Pin each subscription to an event schema version.
- Use a versioned event type.
- Add fields compatibly and create a new major event schema for breaking changes.

Events can remain queued or replayed for months. Consumers must be able to identify and process the original schema after the producer has moved on.

## 20. Real-World Evolution Example

Initial contract:

~~~json
{
  "customerName": "Nisarg",
  "total": 2500
}
~~~

Requirement:

- Multiple names/locales
- Explicit currency and decimal-safe amount

Safe plan:

1. Add `customer` and `money` fields to v1 as optional response additions.
2. Update documentation and SDKs.
3. Measure clients still using old fields.
4. In v2, make the structured fields canonical and remove ambiguous fields.
5. Map both versions to one domain model.
6. Pin webhooks independently because stored events retain their old shape.
7. Publish migration examples and sunset date.

New problems:

- Temporary mapping and test cost
- Consumer communication
- Two representations in logs/cache
- Longer retention for replayed event schemas

## 21. AWS Example

Amazon API Gateway can route path, header, stage, or hostname-based versions to different integrations or adapters. Canary routing can test a version implementation, but it must not randomly change the contract for a client expecting a pinned version.

The AWS product is only an example. Version selection, compatibility, deprecation, and consumer migration remain application responsibilities.

## 22. Versioning Checklist

- Inventory the complete behavioral contract.
- Classify the change as additive, semantic, or breaking.
- Prefer compatible evolution when practical.
- Use one consistent public version-selection strategy.
- Keep version adapters near the boundary.
- Separate API, database, event, and deployment versions.
- Define explicit default-version behavior.
- Test every supported contract.
- Track use by known consumer and owner.
- Publish migration and deprecation timelines.
- Preserve old event/webhook schemas for replay requirements.
- Remove retired code after verified migration.

## 23. Popular Interview Questions

1. **Why do APIs need versioning?**  
   Expected answer points: incompatible contract evolution; independent client deployment; coexistence, migration, and retirement.
2. **What is a breaking API change?**  
   Expected answer points: schema or semantic incompatibility; remove/rename/type/unit/default/status/order/auth changes.
3. **Is adding a response field always backward compatible?**  
   Expected answer points: usually but not guaranteed; strict deserializers, enums, signatures, generated clients; test consumers.
4. **Path versus header versioning?**  
   Expected answer points: path visibility/routing/cache simplicity versus stable URI/negotiation; header cache and tooling complexity.
5. **Should every database migration create a new API version?**  
   Expected answer points: no; boundary adapters; expand-migrate-contract; public contract independent of storage.
6. **How do you avoid duplicating business logic across versions?**  
   Expected answer points: transport/response adapters around canonical domain service; isolate differences; test each contract.
7. **Why is a moving default "latest" risky?**  
   Expected answer points: client behavior changes without deployment; caching/retry/rollback ambiguity; pin explicitly.
8. **How do you retire v1 safely?**  
   Expected answer points: policy, telemetry, known owners, notification, migration guide, sunset, tests, exception/rollback.
9. **What is semantic compatibility?**  
   Expected answer points: field meaning, units, timing, side effects, consistency; same schema can still break clients.
10. **How do you test API compatibility?**  
    Expected answer points: schema diff, provider and generated clients, consumer contracts, replay, semantic E2E tests.
11. **How should webhooks/events be versioned?**  
    Expected answer points: envelope schema version or versioned type; subscription pinning; additive evolution; replay old schemas.
12. **When would you create v2 instead of adding fields?**  
    Expected answer points: incompatible semantics/types/removal; additive bridge too confusing/costly; clear migration boundary.

