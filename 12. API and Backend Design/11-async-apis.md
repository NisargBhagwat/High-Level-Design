# Asynchronous APIs

## 1. What an Asynchronous API Is

An asynchronous API separates acceptance of a request from completion of its work.

Synchronous:

~~~text
client request -> work completes -> final response
~~~

Asynchronous:

~~~text
client request -> durable acceptance
-> background processing -> later status/result/notification
~~~

The interface may use HTTP plus a status resource, queues/topics, webhooks, SSE, WebSocket, or a combination.

## 2. The Problem Before Async APIs

Long or bursty work inside one HTTP request causes:

- Gateway/client timeouts
- Open connections and resource pressure
- Duplicate work after retry
- Poor handling of bursts
- Tight caller-worker availability coupling
- No durable progress or recovery

Examples:

- Video transcoding
- Large report/export
- Bulk email
- Machine-learning inference job
- Multi-step onboarding
- Data import

Async acceptance lets the system buffer, schedule, retry, and scale work independently.

## 3. New Problems Introduced

- Client no longer receives immediate final outcome.
- Operation status and result lifecycle are required.
- Queues add delay and backlog.
- Delivery/processing can duplicate.
- Cancellation becomes best effort.
- Ordering and consistency need contracts.
- Debugging spans a longer workflow.
- Storage/retention is needed for operation state.

Use asynchronous design because the workflow needs it, not merely because queues are fashionable.

## 4. Asynchronous Request-Reply Pattern

~~~mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant Q as Queue
    participant W as Worker
    C->>A: POST /reports + idempotency key
    A->>A: Validate and persist operation
    A->>Q: Publish durable work
    A-->>C: 202 + Location /operations/op_123
    Q->>W: Deliver work
    W->>W: Generate report
    W->>A: Persist result/status
    C->>A: GET /operations/op_123
    A-->>C: SUCCEEDED + result link
~~~

The 202 response means accepted for processing, not completed successfully.

## 5. Operation Resource

Create a durable operation/job:

~~~http
202 Accepted
Location: /operations/op_123
Retry-After: 5
~~~

~~~json
{
  "id": "op_123",
  "status": "QUEUED",
  "submittedAt": "2026-07-16T10:30:00Z",
  "links": {
    "self": "/operations/op_123",
    "cancel": "/operations/op_123/cancellation"
  }
}
~~~

The resource decouples HTTP connection lifetime from workflow lifetime.

## 6. Operation State Machine

~~~mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> RUNNING
    QUEUED --> CANCELLED
    RUNNING --> SUCCEEDED
    RUNNING --> FAILED
    RUNNING --> CANCELLATION_REQUESTED
    CANCELLATION_REQUESTED --> CANCELLED
    CANCELLATION_REQUESTED --> SUCCEEDED
    SUCCEEDED --> EXPIRED
    FAILED --> EXPIRED
    CANCELLED --> EXPIRED
~~~

State transition rules must be atomic and monotonic where appropriate. A late worker must not change SUCCEEDED back to RUNNING.

## 7. Status Response

~~~json
{
  "id": "op_123",
  "status": "RUNNING",
  "progress": {
    "completed": 420,
    "total": 1000,
    "unit": "records"
  },
  "submittedAt": "2026-07-16T10:30:00Z",
  "startedAt": "2026-07-16T10:30:07Z",
  "updatedAt": "2026-07-16T10:31:10Z"
}
~~~

Only expose meaningful progress. A fake percentage that stays at 99% damages trust.

Alternative:

- Current phase
- Records complete
- Estimated/not estimated
- Queue position only if it can be correct/fair

## 8. Success and Result Delivery

Small result:

~~~json
{
  "id": "op_123",
  "status": "SUCCEEDED",
  "result": {
    "reportId": "rep_847"
  }
}
~~~

Large result:

~~~json
{
  "id": "op_123",
  "status": "SUCCEEDED",
  "result": {
    "downloadUrl": "short-lived-authorized-url",
    "expiresAt": "2026-07-17T10:30:00Z"
  }
}
~~~

Store large artifacts in object storage and authorize downloads. Do not return multi-gigabyte output from the status database/API.

## 9. Failure Contract

~~~json
{
  "id": "op_123",
  "status": "FAILED",
  "error": {
    "code": "SOURCE_FILE_INVALID",
    "message": "The uploaded file could not be parsed",
    "retryable": false
  }
}
~~~

Differentiate:

- Request rejected before acceptance
- Retryable worker attempt
- Final business failure
- System failure after retry exhaustion
- Cancellation
- Expired operation/result

Internal attempt errors do not all need to become client-visible states.

## 10. Idempotent Submission

Client can time out after the operation is created but before receiving 202.

Use:

~~~http
POST /reports
Idempotency-Key: report-attempt-123
~~~

Same key and request returns the same operation ID. The API should persist operation and publish work atomically through:

- Transactional outbox
- Database/queue transaction when truly supported
- Reconciliation scanner for unpublished operations

Otherwise an operation can exist without queued work or work can exist without operation state.

## 11. Queue Delivery Semantics

Queues commonly provide at-least-once delivery.

Workers need:

- Stable operation/message ID
- Idempotent state transition/effect
- Visibility/lease renewal for long jobs
- Retry classification
- Maximum attempts/DLQ
- Heartbeat/progress
- Concurrency bound

A worker can finish work and fail before acknowledging the message. Redelivery must not create a second report, charge, or notification campaign.

## 12. Outbox Pattern

~~~mermaid
flowchart LR
    A["API transaction"] --> O[("Operation row + outbox row")]
    O --> P["Outbox publisher"]
    P --> Q["Work queue"]
    Q --> W["Worker"]
    W --> S[("Operation state / result")]
~~~

The operation and outbox event commit together. Publisher retries until the queue accepts it.

New problems:

- Outbox polling/CDC
- Duplicate publication
- Cleanup
- Publish lag

Consumers remain idempotent.

## 13. Polling for Status

Polling is simple and firewall-friendly:

~~~http
GET /operations/op_123
~~~

Client should:

- Honor Retry-After or documented interval.
- Use backoff and jitter.
- Stop after terminal state/deadline.
- Use conditional GET/ETag if supported.
- Avoid thousands of clients polling in sync.

Provider should rate-limit and cache status reads appropriately.

## 14. Webhook Completion Notification

Client can supply/register callback:

~~~json
{
  "source": "s3://...",
  "callbackId": "subscription-42"
}
~~~

When terminal:

~~~text
provider -> webhook: operation.succeeded
~~~

Still keep status GET for reconciliation. Webhook delivery can be missed, duplicated, or delayed.

Do not accept arbitrary callback URLs without webhook subscription verification and SSRF protections.

## 15. SSE and WebSocket Notification

### SSE

Good for server-to-browser status updates over HTTP.

### WebSocket

Good for bidirectional, low-latency interactions and many updates.

Both need:

- Reconnect behavior
- Resume/cursor/event ID
- Authorization refresh
- Backpressure
- Status resource as source of truth

Connection notification is an optimization; durable operation state provides recovery.

## 16. Cancellation

Cancellation is usually a request:

~~~http
POST /operations/op_123/cancellation
~~~

Possible outcomes:

- QUEUED work removed/cancelled.
- RUNNING worker observes cancellation and stops safely.
- Work completes before cancellation is applied.
- External side effect cannot be undone.

Return a state such as `CANCELLATION_REQUESTED`. Do not promise cancellation after irreversible commit.

Compensation is a separate business action, not the same as stopping uncommitted work.

## 17. Priority and Fairness

A single FIFO queue can let one tenant submit millions of jobs.

Options:

- Per-tenant concurrency
- Fair scheduling
- Priority classes
- Separate queues for critical/bulk work
- Weighted quotas
- Admission limits
- Aging to prevent starvation

Priority inversion and starvation need monitoring. Do not let user-supplied "priority=critical" bypass policy.

## 18. Backpressure and Capacity

When arrival exceeds completion:

~~~text
backlog growth = arrival rate - completion rate
~~~

Observe:

- Queue depth
- Oldest-message age
- Arrival/completion rate
- Processing duration distribution
- Retry/DLQ rate
- Worker/downstream saturation

Response options:

- Scale workers within downstream capacity.
- Slow/reject new submissions.
- Apply tenant quotas.
- Degrade optional work.
- Communicate estimated delay.

A queue stores delay; it does not create processing capacity.

## 19. Ordering

Need varies:

- Independent report jobs: no ordering.
- Account commands: perhaps per-account order.
- Media chunks: strict sequence.

Global ordering limits parallelism.

Use:

- Partition key by entity
- Sequence/version
- Conditional state transitions
- Reorder buffer with bounded window

State whether order is enqueue, receive, processing-start, or committed-result order.

## 20. Correlation and Traceability

Identifiers:

~~~text
request ID: one HTTP attempt
idempotency key: one logical submission
operation ID: durable workflow
message ID: one delivery message
trace ID: causal telemetry path
business ID: report/order/import
~~~

They are related but not interchangeable.

Propagate operation/business IDs across logs, traces, queue attributes, and status responses. Do not use them as unbounded metric labels.

## 21. Async Event/Message Contract

Message envelope:

~~~json
{
  "messageId": "msg_123",
  "type": "report.generate.requested",
  "schemaVersion": 1,
  "occurredAt": "2026-07-16T10:30:00Z",
  "correlationId": "op_123",
  "subject": "report/rep_847",
  "data": {}
}
~~~

Define:

- Producer/consumer direction
- Channel/topic/queue
- Schema and compatibility
- Delivery and ordering
- Retry/DLQ
- Security/classification
- Correlation

AsyncAPI is a specification format for documenting message-driven APIs, analogous in purpose to OpenAPI for HTTP-oriented APIs.

## 22. Commands vs Events

### Command

~~~text
GenerateReport
~~~

Directed request for one owner to perform work. It can be accepted or rejected.

### Event

~~~text
ReportGenerated
~~~

Fact that occurred; zero or many subscribers may react.

Naming every message as an event can hide ownership and expected handling. Name semantics clearly.

## 23. Request-Reply over Messaging

A service can send a command and receive a reply through:

- Reply topic/queue
- Correlation ID
- Temporary or shared response channel

Useful when both sides are broker-native.

Costs:

- Timeout and orphan response handling
- Correlation state
- Duplicate response
- Reply channel lifecycle
- It can recreate synchronous coupling with more machinery

If caller blocks waiting immediately, a normal synchronous API may be simpler.

## 24. Retention and Expiry

Define:

- How long status remains queryable
- How long result download remains
- Whether operation record becomes tombstone
- Idempotency retention
- Message/DLQ retention
- Audit/legal needs

After expiry:

~~~http
410 Gone
~~~

may communicate a known expired resource, depending on API policy.

Cleanup must not remove state while retries or reconciliation can still arrive.

## 25. Security

- Authenticate and authorize submission/status/result/cancellation.
- Ensure operation IDs cannot expose another tenant's state.
- Validate all queued payloads; internal messages are not automatically trusted.
- Encrypt sensitive content and minimize payload.
- Use workload identity and least privilege for producers/consumers.
- Do not place secrets in message attributes/URLs.
- Audit state transitions and artifact access.
- Apply quotas to job creation and result storage.

Workers must re-check relevant authorization/business rules if delayed execution can outlive permissions.

## 26. Observability and SLOs

Separate:

- Submission acceptance latency
- Queue wait time
- Processing time
- End-to-end completion time
- Success/final failure/cancellation
- Queue oldest age and backlog
- Retry/DLQ
- Stuck RUNNING/lease
- Poll/webhook notification lag
- Result download success

An HTTP 202 rate is not the business success rate.

Possible SLO:

~~~text
99% of accepted standard reports complete within 10 minutes,
excluding client-cancelled operations.
~~~

## 27. Node.js API Sketch

~~~javascript
app.post("/reports", async (request, response) => {
  const key = request.get("Idempotency-Key");
  const command = validateReportRequest(request.body);

  const operation = await database.transaction(async (tx) => {
    const existing = await tx.idempotency.find(key, request.auth.tenantId);
    if (existing) return existing.operation;

    const created = await tx.operations.create({
      tenantId: request.auth.tenantId,
      status: "QUEUED",
      command,
    });

    await tx.outbox.insert({
      type: "report.generate.requested",
      correlationId: created.id,
      data: { operationId: created.id },
    });

    await tx.idempotency.bind(key, created.id);
    return created;
  });

  response
    .status(202)
    .location(`/operations/${operation.id}`)
    .json(operation);
});

app.get("/operations/:id", async (request, response) => {
  const operation = await operations.findAuthorized(
    request.params.id,
    request.auth
  );
  response.json(operation);
});
~~~

The sketch omits request fingerprinting, errors, versioning, and the outbox publisher/worker, but shows the transactional acceptance boundary.

## 28. When Not to Use Async

Prefer synchronous when:

- Work is short and predictably within deadline.
- Caller needs immediate final result.
- Queue/state complexity adds no resilience benefit.
- Operation cannot be meaningfully accepted before final validation.
- Product cannot represent pending state.

Async is not a way to hide an inefficient query. Optimize the work and choose the interaction contract from user needs.

## 29. Real-World Export Example

Requirement: export 50 million transactions.

Bad:

~~~text
GET /transactions/export -> hold HTTP for 30 minutes
~~~

Async design:

1. POST validates filters and idempotency key.
2. Transaction creates operation plus outbox.
3. Return 202 and Location.
4. Worker reads a fixed data snapshot in chunks.
5. Progress records completed rows.
6. Output streams to object storage.
7. Terminal state contains short-lived authorized download.
8. Webhook/SSE optionally notifies; polling remains recovery path.
9. Result and operation expire by policy.
10. Cancellation stops future chunks but does not pretend completed file writes never occurred.

New problems:

- Snapshot consistency
- Storage and cleanup
- Fair worker scheduling
- Duplicate chunk processing
- Long-running lease/recovery

## 30. AWS Example

An AWS implementation might use API Gateway/Lambda or ECS for submission, RDS/DynamoDB for operation state and idempotency, SQS for work, Step Functions for multi-step orchestration, EventBridge/SNS for events, and S3 for large results. Webhooks or WebSocket/SSE-capable services can notify clients.

The pattern remains the same without AWS: durable acceptance, explicit operation state, idempotent workers, bounded retries, observable backlog, and recoverable result delivery.

## 31. Async API Checklist

- Async interaction is justified by duration, burst, or decoupling.
- 202 means durable acceptance, not completion.
- Operation resource and terminal states are defined.
- Submission uses idempotency.
- Operation and work publication have no crash gap.
- Worker processing/effects are idempotent.
- Retry, lease, DLQ, and reconciliation are designed.
- Polling interval/backoff and optional notifications are documented.
- Cancellation and irreversible effects are honest.
- Priority, tenant fairness, and backpressure exist.
- Result/status/idempotency retention is explicit.
- SLO measures accepted-to-terminal business outcome.

## 32. Popular Interview Questions

1. **What is an asynchronous API?**  
   Expected answer points: separates durable acceptance from completion; status/result/notification later.
2. **What does HTTP 202 mean?**  
   Expected answer points: accepted for processing, not final success; Location/status resource and retry guidance.
3. **What should an operation resource contain?**  
   Expected answer points: ID, status, timestamps, meaningful progress, result/error, links, expiry.
4. **How do you avoid the database-to-queue crash gap?**  
   Expected answer points: operation plus outbox in one transaction; retrying publisher; idempotent consumer.
5. **Why is idempotency required for async submission?**  
   Expected answer points: response may be lost after operation creation; return same operation for same logical request.
6. **How should clients learn completion?**  
   Expected answer points: polling with backoff/Retry-After, webhook/SSE/WebSocket optimization, status source of truth.
7. **Can cancellation be guaranteed?**  
   Expected answer points: usually request/best effort; race with completion; irreversible effect needs compensation.
8. **How do queues provide backpressure?**  
   Expected answer points: buffer finite burst/measure backlog; do not create capacity; admission/rate/worker/downstream limits.
9. **How do workers handle duplicate messages?**  
   Expected answer points: stable operation/message ID, conditional state, transactional dedupe/effect, downstream idempotency.
10. **Command versus event?**  
    Expected answer points: directed request to owner versus fact broadcast to zero/many; different semantics/ownership.
11. **What SLO should an async API use?**  
    Expected answer points: acceptance plus end-to-end completion/failure, queue wait, processing, terminal business success.
12. **When should you avoid async APIs?**  
    Expected answer points: short predictable work, immediate result required, pending UX absent, complexity no benefit.

