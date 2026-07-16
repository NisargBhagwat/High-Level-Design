# Design a Payment Processing System

This mock interview designs a payment orchestration service that creates payment intents, authorizes/captures through external processors, supports additional authentication, refunds, webhooks, an internal double-entry ledger, and reconciliation. Correctness comes from idempotent state transitions, immutable money records, explicit unknown outcomes, and repair, not from claiming exactly-once networks.

## 1. Interview Prompt

> Design a payment system for an e-commerce platform. It should charge customers through external payment providers and support authorization, capture, refunds, and status tracking.

## 2. Clarifying Conversation

**Candidate:** Are we a payment processor acquiring cards ourselves, or an orchestration layer integrating regulated providers?

**Interviewer:** We integrate one or more payment service providers. Card data should be tokenized so most services never see it.

**Candidate:** Do we support immediate charge and separate authorize/capture?

**Interviewer:** Both. Support partial capture/refund and additional customer authentication.

**Candidate:** What does success mean: provider authorization, capture, or final settlement?

**Interviewer:** Expose those as distinct states. Settlement may happen later.

**Candidate:** What scale and availability?

**Interviewer:** 100 million payment attempts/day, 20x peak around campaigns. Never intentionally double charge. A request can return pending if outcome is unknown.

**Candidate:** Do we need an internal financial ledger and provider reconciliation?

**Interviewer:** Yes. Include both.

## 3. Functional Requirements

- Create a payment intent idempotently for amount/currency/order/merchant.
- Attach a tokenized payment method.
- Authorize and optionally capture immediately.
- Handle `REQUIRES_ACTION` customer authentication.
- Capture authorized amount fully or partially.
- Void/cancel unused authorization.
- Refund captured amount fully or partially.
- Consume signed provider webhooks.
- Query accurate current state and immutable attempt history.
- Record balanced internal ledger entries.
- Reconcile internal records against provider reports/settlement.
- Support disputes/chargebacks conceptually.

Out of scope: card-network implementation, exchange-rate engine, merchant underwriting, fraud-model internals, and jurisdiction-specific legal advice.

## 4. Non-Functional Requirements

| Requirement | Meaning |
|---|---|
| No logical duplicate charge | Same business command returns/reuses one intent/outcome |
| Auditability | Immutable request, transition, attempt, webhook, and ledger history |
| Durability | Accepted intent and completed money transition cannot disappear |
| Honest uncertainty | Timeout can produce `PENDING/UNKNOWN`, not guessed failure |
| Security | Minimize PCI scope, tokenize, encrypt, least privilege, never log secrets |
| Availability | Multi-zone; provider isolation; async recovery |
| Reconciliation | Detect and repair divergence with provider/settlement |
| Precision | Exact amount/currency and explicit rounding rules |

## 5. Scale Estimation

~~~text
100 million attempts/day
100,000,000 / 86,400 ~= 1,160 attempts/second average
assume 20x peak          ~= 23,000 attempts/second peak
~~~

Each logical payment may produce:

- Several API commands/retries
- One or more provider attempts
- Several webhooks
- Multiple ledger transactions
- Outbox/events and reconciliation rows

At ten durable records/events per attempt, the system handles roughly one billion records/day before indexes/replicas. Financial retention can be years, so operational hot state and immutable archive/reporting must be separated.

## 6. Money Model

Represent amount as:

~~~text
amount_minor: integer
currency: ISO-style currency code
~~~

Example: INR 125.00 -> `12500` minor units if currency definition uses two decimals.

Rules:

- Never use binary floating point for authoritative money.
- Amount is always paired with currency.
- Currency exponent/rounding comes from a versioned reference.
- Store original amount and allocated tax/discount separately upstream.
- Payment intent amount cannot silently change after a provider attempt; create controlled update/new intent according to state.
- Refund total cannot exceed captured amount minus prior successful refunds unless business explicitly supports credits separately.

## 7. Core Entities

~~~text
PaymentIntent(payment_id, merchant_id, order_id, amount_minor, currency,
              capture_method, state, payment_method_ref,
              idempotency_scope/key, version, created_at)
PaymentAttempt(attempt_id, payment_id, provider, provider_request_id,
               operation, amount_minor, state, request_hash,
               provider_reference, started_at, completed_at)
PaymentTransition(transition_id, payment_id, from_state, to_state,
                  command_id, reason, occurred_at)
Refund(refund_id, payment_id, amount_minor, state, provider_ref, version)
ProviderEvent(provider, provider_event_id, payload_ref,
              received_at, processing_state)
LedgerTransaction(ledger_tx_id, business_ref, type, occurred_at, state)
LedgerEntry(ledger_tx_id, account_id, currency, direction, amount_minor)
ReconciliationCase(case_id, provider, reference, discrepancy, state)
~~~

Payment state is operational truth. Ledger records financial movement. They relate but are not one mutable row.

## 8. API Design

### Create intent

~~~http
POST /v1/payment-intents
Idempotency-Key: order-842-payment-v1

{
  "merchantId": "merchant-8",
  "orderId": "order-842",
  "amountMinor": 12500,
  "currency": "INR",
  "captureMethod": "MANUAL",
  "paymentMethodToken": "pm_tok_..."
}
~~~

### Confirm/authorize

~~~http
POST /v1/payment-intents/pay-71/confirm
Idempotency-Key: order-842-confirm-v1
~~~

### Capture

~~~http
POST /v1/payment-intents/pay-71/captures
Idempotency-Key: shipment-91-capture-v1

{"amountMinor": 10000}
~~~

### Refund

~~~http
POST /v1/payments/pay-71/refunds
Idempotency-Key: return-44-refund-v1

{"amountMinor": 2500, "reason": "RETURNED_ITEM"}
~~~

Every mutation returns a stable resource/operation state. `202 PENDING` is valid when provider outcome is unresolved.

## 9. High-Level Architecture

~~~mermaid
flowchart LR
    O["Order/merchant services"] --> API["Payment API"]
    API --> PDB[("Payment state and attempts")]
    API --> ORCH["Payment workflow"]
    ORCH --> RISK["Risk/rules"]
    ORCH --> AD["Provider adapters"]
    AD --> PSP["External payment providers"]
    PSP --> WH["Webhook ingress"]
    WH --> PDB
    PDB --> OB["Transactional outbox"]
    OB --> EV["Payment event stream"]
    EV --> LED["Ledger service"]
    EV --> REC["Reconciliation pipelines"]
    LED --> LDB[("Double-entry ledger")]
~~~

Provider adapters normalize external APIs but retain raw provider codes/references for audit. The ledger and reconciliation are explicit, not an afterthought.

## 10. Payment Intent State Machine

~~~mermaid
stateDiagram-v2
    [*] --> REQUIRES_PAYMENT_METHOD
    REQUIRES_PAYMENT_METHOD --> REQUIRES_CONFIRMATION
    REQUIRES_CONFIRMATION --> PROCESSING
    PROCESSING --> REQUIRES_ACTION
    REQUIRES_ACTION --> PROCESSING
    PROCESSING --> AUTHORIZED
    PROCESSING --> FAILED
    PROCESSING --> PENDING_UNKNOWN
    PENDING_UNKNOWN --> AUTHORIZED
    PENDING_UNKNOWN --> FAILED
    AUTHORIZED --> PARTIALLY_CAPTURED
    AUTHORIZED --> CAPTURED
    PARTIALLY_CAPTURED --> CAPTURED
    AUTHORIZED --> CANCELLED
    CAPTURED --> PARTIALLY_REFUNDED
    PARTIALLY_REFUNDED --> REFUNDED
    CAPTURED --> REFUNDED
~~~

Real providers differ. Define a normalized state model and store provider-specific substate/raw events.

Authorization reserves ability/credit under provider/network rules. Capture requests transfer/settle later. Provider acceptance, clearing, settlement, payout, and dispute are distinct stages.

## 11. Create and Confirm Flow

1. Authenticate merchant/service and authorize merchant/order scope.
2. Validate amount/currency/capture method/token reference.
3. Atomically create or return intent by idempotency key and request hash.
4. On confirm, conditionally move to `PROCESSING` and create provider attempt with stable request reference.
5. Apply risk/routing decision.
6. Submit through provider adapter with provider-supported idempotency key.
7. Persist provider response and state transition.
8. Commit outbox event.
9. Return `AUTHORIZED`, `CAPTURED`, `REQUIRES_ACTION`, `FAILED`, or `PENDING_UNKNOWN`.

Never hold a database transaction open during remote provider I/O. Persist attempt state before call and resolve it afterward.

## 12. Idempotency Contract

Scope keys by authenticated merchant/account and operation endpoint.

Idempotency record stores:

~~~text
scope + key
canonical request hash
resource/command ID
execution state
final or current response reference
created_at + retention
~~~

Rules:

- Same key and same request returns same logical operation.
- Same key with different amount/currency/request returns conflict.
- Concurrent first requests coordinate so only one provider attempt begins.
- Retention covers realistic client/network retry and business replay windows.
- Provider idempotency key derives from stable internal attempt/operation ID, not a random retry ID.

Idempotency prevents duplicate logical initiation. It does not eliminate provider callbacks, duplicate transport, or manual reconciliation.

## 13. Unknown Outcome Problem

Sequence:

~~~text
payment service -> provider: authorize
provider commits authorization
response is lost / timeout
~~~

The payment is not safely "failed." Correct behavior:

1. Persist attempt as `PENDING_UNKNOWN`.
2. Do not create a new unrelated charge.
3. Query provider by stable idempotency/client reference.
4. Wait for signed webhook.
5. Retry same provider operation only if provider contract makes it safe.
6. Escalate/reconcile after deadline.

The caller receives pending and polls/receives order update. Honest uncertainty is safer than a fast wrong answer.

## 14. Additional Authentication

Provider may return `REQUIRES_ACTION` with client action/redirect/challenge token.

Flow:

1. Persist action state and provider reference.
2. Return short-lived client action data.
3. Client performs provider-hosted authentication.
4. Provider sends webhook and/or client asks server to resume.
5. Server queries authoritative provider state and conditionally advances intent.

Never trust a client message saying authentication succeeded without provider verification.

Action session expires; order/inventory hold policy must account for customer delay.

## 15. Capture and Partial Capture

Capture command validates:

~~~text
0 < requested_capture
sum(successful captures + requested) <= authorized amount
authorization not expired/cancelled
order/fulfillment reference allowed
currency unchanged
~~~

One payment can have several capture records if provider/business permits. Each uses stable idempotency key such as shipment line allocation.

Conditional local reservation of capturable amount prevents concurrent captures from exceeding authorization. Unknown provider capture remains reserved/pending until resolved; do not release capacity prematurely.

## 16. Refunds

Refund is its own durable resource/workflow:

~~~text
REQUESTED -> PROCESSING -> SUCCEEDED | FAILED | PENDING_UNKNOWN
~~~

Validate cumulative successful and in-progress refund allocation against captured amount. Use one stable provider refund reference per internal refund.

A successful API response may mean provider accepted refund, while bank posting takes days. Expose provider/settlement states honestly.

Refund retry and webhook processing follow the same unknown-outcome/idempotency principles as charge.

## 17. Provider Adapter and Routing

Adapter responsibilities:

- Convert normalized intent to provider request.
- Attach stable idempotency/client reference.
- Authenticate/sign request and protect credentials.
- Map response/error into retryable, permanent, action-required, and unknown.
- Preserve raw code/reference safely.
- Verify/map webhooks.
- Query operation state and download reconciliation reports.

Routing may use merchant, country, currency, payment method, provider capability, cost, approval performance, and health.

Immediate failover after timeout can double charge across providers because first provider may have succeeded and tokens may not be portable. New-provider attempt requires proven failure/cancel or explicit duplicate-risk workflow.

The trade-off is that multi-provider routing improves coverage and planned resilience, but adds semantic normalization, reconciliation, credential scope, and cross-provider duplicate risk. Correctness wins over instant failover after an unknown outcome.

## 18. Retry Policy

Retry only when:

- Operation is idempotent at provider boundary.
- Error is classified transient.
- Total deadline/attempt policy remains.
- Provider rate limit and `Retry-After` are honored.
- Circuit/bulkhead and merchant limits allow.

Do not retry:

- Card declined/insufficient funds as a technical retry
- Invalid token/amount/currency
- Fraud rejection without new authorized decision
- Unknown outcome using a new operation ID

Use exponential backoff with jitter. Human/customer action may be required instead of retry.

## 19. Webhook Ingestion

Provider callbacks can be duplicate, delayed, reordered, forged, or delivered before synchronous response processing finishes.

Flow:

1. Receive raw bytes at provider-specific endpoint.
2. Verify signature using exact raw payload, timestamp, and replay window.
3. Persist raw payload reference and unique provider event ID.
4. Return acknowledgment quickly after durable receipt.
5. Asynchronously map to payment/attempt/refund.
6. Deduplicate event and apply allowed state transition conditionally.
7. Publish normalized event through outbox.
8. Quarantine unknown references/schema for investigation.

When webhook conflicts with local state, query provider and reconcile rather than applying arrival order blindly.

## 20. Double-Entry Ledger

Every ledger transaction has equal total debits and credits in one currency:

~~~text
sum(debits) = sum(credits)
~~~

Illustrative captured payment of INR 125.00 before fees/settlement detail:

~~~text
Debit  Provider receivable     12500
Credit Merchant payable       12500
~~~

When provider settles cash:

~~~text
Debit  Cash/provider balance   12500
Credit Provider receivable     12500
~~~

Actual accounting depends on legal/business model. The design principles are:

- Append immutable balanced entries.
- Never edit history to fix it; post reversal/adjustment.
- Stable business reference prevents duplicate posting.
- Currency never balances against another currency without explicit FX transaction/accounts.
- Operational payment state and ledger are reconciled.

## 21. Ledger Storage and Balance

Tables:

~~~text
ledger_transaction(id, business_ref unique, type, occurred_at, metadata)
ledger_entry(transaction_id, account_id, currency, debit_minor, credit_minor)
account_balance(account_id, currency, posted_balance, version)
~~~

One database transaction:

- Validates entries are balanced and nonnegative as appropriate.
- Inserts immutable transaction/entries.
- Updates materialized account balances conditionally or emits for projection.

Ledger entries are authoritative; balances/statements can be recomputed. Partitioning must preserve atomic ledger transaction, often by ledger/merchant/currency ownership or a transactional database with careful scale design.

## 22. Payment Events and Outbox

Payment state transaction includes outbox event such as:

~~~text
PaymentAuthorized
PaymentCaptured
PaymentFailed
RefundSucceeded
PaymentRequiresAction
~~~

Consumers include order workflow, ledger, notifications, fraud analytics, and reconciliation.

At-least-once publication means each consumer uses event/business reference dedupe. Ledger posting key can be `(payment_transition_id, ledger_rule_version)`.

Do not let broker availability decide whether a provider-successful payment can be durably recorded.

## 23. Reconciliation

Reconciliation compares independent records:

### Operational reconciliation

- Internal intent/attempt versus provider API state
- Unknown/processing attempts past deadline
- Webhook gaps or unknown provider references

### Financial reconciliation

- Internal captures/refunds/fees versus provider transaction report
- Provider report versus bank/settlement statement
- Ledger receivable/payable/cash balances

Pipeline:

1. Ingest immutable provider report with checksum/version.
2. Normalize provider records.
3. Match by provider/internal references and amount/currency/date.
4. Classify exact match, timing difference, missing internal, missing provider, amount mismatch, duplicate.
5. Auto-repair only safe deterministic cases.
6. Create auditable case for manual resolution.

Reconciliation is a primary correctness mechanism, not merely analytics.

## 24. Settlement, Fees, and Disputes

Authorization/capture does not mean merchant cash has settled. Model provider settlements and fees separately.

A dispute/chargeback can occur later:

~~~text
DISPUTE_OPENED -> EVIDENCE_SUBMITTED -> WON | LOST
~~~

Ledger posts reserve/chargeback/fee transactions according to business rules. Do not rewrite the original capture as if it never occurred.

Long retention and immutable evidence/audit are necessary, with privacy/access controls.

## 25. Concurrency Control

Race examples:

- Two confirm requests
- Capture and cancel authorization
- Two partial captures
- Refund and chargeback
- Webhook and synchronous response

Use:

- Expected payment version/state in conditional transaction
- Unique command/idempotency key
- Reserved in-progress amount
- State-transition table defining allowed edges
- One logical owner/partition per payment intent

Do not use a distributed lock as the only correctness mechanism. Locks expire/crash; durable conditional state is authoritative.

## 26. Multi-Region Design

Payments favor consistency and auditability over active-active mutation convenience.

Suggested design:

- Globally route `payment_id`/merchant to a home region.
- One active workflow owner mutates an intent.
- Replicate state/ledger to DR/read regions according to RPO.
- Provider webhooks accepted regionally but forwarded/deduplicated at owner.
- Use globally unique IDs and provider references.
- Failover requires term/fencing and reconciliation of in-flight attempts before new provider calls.
- Read status can use replicas with version/read-your-write routing.

A network partition should make a payment temporarily pending/unavailable rather than create two charges.

## 27. Provider and Internal Failure Isolation

- Separate connection pools/concurrency/queues per provider and operation.
- Circuit breakers count transport/5xx/slow failures, not valid declines.
- Merchant/provider rate limits prevent one tenant from consuming capacity.
- Capture/refund/authorization priorities may differ.
- Bounded queues expire obsolete authorization attempts.
- Provider fallback is policy-controlled and outcome-aware.

If ledger projection is delayed, payment capture recording still commits and outbox retries. If authoritative ledger posting is required before response by business, keep it in one local transaction/boundary or return pending; do not fake atomicity across databases.

## 28. Security and Compliance

- Use provider-hosted fields/mobile SDK/tokenization so raw card data bypasses general backend.
- Never store CVV/security code after authorization; avoid logging PAN/tokens/secrets.
- Reduce and document PCI scope; segment payment environment.
- Encrypt in transit/at rest with managed keys and strict key access.
- Strong workload identity, least privilege, dual control for sensitive operations.
- Rotate provider/API/webhook credentials.
- Verify webhook signatures and replay windows.
- Protect against card testing, account takeover, refund abuse, and admin fraud.
- Audit every state, manual override, refund, ledger adjustment, key/config change.
- Token references are still sensitive and access-controlled.
- Apply data residency/retention/deletion where financial law and privacy policy permit.

Never expose raw provider secrets or detailed decline reason that helps attackers.

## 29. Observability and Correctness Metrics

Technical:

- API/provider latency and error by operation/provider/region
- Payment state distribution and age
- Unknown/pending attempt count and resolution time
- Webhook receipt/process lag, signature failures, duplicates
- Outbox/consumer lag
- Circuit, queue, concurrency, quota saturation

Business/correctness:

- Authorization/capture approval rates with safe dimensions
- Duplicate-charge and duplicate-ledger-post incidents
- Capture/refund amount invariant violations
- Payment-order mismatches
- Reconciliation unmatched amount/count/age
- Settlement/fee difference
- Manual adjustment/case volume

Alerts use money amount and age, not only record count. One large unmatched settlement may matter more than many tiny timing differences.

## 30. Reliability, Backup, and Recovery

- Multi-zone transactional payment and ledger stores.
- Point-in-time recovery and immutable audit/report archives.
- Durable outbox/webhook raw store/provider references.
- Tested restore with ledger balance/invariant verification.
- Rebuildable materialized balances/statements from entries.
- Provider query/report as independent recovery evidence, not sole source.
- Runbooks for unknown attempts, webhook outage, provider outage, key compromise, and regional failover.

Backups protect records; they do not resolve a payment currently unknown at the provider. Reconciliation does.

## 31. AWS Mapping Example

- API Gateway/ALB and isolated stateless payment services
- Aurora/RDS for transactional payment state, idempotency, attempts, ledger, and cases; other transactional stores are possible
- SQS/EventBridge/MSK/Kinesis for outbox-fed workflows/events
- Step Functions or durable workflow engine for long-running action/reconciliation where appropriate
- S3 for encrypted immutable provider reports/raw webhook archives/audit exports
- KMS, CloudHSM where requirements justify, Secrets Manager, IAM, WAF
- CloudWatch/OpenTelemetry plus security/audit services

External PSP SDK/tokenization handles sensitive payment method capture. AWS service names do not replace PCI scope analysis.

## 32. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Client sends create twice | Same idempotency key/request returns same intent |
| Two confirm requests race | Conditional state plus command key creates one logical provider attempt |
| Provider authorizes but response is lost | `PENDING_UNKNOWN`; query/webhook/reconcile same reference, no blind new charge |
| Webhook arrives before API response | Idempotent allowed transition; later response cannot move state backward |
| Webhook duplicates | Provider event ID dedupe |
| Partial capture requests exceed auth | Atomic in-progress/success allocation rejects excess |
| Refund times out | Pending unknown refund; provider query/callback before retry/new refund |
| Provider outage | Isolated queue/breaker; pending/fail according to operation; controlled routing only after outcome certainty |
| Ledger consumer retries | Unique business posting reference returns same balanced transaction |
| Region fails mid-attempt | Fenced owner; reconcile provider attempt before continuation |

## 33. Common Interview Mistakes

- Saying exactly-once payment over a network
- Marking timeout as failed
- Retrying with a new idempotency key/provider immediately
- Using floating-point money
- One mutable transaction row with no attempt/audit history
- Treating authorization as settlement
- Trusting client authentication success
- Processing webhooks without raw-body signature/replay/dedupe
- Updating ledger entries instead of reversal/adjustment
- No balanced double-entry invariant
- No provider/report/bank reconciliation
- Multi-region active-active calls on the same payment without owner/fencing
- Logging tokens, PAN, CVV, or sensitive decline data

## 34. Five-Minute Interview Answer

> The API creates a payment intent idempotently using exact amount/currency and an external tokenized payment method. Confirm conditionally creates one durable provider attempt with a stable internal and provider idempotency reference, then calls the provider outside the database transaction. Response maps to authorized, captured, requires-action, rejected, or pending-unknown. A timeout is unknown; the service queries/waits for signed webhook/reconciles the same reference and never creates an unrelated retry.
>
> Capture, void, and refund are separate idempotent resources with atomic cumulative amount reservations. Provider webhooks are signature/replay checked, durably stored, deduplicated, and applied through allowed versioned transitions. Every state transaction writes an outbox event. A double-entry ledger posts immutable balanced entries under unique business references; corrections are reversal/adjustment entries, and balances are rebuildable.
>
> Reconciliation ingests provider and settlement reports, matches amount/currency/references, classifies timing versus true differences, and creates auditable repair cases. Each payment has one regional owner; failover fences the old owner and resolves in-flight attempts before any new provider call. Providers have isolated pools, breakers, rate limits, and outcome-aware routing. I monitor pending age, webhook/outbox lag, duplicate invariants, amount allocation, ledger balance, order mismatches, and unmatched reconciliation money.

## 35. Design Checklist

- Processor versus orchestrator, methods, auth/capture/refund, ledger scope clarified
- Attempts/QPS and record/event amplification estimated
- Exact money/currency and immutable intent constraints defined
- Payment intent, attempt, transition, refund, webhook, ledger entities separated
- API and provider idempotency contracts explicit
- State machine includes requires-action and unknown outcomes
- Capture/refund cumulative concurrency handled
- Provider adapter, retry classification, and failover risk explained
- Webhooks verified, durable, deduplicated, and ordered by state rules
- Double-entry immutable ledger and reversals included
- Operational and financial reconciliation designed
- Single regional owner/fenced failover, security, observability, and recovery covered

## 36. Popular Interview Questions

1. **How do you prevent double charging?**  
   Expected answer points: business/API idempotency with request hash, conditional one attempt, stable provider idempotency/reference, unknown-outcome query/reconcile.
2. **What happens when a provider call times out?**  
   Expected answer points: outcome unknown, persist pending, no blind new charge, query same reference/wait webhook/reconcile, inform caller pending.
3. **Authorization versus capture versus settlement?**  
   Expected answer points: reserve ability/funds, initiate finalized charge, later network/provider cash movement; distinct states and expiries.
4. **How do webhooks work safely?**  
   Expected answer points: raw-body signature, timestamp/replay, durable receipt, provider event dedupe, allowed transition, async process/query conflicts.
5. **Why use a payment intent?**  
   Expected answer points: stable lifecycle across retries/authentication/attempts, amount/currency/order identity, status query and reconciliation.
6. **How do partial captures/refunds avoid exceeding amount?**  
   Expected answer points: atomic cumulative successful+in-progress allocation, stable operation resources/keys, unknown reservations held until resolved.
7. **What is a double-entry ledger?**  
   Expected answer points: immutable transaction with equal debits/credits per currency, accounts/entries, reversal not edit, rebuildable balances.
8. **Payment state versus ledger?**  
   Expected answer points: operational workflow/provider status versus financial positions/movements; linked events and reconciliation, neither casually replaces other.
9. **Why is reconciliation necessary?**  
   Expected answer points: independent provider/network/report failures; match internal/provider/settlement/bank, classify discrepancy, repair/audit.
10. **Can you fail over to another provider after timeout?**  
    Expected answer points: not until first outcome proven/cancelled or explicit duplicate-risk path; tokens/capabilities differ; stable routing and query.
11. **How do you process customer authentication?**  
    Expected answer points: persist requires-action, short-lived provider client action, provider verification/webhook/query, resume state; do not trust client claim.
12. **How do multi-region payments work?**  
    Expected answer points: one intent home/owner, global webhook ingress forwarding, replication/read, term/fencing and in-flight reconciliation before failover calls.
13. **What data must never be logged/stored?**  
    Expected answer points: CVV, raw sensitive card data, secrets; tokenize, redact tokens/PII/provider payload fields, PCI least privilege/retention.
14. **What do you retry?**  
    Expected answer points: only safe idempotent transient operation under deadline/backoff/jitter/provider rate; not decline/invalid/fraud/new-ID unknown.
15. **What are the most important alerts?**  
    Expected answer points: unknown/pending age and amount, duplicate/invariant violation, webhook/outbox lag, provider errors, unbalanced ledger, reconciliation money/age.
