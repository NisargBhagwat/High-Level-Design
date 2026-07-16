# Database Transactions

## 1. What a Transaction Is

A **transaction** is a group of database operations treated as one logical unit of work.

Example bank transfer:

```text
Debit account A
Credit account B
Record transfer
```

The business operation is incomplete unless all required changes succeed together. A transaction defines the boundary within which the database provides atomicity, consistency enforcement, isolation, and durability according to its configuration.

## 2. The Problem Before Transactions

Without a transaction:

1. Account A is debited.
2. The process crashes.
3. Account B is never credited.

The database now contains a partial business operation.

Other failures include:

- Two buyers reserve the same final item.
- A user sees half of an update.
- A retry creates a duplicate record.
- Related rows violate an invariant.
- A server acknowledges a write that disappears after crash.

Transactions allow the datastore to coordinate related changes and recover cleanly from failures.

## 3. Basic Transaction Lifecycle

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1 AND balance >= 500;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;

INSERT INTO transfers (id, from_account, to_account, amount, status)
VALUES ('tx-847', 1, 2, 500, 'COMPLETED');

COMMIT;
```

Possible outcomes:

- `COMMIT`: publish the transaction's changes durably according to the database guarantee.
- `ROLLBACK`: discard its uncommitted changes.
- Automatic abort: database rejects or cancels the transaction after an error, deadlock, timeout, or serialization conflict.

## 4. Autocommit

Many clients run each statement as an implicit transaction by default.

```sql
UPDATE users SET display_name = 'Nisarg' WHERE id = 42;
```

Autocommit is convenient for one independent statement. It does not group several statements automatically.

If an operation requires three related writes, explicitly define one transaction boundary or use one atomic statement when possible.

## 5. Transaction Boundary

The transaction boundary should contain exactly the state that must change atomically.

Too narrow:

- Partial updates become visible.
- Invariants can be violated.

Too broad:

- Locks or versions are retained longer.
- More rows contend.
- Deadlock probability rises.
- External calls delay commit.
- Retry cost increases.

Good rule: keep transactions short, database-local, deterministic, and centered on one business invariant.

## 6. Atomic SQL Statements

Prefer one conditional statement over read-then-write when possible.

Unsafe pattern:

```text
Read stock = 1
If stock > 0, write stock = 0
```

Two requests can both read 1.

Safer atomic statement:

```sql
UPDATE inventory
SET available = available - 1
WHERE product_id = 100
  AND available >= 1;
```

The application checks the affected-row count. Zero means reservation failed.

One statement reduces round trips and concurrency windows, though multi-table invariants may still require a transaction.

## 7. Reads Inside a Transaction

What a transaction sees depends on isolation level and database implementation.

Possible behavior:

- Read latest committed data per statement.
- Read one stable snapshot for the whole transaction.
- Block on concurrent writers.
- Read own uncommitted writes.
- Fail at commit if concurrency creates a serialization conflict.

Never assume "inside a transaction" means full serial behavior. Choose and understand the isolation guarantee.

## 8. How Databases Implement Transactions

Common building blocks include:

- Write-ahead log (WAL) or transaction log
- Undo information
- Locks
- Multi-Version Concurrency Control (MVCC)
- Commit records
- Recovery procedures
- Checksums and page consistency

Simplified write flow:

```mermaid
sequenceDiagram
    participant A as Application
    participant D as Database
    participant L as Durable log
    participant P as Data pages

    A->>D: Execute updates
    D->>D: Validate/lock/create versions
    A->>D: COMMIT
    D->>L: Persist commit log according to policy
    L-->>D: Durable
    D-->>A: Commit success
    D->>P: Flush changed pages later
```

The log can make commit durable without immediately rewriting every final data page.

## 9. Write-Ahead Logging

The database records enough change information in a sequential log before modified pages are considered safely persisted.

After a crash, recovery can:

- Redo committed changes not yet present in data pages.
- Undo incomplete changes where the engine design requires it.
- Restore a consistent database state.

The exact process varies. The HLD point is that durable logging separates transaction commit from slower random page writes.

## 10. Undo and Rollback

If a transaction aborts, its changes must not become committed state.

Engines may:

- Restore previous values using undo records.
- Leave new MVCC versions invisible and later clean them.
- Reverse index changes.

Rollback of a very large transaction can take significant time and resources. "Rollback" is not always instantaneous.

## 11. Savepoints

A savepoint marks a position within a transaction:

```sql
BEGIN;

INSERT INTO orders (...);
SAVEPOINT order_created;

INSERT INTO optional_audit_details (...);

ROLLBACK TO SAVEPOINT order_created;
COMMIT;
```

Savepoints allow partial rollback within one transaction, but they do not create independent committed subtransactions. Locks and resources may remain until the outer transaction finishes, depending on engine behavior.

## 12. Locks

Databases use locks to protect resources or coordinate conflicting operations.

Examples:

- Shared/read locks
- Exclusive/write locks
- Row locks
- Page locks
- Table locks
- Predicate or key-range locks

Locks solve concurrent conflict but introduce waiting and deadlocks.

Lock granularity trade-off:

- Fine-grained locks increase concurrency but require more lock state.
- Coarse locks use less metadata but block more unrelated work.

## 13. MVCC

Multi-Version Concurrency Control keeps multiple logical versions so readers can access a consistent snapshot while writers create newer versions.

Benefits:

- Readers often do not block writers.
- Stable snapshots are possible.
- High read concurrency.

New problems:

- Old versions need cleanup.
- Long transactions delay cleanup.
- Snapshot isolation can allow write skew.
- Storage grows under heavy updates.

MVCC reduces blocking; it does not remove write conflicts or all anomalies.

## 14. Deadlocks

A deadlock occurs when transactions wait in a cycle.

```text
Transaction A holds row 1, waits for row 2
Transaction B holds row 2, waits for row 1
```

The database detects or times out the cycle and aborts one transaction.

Mitigations:

- Lock resources in a consistent order.
- Keep transactions short.
- Use appropriate indexes so fewer rows are locked.
- Avoid user interaction or remote calls inside a transaction.
- Retry the aborted transaction safely.

Deadlocks are an expected concurrency condition, not always a database defect.

## 15. Transaction Retries

Transactions may fail because of:

- Deadlock victim selection
- Serialization conflict
- Temporary connection loss
- Leader failover
- Lock timeout

A retry must consider:

- Was the transaction committed despite a lost response?
- Are external side effects repeatable?
- Is there an idempotency key?
- Is the retry under a bounded deadline?
- Will synchronized retries create overload?

Use bounded attempts, backoff, jitter, and idempotent business identifiers.

## 16. Unknown Commit Outcome

Suppose:

1. Database commits.
2. Network drops the commit response.
3. Client receives a timeout.

The client cannot assume rollback. Retrying a new logical transaction can duplicate effects.

Solutions:

- Assign a unique business operation ID.
- Store it under a unique constraint in the same transaction.
- Query operation status after uncertainty.
- Return the existing result for duplicate IDs.

This is why transport reliability alone cannot guarantee exactly-once business behavior.

## 17. Idempotency Inside a Transaction

Example payment request:

```sql
BEGIN;

INSERT INTO payment_requests (tenant_id, idempotency_key, status)
VALUES (?, ?, 'PROCESSING')
ON CONFLICT (tenant_id, idempotency_key) DO NOTHING;

-- Continue only if this transaction created the request.

COMMIT;
```

The operation record and local business state should be coordinated atomically enough that concurrent duplicates cannot both proceed.

The exact SQL differs by database, but a unique constraint is stronger than application-only check-then-insert.

## 18. Optimistic Concurrency Control

Assume conflicts are uncommon. Read a version and condition the update:

```sql
UPDATE documents
SET body = ?, version = version + 1
WHERE id = ? AND version = ?;
```

If zero rows change, another writer updated first.

Advantages:

- No long-held application lock
- Good when conflicts are rare

Disadvantages:

- Work may be repeated after conflict.
- High contention creates retry storms.
- Merge behavior may be needed.

## 19. Pessimistic Concurrency Control

Lock data before making a decision:

```sql
SELECT available
FROM inventory
WHERE product_id = 100
FOR UPDATE;
```

Advantages:

- Prevents conflicting writers while lock is held
- Useful when conflicts are likely and transaction is short

Disadvantages:

- Blocking and deadlocks
- Reduced concurrency
- Dangerous across user interaction or remote calls

Prefer an atomic conditional update when it expresses the invariant directly.

## 20. Transactions and External APIs

A database transaction cannot normally roll back an email, card charge, or HTTP call.

Bad pattern:

```text
Begin DB transaction
Call payment provider for 10 seconds
Write result
Commit
```

Problems:

- Long locks
- Provider may succeed while database commit fails.
- Retry can duplicate the charge.

Use a durable workflow:

1. Commit local intent and outbox record.
2. Worker calls provider with idempotency key.
3. Record outcome in a new transaction.
4. Reconcile uncertain states.

## 21. Transactional Outbox

Problem:

```text
Commit order in database
Publish OrderCreated event
```

If the process crashes between steps, the order exists but no event is published.

Outbox solution:

```mermaid
flowchart LR
    A["Application transaction"] --> D[("Order + outbox row")]
    D --> P["Outbox publisher"]
    P --> B["Message broker"]
```

Write domain state and outbox record in one local transaction. A publisher reads unsent rows and publishes them. Consumers must deduplicate because publication can repeat.

## 22. Distributed Transactions

A distributed transaction coordinates changes across separate resource managers.

### Two-phase commit concept

1. Prepare: participants promise they can commit.
2. Commit/abort: coordinator decides outcome.

Advantages:

- Strong atomic commit across participants

Costs:

- Coordination latency
- Locks/resources held during uncertainty
- Coordinator and participant recovery complexity
- Reduced availability during failures
- Limited support across heterogeneous services

Use only when the business guarantee truly requires it and infrastructure supports it.

## 23. Saga-Style Workflow

A saga divides a long business operation into local transactions with compensating actions.

Example:

```text
Create order
Reserve inventory
Authorize payment
Arrange shipment
```

If payment fails, release inventory and cancel the order.

A saga provides eventual business completion, not ACID rollback across all services. Compensation may fail and may not perfectly undo external effects. Durable state, idempotency, retries, and manual repair are required.

## 24. Transaction Scope in NoSQL

NoSQL systems may provide atomicity for:

- One key
- One document
- One partition
- Multiple documents
- Multiple partitions at extra coordination cost

Model related invariant data into the native atomic boundary where reasonable.

Example: one cart document can atomically update items and cart version, but an unbounded cart must still be prevented.

## 25. Long-Running Transactions

Long transactions cause:

- Extended lock waits
- MVCC version retention
- Larger undo/log usage
- Replica lag
- Increased deadlock chance
- Difficult failover and rollback

Avoid:

- Network calls inside transactions
- Waiting for user input
- Processing millions of rows in one transaction
- Holding transactions open while serializing responses

Process large migrations in bounded idempotent batches with checkpoints.

## 26. Transaction Timeouts

Useful limits include:

- Lock wait timeout
- Statement timeout
- Idle-in-transaction timeout
- Overall application deadline

Timeouts protect shared resources. A transaction cancelled by the client may continue briefly until the server observes cancellation, so capacity and idempotency remain important.

## 27. Real-World Example: Inventory Reservation

Requirement: never reserve below zero.

```sql
BEGIN;

UPDATE inventory
SET available = available - :quantity,
    reserved = reserved + :quantity
WHERE product_id = :product_id
  AND available >= :quantity;

-- Verify exactly one row changed.

INSERT INTO reservations (
    reservation_id,
    order_id,
    product_id,
    quantity,
    status
) VALUES (...);

COMMIT;
```

The update and reservation record share a transaction. `reservation_id` or `order_id + product_id` has an appropriate uniqueness rule for idempotency.

Product descriptions may be cached, but authoritative reservation remains in the transactional store.

## 28. Monitoring Transactions

Monitor:

- Transaction duration percentiles
- Commits and rollbacks
- Deadlocks
- Serialization failures
- Lock wait time
- Long-running and idle transactions
- Log/undo growth
- Rows touched per transaction
- Commit latency
- Replica lag caused by large writes
- Retry rate

One high average may hide a few transactions holding resources for minutes. Track distributions and top offenders.

## 29. Advantages

- Atomic multi-step local changes
- Shared invariant enforcement
- Controlled concurrent visibility
- Crash recovery
- Simplified application reasoning within one datastore
- Foundation for idempotent operation records and outbox

## 30. Disadvantages and New Problems

- Locks, contention, and deadlocks
- Coordination and log cost
- Long transactions reduce concurrency
- Distributed transaction cost grows quickly
- Retrying after uncertain commit needs idempotency
- External side effects cannot be rolled back automatically
- Strong isolation can abort more work

## 31. Design Guidelines

- Define transactions around business invariants.
- Prefer one conditional statement when sufficient.
- Keep transactions short and database-local.
- Never wait for users or slow remote APIs inside a transaction.
- Enforce uniqueness with database constraints.
- Expect deadlock and serialization retries.
- Use business operation IDs for unknown outcomes.
- Use outbox for database-plus-message publication.
- Use durable workflows and compensation across services.
- Batch large updates with checkpoints.
- Monitor transaction duration, locks, retries, and log pressure.
- Test crash and failover behavior, not only success paths.

## 32. Common Misconceptions

### "A transaction always means serializable isolation"

Isolation level is configurable and engine-specific. A transaction may permit several anomalies.

### "Rollback is immediate"

Large changes can require significant undo or cleanup.

### "A database transaction can include an HTTP API safely"

The database cannot roll back the remote side effect. Use an idempotent durable workflow.

### "A timeout means the transaction rolled back"

The commit may have succeeded while the response was lost. Query by operation ID.

### "Deadlocks indicate broken database software"

They naturally arise from concurrent lock ordering. The database resolves them by aborting a participant; applications retry.

### "Exactly once is provided by the transaction alone"

A local transaction plus unique operation identity can make local effects idempotent. End-to-end retries and external systems still require coordination.

## 33. Interview-Ready Summary

A transaction groups database changes into one logical unit with commit or rollback. Databases implement transactions using logs, locks, MVCC, and recovery. Correct design chooses a small boundary around a business invariant, uses conditional updates and constraints, handles deadlocks and serialization retries, and treats lost commit responses as unknown outcomes. Transactions do not automatically cover external APIs or independent services; use outbox, idempotency, durable workflows, compensation, and reconciliation for those boundaries.

## 34. Popular Interview Questions

### 1. What is a database transaction?

Expected answer: A group of operations treated as one logical unit with commit/rollback and guarantees according to ACID, isolation level, and durability configuration.

### 2. What is autocommit?

Expected answer: Each statement runs as its own implicit transaction unless an explicit multi-statement transaction is opened.

### 3. How does a database recover committed data after a crash?

Expected answer: Commonly through a write-ahead/transaction log that can redo committed changes and discard or undo incomplete work.

### 4. What is a deadlock?

Expected answer: Transactions wait in a dependency cycle. The database aborts one; applications use consistent lock order, short transactions, and safe retries.

### 5. Optimistic vs pessimistic concurrency?

Expected answer: Optimistic detects version conflict at write/commit; pessimistic locks before conflict. Choose based on conflict frequency and transaction duration.

### 6. Why are long transactions harmful?

Expected answer: They hold locks or snapshots, delay cleanup, grow logs, increase contention/deadlocks, and make rollback and failover harder.

### 7. What happens if the client times out during COMMIT?

Expected answer: Outcome is unknown. Use a unique operation ID and query status or retry idempotently rather than assuming rollback.

### 8. How do you prevent overselling inventory?

Expected answer: Use an atomic conditional decrement or lock/transaction with an invariant, then record an idempotent reservation in the same transaction.

### 9. Why not call a payment API inside a database transaction?

Expected answer: The remote side effect cannot be rolled back, the call holds database resources, and partial success creates uncertainty. Use intent, idempotency, and durable workflow.

### 10. What is the transactional outbox pattern?

Expected answer: Store domain changes and an event/outbox row in one local transaction, then publish asynchronously with consumer deduplication.

### 11. What is two-phase commit?

Expected answer: Participants prepare, then a coordinator decides commit/abort. It provides atomic coordination but adds latency, blocking, and recovery complexity.

### 12. What is a saga?

Expected answer: A sequence of local transactions with compensating actions for failure, providing eventual business completion rather than one global rollback.

### 13. How should transaction retries be implemented?

Expected answer: Retry selected aborts with bounded attempts, backoff/jitter, total deadline, and idempotent business identity; do not repeat external effects blindly.

### 14. What is a savepoint?

Expected answer: A marker allowing rollback to an intermediate point within a transaction; it is not an independently committed transaction.

### 15. What transaction metrics matter?

Expected answer: Duration, commits/rollbacks, lock waits, deadlocks, serialization failures, log/undo growth, rows touched, commit latency, and retries.
