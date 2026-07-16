# ACID Properties

## 1. What ACID Means

ACID describes four desirable properties of database transactions:

- **Atomicity**
- **Consistency**
- **Isolation**
- **Durability**

ACID helps applications reason about failures and concurrency. It is not one switch that makes every business workflow correct. Each property depends on transaction boundaries, isolation level, constraints, storage configuration, replication, and application logic.

## 2. Why ACID Exists

Databases operate under:

- Process crashes
- Machine failures
- Concurrent users
- Partial updates
- Network timeouts
- Disk and memory boundaries
- Software bugs

Without clear guarantees, an application cannot know whether related changes happened, what concurrent transactions observed, or whether acknowledged data will survive.

ACID defines a framework for those questions.

## 3. Atomicity

Atomicity means a transaction's changes take effect as one unit: all commit or none become committed.

Bank transfer:

```text
Debit A
Credit B
```

Atomicity prevents only the debit from becoming committed.

It does not mean:

- The transaction is instantaneous.
- Other transactions cannot run concurrently.
- External APIs are rolled back.
- A batch is physically written in one operation.

The database can perform many internal steps while presenting all-or-nothing commit semantics.

## 4. How Atomicity Is Implemented

Common mechanisms:

- Transaction log
- Undo records
- MVCC visibility rules
- Commit marker
- Recovery process

Before commit, changes are tentative. At commit, the database records the transaction outcome. After crash, recovery distinguishes committed work from incomplete work.

Large rollback may take time even though uncommitted changes remain invisible to other transactions.

## 5. Atomicity Boundary

Atomicity applies only inside the transaction and resource scope.

```text
One SQL database transaction -> covered
Database write + email send -> not one atomic resource
Two independent microservice databases -> not automatically atomic
```

For cross-system workflows use:

- Transactional outbox
- Idempotent commands
- Sagas and compensation
- Reconciliation
- Two-phase commit only when justified and supported

## 6. Consistency

ACID consistency means a successful transaction moves the database from one valid state to another, preserving declared and application-maintained invariants.

Examples:

- Primary keys remain unique.
- Foreign keys reference existing rows.
- Quantity is non-negative.
- Account transfer preserves total value.
- Order status follows valid transitions.

The database enforces constraints it knows. The application must encode broader business rules correctly.

## 7. ACID Consistency vs CAP Consistency

These are different meanings:

- **ACID consistency:** transaction preserves invariants and valid state.
- **CAP consistency:** distributed operations behave like one current copy, often discussed as linearizability during partitions.

A database can preserve local constraints while replicas temporarily return stale data. Do not use the two meanings interchangeably.

## 8. Consistency Is Shared Responsibility

Database mechanisms:

- Types
- `NOT NULL`
- Unique constraints
- Foreign keys
- Check constraints
- Transactions
- Triggers where appropriate

Application mechanisms:

- State-transition validation
- Authorization
- Cross-service workflow rules
- Idempotency
- External reconciliation

If an application transaction sets an account balance to a wrong but type-valid value, ACID does not know the business calculation was incorrect.

## 9. Isolation

Isolation defines how concurrent transactions interact and what intermediate or concurrent state they can observe.

The strongest conceptual result is serializability: concurrent transactions behave as though executed one at a time in some valid order.

Weaker levels improve concurrency but allow anomalies such as:

- Non-repeatable reads
- Phantoms
- Lost updates under certain patterns
- Write skew under snapshot isolation

Isolation is not simply "transactions cannot see each other." It is a precise concurrency guarantee.

## 10. How Isolation Is Implemented

Mechanisms include:

- Shared/exclusive locks
- Range or predicate locks
- MVCC snapshots
- Serializable validation
- Timestamp ordering

Trade-off:

- Stronger isolation simplifies correctness.
- It may increase blocking, retries, and coordination.
- Weaker isolation improves concurrency but moves anomaly prevention to application design.

Choose the weakest level that still preserves the actual invariant, but only after understanding the anomalies.

## 11. Durability

Durability means that once a transaction is successfully committed, its effects survive failures covered by the database's durability contract.

Durability may depend on:

- Log flush policy
- Storage persistence
- Replication acknowledgement
- Failure domain
- Backup/recovery design

"Committed" must be interpreted according to configuration. Some systems allow reduced durability for lower latency.

## 12. How Durability Is Implemented

Common flow:

```mermaid
sequenceDiagram
    participant A as Application
    participant D as Database
    participant L as Durable transaction log
    participant R as Replica if required

    A->>D: COMMIT
    D->>L: Persist log record
    opt Synchronous replica policy
        D->>R: Replicate required record
        R-->>D: Acknowledge
    end
    D-->>A: Commit successful
```

Data pages may be written later because the durable log can reconstruct committed changes.

## 13. Durability Scope

Ask what failures are covered:

- Process crash?
- Operating-system crash?
- Machine loss?
- Storage-device loss?
- Availability-zone loss?
- Regional disaster?
- Operator deletion?

Local WAL can survive a process crash but not destruction of the machine and disk. Synchronous cross-zone replication can survive more failures but adds latency and still does not replace backups.

## 14. Group Commit

Persisting each transaction separately can be expensive. A database can batch log flushes for several transactions.

```text
Transactions A, B, C wait briefly
One durable flush commits their log records
```

Benefits:

- Higher commit throughput

Trade-off:

- Small batching delay

Group commit demonstrates that durability can be optimized without weakening semantics.

## 15. ACID Through a Transfer Example

Transfer 500 from A to B.

### Atomicity

Debit and credit commit together.

### Consistency

Balances obey constraints and total transferred value is preserved.

### Isolation

Concurrent withdrawals do not both spend the same funds under the chosen correct concurrency strategy.

### Durability

After commit acknowledgement, the transfer survives covered failures.

All four are required for the intended guarantee.

## 16. ACID Does Not Mean No Concurrency

Databases process many transactions concurrently using locks or versions. Isolation ensures the outcome respects a defined model.

Serial execution is one implementation possibility but not usually the goal. A database aims for concurrent execution equivalent to or safely weaker than a serial model according to configuration.

## 17. ACID Does Not Mean One Machine

Distributed SQL databases can provide ACID transactions across replicas or partitions using:

- Consensus for replication
- Distributed timestamp/order mechanisms
- Two-phase commit across participants
- Synchronized transaction records

Costs:

- Network coordination
- Higher write latency
- More aborts under contention
- Reduced availability in some partition scenarios
- Complex operations

ACID is possible in distributed systems, but distance and coordination make it more expensive.

## 18. ACID and Replication

Replication raises durability and consistency questions:

- Is commit acknowledged after local disk only?
- Must one or more replicas acknowledge?
- Can a failover lose recent acknowledged writes?
- Can a replica serve stale reads?
- How is a new leader selected?

A primary can provide ACID locally while asynchronous replicas lag. Reading a replica immediately after commit may not show the write.

ACID transaction semantics and replica-read semantics must both be stated.

## 19. ACID and Backups

Durability does not protect against every event:

- Accidental deletion commits successfully.
- A bug writes incorrect values.
- Corruption replicates.
- Credentials are compromised.
- Retention needs historical state.

Backups and point-in-time recovery provide historical recovery. They are complementary to transaction durability and replication.

## 20. ACID vs BASE

| Concern | ACID-oriented transaction | BASE-oriented distributed model |
|---|---|---|
| Main focus | Strong transactional correctness | Availability and convergence across distributed copies |
| State visibility | Defined isolation | May expose temporary divergence |
| Update unit | Transaction boundary | Often aggregate/event and asynchronous propagation |
| Failure response | Abort/block/retry to preserve guarantee | Continue where possible and reconcile |
| Application burden | Database handles more coordination | Application handles conflicts, idempotency, repair |

They are not strict opposites. A system can use ACID transactions inside each service and BASE-style asynchronous propagation between services.

## 21. ACID in NoSQL

NoSQL databases may provide ACID guarantees at different scopes:

- Single key
- Single document
- Single partition
- Multiple records or partitions

Example:

```text
One order document update -> atomic
Order document + global inventory partition -> may need distributed coordination
```

Ask for scope, isolation, failure durability, and replica consistency rather than assuming based on SQL/NoSQL label.

## 22. Performance Trade-Offs

Atomicity costs logging and coordination.

Consistency constraints cost validation and sometimes locking.

Isolation costs locks, versions, aborts, or validation.

Durability costs persistent writes and possibly replica acknowledgements.

Optimizations include:

- Group commit
- Short transactions
- Partition-local transactions
- Efficient constraints and indexes
- Batching with bounded size
- Optimistic concurrency when conflicts are rare

Do not weaken guarantees until the business impact is understood and measured.

## 23. Real-World Example: Order and Outbox

```sql
BEGIN;

INSERT INTO orders (id, customer_id, status)
VALUES ('847', '42', 'CREATED');

INSERT INTO outbox (event_id, event_type, aggregate_id, payload)
VALUES ('evt-1001', 'OrderCreated', '847', '{...}');

COMMIT;
```

ACID provides:

- Order and event record commit together.
- Constraints protect IDs and references.
- Concurrent duplicates can be rejected.
- Commit survives according to durability configuration.

Publishing to the broker occurs later. Consumer deduplication handles repeated publication.

## 24. Weakening Durability Deliberately

Some workloads can accept recent loss for lower latency or higher throughput:

- Rebuildable cache
- High-volume disposable telemetry
- Approximate counters

Critical data generally cannot:

- Financial ledger
- Confirmed order

- Authentication recovery secret
- Legal audit record

If durability is weakened, document the exact loss window and recovery behavior. Never let a default configuration make that decision accidentally.

## 25. Testing ACID Guarantees

Test more than successful SQL:

- Crash before commit
- Crash after log persistence but before response
- Concurrent conflicting updates
- Deadlock and serialization retry
- Replica failover after acknowledgement
- Disk-full condition
- Network partition
- Constraint violations
- Restore from backup

Verify externally visible business outcomes, not only internal transaction status.

## 26. Monitoring

- Commit and rollback rate
- Commit latency
- Log flush latency
- Lock waits and deadlocks
- Serialization failures
- Constraint violations
- Long transactions
- Replica acknowledgement/lag
- Recovery time
- Storage errors
- Unknown-outcome retries

Monitor the property at its boundary: successful business operation after failure, not only database process uptime.

## 27. Advantages

- Clear reasoning about partial failure
- Strong local invariant enforcement
- Controlled concurrency
- Durable committed state
- Simpler application logic within the transaction boundary
- Safe foundation for financial and operational data

## 28. Disadvantages and New Problems

- Logging and coordination overhead
- Lock contention and aborts
- Higher distributed latency
- Reduced availability under some partitions
- Long transactions can damage performance
- Transaction boundary does not include arbitrary external effects
- Developers may assume stronger isolation or durability than configured

## 29. Design Guidelines

- Define the exact transaction boundary and invariant.
- Use database constraints for shared local rules.
- Choose isolation from anomaly requirements.
- Configure durability from acceptable data-loss scope.
- Keep transactions short.
- Handle deadlock and serialization aborts safely.
- Use idempotency for unknown outcomes.
- Do not include remote side effects as if they can roll back.
- State replica-read consistency separately.
- Keep backups and test restore.
- Test failure between every important step.

## 30. Common Misconceptions

### "ACID consistency is the same as CAP consistency"

ACID consistency concerns valid state and invariants. CAP consistency concerns a distributed single-copy view during partitions.

### "Atomicity means nobody sees concurrency"

Atomicity is all-or-nothing commit. Isolation governs concurrent visibility.

### "Durability means no data can ever be lost"

It covers failures defined by the storage and replication contract, not every disaster, deletion, or corruption.

### "ACID requires one server"

Distributed databases can provide ACID using coordination, at higher latency and complexity.

### "NoSQL databases do not support ACID"

Many do at key, document, partition, or multi-record scope.

### "ACID makes bad application logic correct"

The transaction can atomically commit an incorrect business calculation if constraints do not detect it.

## 31. Interview-Ready Summary

ACID describes transaction guarantees. Atomicity provides all-or-nothing commit; consistency preserves encoded invariants; isolation controls concurrent interaction; durability preserves committed work across defined failures. Databases implement these using logs, constraints, locks, MVCC, storage flushes, and replication. ACID applies within a transaction and resource scope, not automatically across external services. Stronger guarantees add coordination cost, so systems often use ACID locally and asynchronous, idempotent workflows between services.

## 32. Popular Interview Questions

### 1. What does ACID stand for?

Expected answer: Atomicity, consistency, isolation, and durability, with one clear sentence for each.

### 2. Explain atomicity with an example.

Expected answer: A bank transfer's debit and credit either both commit or neither commits; partial committed state is prevented.

### 3. What does ACID consistency mean?

Expected answer: A committed transaction preserves database and application invariants encoded through constraints and correct logic.

### 4. ACID consistency vs CAP consistency?

Expected answer: ACID consistency is valid-state preservation; CAP consistency is single-copy/linearizable behavior among distributed replicas during partition trade-offs.

### 5. What does isolation guarantee?

Expected answer: It defines permitted interaction and visibility among concurrent transactions, from weaker committed reads to serializable outcomes.

### 6. How is durability implemented?

Expected answer: Commonly durable transaction logging before acknowledgement, optionally with synchronous replica acknowledgement, followed by later page flush and recovery.

### 7. Does durability replace backup?

Expected answer: No. It protects committed writes under covered failures; backups recover historical state after deletion, corruption, or disaster.

### 8. Can a distributed database be ACID?

Expected answer: Yes, using consensus, distributed commit, and ordering mechanisms, with higher network latency, coordination, and availability trade-offs.

### 9. Does ACID apply to an external payment API call?

Expected answer: Not through an ordinary database transaction. Use local intent, idempotency, outbox/workflow, compensation, and reconciliation.

### 10. How can an ACID database return stale reads?

Expected answer: The primary transaction can be ACID while an asynchronously replicated read replica lags; replica consistency is a separate guarantee.

### 11. ACID vs BASE?

Expected answer: ACID emphasizes transactional correctness; BASE describes available, soft-state, eventually convergent distributed behavior. Systems often combine both at different boundaries.

### 12. What is group commit?

Expected answer: Persisting log records for several transactions in one flush to improve throughput while retaining durability semantics.

### 13. Can ACID guarantees be configured?

Expected answer: Isolation and durability/replication acknowledgement often are. State the actual level and failure scope rather than saying only "ACID."

### 14. What is the cost of stronger isolation?

Expected answer: More locking, validation, coordination, blocking, or transaction aborts, especially under contention and distribution.

### 15. How would you test transaction guarantees?

Expected answer: Inject crashes, timeouts, failovers, concurrent conflicts, disk pressure, and partitions around commit, then verify business invariants and recovery.
