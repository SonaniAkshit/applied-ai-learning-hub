# 27. ACID Properties and Transactions

**Module 04 — Production Database Engineering**

## 1. What is a Transaction?

A transaction is a sequence of database operations treated as a single logical unit of work.

### AI Engineering Example

Suppose a user generates an LLM response that consumes 500 tokens.

```text
Start Transaction
        ↓
Deduct 500 tokens
        ↓
Save usage history
        ↓
Record billing information
        ↓
Success → COMMIT
Failure → ROLLBACK
```

A transaction ensures that related database changes are applied together or discarded together.

---

# 2. ACID Properties

ACID represents four properties that ensure reliable database transactions.

| Property | Meaning | Purpose |
|---|---|---|
| A — Atomicity | All or nothing | Prevent partial updates |
| C — Consistency | Maintain valid database state | Preserve integrity |
| I — Isolation | Control concurrent transactions | Prevent concurrency problems |
| D — Durability | Preserve committed changes | Protect against failures |

---

# 3. Practice Dataset

```sql
CREATE SCHEMA IF NOT EXISTS transactions_lab;
```

### User Accounts

```sql
CREATE TABLE transactions_lab.accounts (

    user_id INT PRIMARY KEY,

    username TEXT NOT NULL,

    token_balance BIGINT NOT NULL
        CHECK (token_balance >= 0)
);
```

```sql
INSERT INTO transactions_lab.accounts
VALUES
    (101, 'Akshit', 10000),
    (102, 'Rahul', 5000),
    (103, 'Priya', 2000);
```

### Token Transaction History

```sql
CREATE TABLE transactions_lab.token_history (

    transaction_id BIGINT
        GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    user_id INT NOT NULL
        REFERENCES transactions_lab.accounts(user_id),

    tokens_used INT NOT NULL
        CHECK (tokens_used > 0),

    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Initial Data

| User ID | Username | Token Balance |
|---:|---|---:|
| 101 | Akshit | 10000 |
| 102 | Rahul | 5000 |
| 103 | Priya | 2000 |

---

# 4. Atomicity

Atomicity ensures that either all operations within a transaction succeed or none of their changes are committed.

### Example

```sql
BEGIN;

UPDATE transactions_lab.accounts
SET token_balance = token_balance - 500
WHERE user_id = 101;

INSERT INTO transactions_lab.token_history
    (user_id, tokens_used)
VALUES
    (101, 500);

COMMIT;
```

### Expected Result

| Username | Previous Balance | New Balance |
|---|---:|---:|
| Akshit | 10000 | 9500 |

Both the token deduction and usage history are saved.

## Simulating a Failure

Execute these statements sequentially.

```sql
BEGIN;

UPDATE transactions_lab.accounts
SET token_balance = token_balance - 1000
WHERE user_id = 101;
```

```sql
INSERT INTO transactions_lab.token_history
    (user_id, tokens_used)
VALUES
    (101, -1000);
```

The INSERT fails because negative token usage violates the CHECK constraint.

```sql
ROLLBACK;
```

### Verify Balance

```sql
SELECT token_balance
FROM transactions_lab.accounts
WHERE user_id = 101;
```

```text
9500
```

The unsuccessful transaction did not permanently deduct another 1,000 tokens.

---

# 5. Consistency

Consistency ensures that transactions preserve defined database integrity rules and business requirements.

### Example Rules

- Token balance cannot be negative.
- Email addresses must be unique.
- Confidence scores must remain between 0 and 1.
- API requests must reference valid users.
- Token usage must be positive.

```sql
CHECK (token_balance >= 0)
```

### Invalid Operation

```sql
UPDATE transactions_lab.accounts
SET token_balance = -500
WHERE user_id = 102;
```

```text
ERROR: violates check constraint
```

PostgreSQL rejects the invalid update.

**Important:** ACID consistency does not automatically enforce every business rule. Developers must implement appropriate constraints and transaction logic.

---

# 6. Isolation

Isolation controls how concurrent transactions interact with each other.

### Example

A user has 1,000 available tokens. Two API requests simultaneously attempt to consume 700 tokens each.

```text
Initial Balance = 1000

Request A → Deduct 700
Request B → Deduct 700

Required outcome:
One successful deduction
Final balance = 300
```

## Safe Conditional Update

```sql
UPDATE transactions_lab.accounts

SET token_balance = token_balance - 700

WHERE user_id = 103
  AND token_balance >= 700

RETURNING token_balance;
```

PostgreSQL's default Read Committed isolation level rechecks the WHERE condition against the updated row when a concurrent modifying transaction commits. [postgresql.org](https://www.postgresql.org/docs/current/transaction-iso.html?utm_source=chatgpt.com)

### PostgreSQL Isolation Levels

| Isolation Level | Description |
|---|---|
| Read Uncommitted | Behaves like Read Committed in PostgreSQL |
| Read Committed | Default PostgreSQL isolation level |
| Repeatable Read | Maintains a consistent transaction snapshot |
| Serializable | Ensures successful transactions have an equivalent serial execution |

We'll cover isolation levels, locking and deadlocks in Topic 28.

---

# 7. Durability

Durability ensures that successfully committed changes survive database crashes and restarts under normal durability settings.

PostgreSQL uses **Write-Ahead Logging (WAL)** for crash recovery.

### Simplified WAL Workflow

```text
Database Transaction
        ↓
Generate WAL Records
        ↓
Persist Required WAL
        ↓
Confirm COMMIT
        ↓
Data Pages Written to Storage
```

If PostgreSQL crashes before modified data pages have been written, it can use WAL records during recovery.

### Important Concepts

| Concept | Purpose |
|---|---|
| WAL | Record database changes for recovery |
| Checkpoint | Establish a recovery checkpoint |
| Crash recovery | Restore database consistency after failure |
| Backup | Recover from data loss or corruption |
| Replication | Maintain copies of database changes |

**Important:** Durability does not replace backups. Accidentally committed deletions can also be durable.

---

# 8. Transaction Control Commands

| Command | Purpose |
|---|---|
| `BEGIN` | Start transaction |
| `START TRANSACTION` | Alternative to BEGIN |
| `COMMIT` | Save changes |
| `ROLLBACK` | Discard uncommitted changes |
| `SAVEPOINT` | Create recovery point |
| `ROLLBACK TO` | Undo changes after a savepoint |
| `RELEASE SAVEPOINT` | Remove a savepoint |

---

# 9. COMMIT

Permanently saves transaction changes.

```sql
BEGIN;

UPDATE transactions_lab.accounts

SET token_balance = token_balance + 1000

WHERE user_id = 102;

COMMIT;
```

Rahul's balance becomes 6,000 tokens, assuming the original balance was 5,000.

---

# 10. ROLLBACK

Discards uncommitted changes.

```sql
BEGIN;

UPDATE transactions_lab.accounts

SET token_balance = 0

WHERE user_id = 102;

ROLLBACK;
```

The original balance remains unchanged.

### COMMIT vs ROLLBACK

| COMMIT | ROLLBACK |
|---|---|
| Saves transaction changes | Discards transaction changes |
| Ends transaction | Ends transaction |
| Makes changes available to subsequent snapshots | Restores previous transactional state |

A normal ROLLBACK cannot undo a previously committed transaction.

---

# 11. SAVEPOINT

Creates an intermediate recovery point within a transaction.

```sql
BEGIN;

UPDATE transactions_lab.accounts
SET token_balance = token_balance + 500
WHERE user_id = 101;

SAVEPOINT first_update;

UPDATE transactions_lab.accounts
SET token_balance = token_balance - 2000
WHERE user_id = 102;

ROLLBACK TO SAVEPOINT first_update;

COMMIT;
```

### Execution Flow

```text
BEGIN
  ↓
Add 500 tokens to Akshit
  ↓
SAVEPOINT
  ↓
Deduct 2000 tokens from Rahul
  ↓
ROLLBACK TO SAVEPOINT
  ↓
COMMIT
```

### Result

| Operation | Status |
|---|---|
| Akshit receives 500 tokens | Saved |
| Rahul loses 2,000 tokens | Discarded |

Savepoints enable partial rollback without discarding earlier transaction changes. [postgresql.org](https://www.postgresql.org/docs/current/tutorial-transactions.html?utm_source=chatgpt.com)

---

# 12. Autocommit

When autocommit is enabled, successful statements outside explicit transaction blocks are committed individually.

### Without Explicit Transaction

```sql
UPDATE transactions_lab.accounts
SET token_balance = token_balance - 500
WHERE user_id = 101;
```

The update can be committed immediately.

### With Explicit Transaction

```sql
BEGIN;

UPDATE transactions_lab.accounts
SET token_balance = token_balance - 500
WHERE user_id = 101;

ROLLBACK;
```

### Comparison

| Autocommit | Explicit Transaction |
|---|---|
| Individual statements committed separately | Multiple statements grouped together |
| Convenient for independent operations | Suitable for dependent operations |
| Limited rollback opportunity | Explicit rollback control |

---

# 13. Transaction Failure Handling

When a statement fails inside an explicit PostgreSQL transaction, the transaction normally enters an aborted state.

```sql
BEGIN;

SELECT 10 / 0;
```

```text
ERROR: division by zero
```

Executing another query may produce:

```text
ERROR: current transaction is aborted,
commands ignored until end of transaction block
```

### Solution

```sql
ROLLBACK;
```

Alternatively, recover using a previously created savepoint.

```sql
BEGIN;

SAVEPOINT safe_point;

SELECT 10 / 0;
```

After the error, execute:

```sql
ROLLBACK TO SAVEPOINT safe_point;

SELECT 10 / 2;

COMMIT;
```

---

# 14. Transaction States

```text
BEGIN
  ↓
ACTIVE
  ├── Success → COMMITTED
  └── Error   → FAILED
                   ↓
                ROLLBACK
                   ↓
                ABORTED
```

### Check Current Isolation Level

```sql
SHOW transaction_isolation;
```

Typical output:

```text
read committed
```

### Start a Read-Only Transaction

```sql
BEGIN TRANSACTION READ ONLY;

SELECT *
FROM transactions_lab.accounts;

COMMIT;
```

Useful for reporting operations that should not modify persistent application data.

---

# 15. Production AI Practical — Safe Token Billing

## Business Requirements

- Validate available token balance.
- Deduct tokens only when sufficient balance exists.
- Record successful deductions.
- Prevent negative balances.
- Prevent partial database updates.

## Implementation Using a Data-Modifying CTE

```sql
BEGIN;

WITH deducted AS (

    UPDATE transactions_lab.accounts

    SET token_balance = token_balance - 500

    WHERE user_id = 101
      AND token_balance >= 500

    RETURNING user_id
)

INSERT INTO transactions_lab.token_history (
    user_id,
    tokens_used
)

SELECT
    user_id,
    500

FROM deducted

RETURNING transaction_id, user_id, tokens_used;

COMMIT;
```

### How It Works

```text
Check Balance
      ↓
Sufficient Tokens?
    ├── Yes → Deduct Tokens
    │             ↓
    │       Insert History
    │             ↓
    │          COMMIT
    │
    └── No → Zero Records Modified
```

If the balance is insufficient, the UPDATE returns zero rows and no usage record is created.

The application must check the returned row count before reporting success.

### Verify Transaction History

```sql
SELECT
    a.username,
    a.token_balance,
    h.tokens_used,
    h.created_at

FROM transactions_lab.accounts AS a

JOIN transactions_lab.token_history AS h
    ON a.user_id = h.user_id

ORDER BY h.transaction_id DESC;
```

---

# 16. Idempotency in AI Billing

Idempotency means repeating the same logical request should not produce unintended duplicate effects.

### Problem

```text
User sends API request
        ↓
500 tokens deducted
        ↓
Network timeout
        ↓
Client retries request
        ↓
Another 500 tokens deducted
```

### Database-Level Protection

```sql
ALTER TABLE transactions_lab.token_history

ADD COLUMN request_id UUID;

ALTER TABLE transactions_lab.token_history

ADD CONSTRAINT uq_token_request
UNIQUE (request_id);
```

For production, require a stable, non-NULL request identifier for every new charge, backfill existing records appropriately and enforce `NOT NULL`.

The application must reuse the original request ID during retries and implement duplicate detection within the billing transaction.

**Important:** A UNIQUE constraint alone does not prevent duplicate deductions if the balance is updated independently of the protected transaction.

---

# 17. ACID in AI Applications

| Application Operation | ACID Property | Benefit |
|---|---|---|
| Token deduction and billing history | Atomicity | Prevent partial billing |
| Confidence score validation | Consistency | Prevent invalid results |
| Concurrent API requests | Isolation | Prevent overspending |
| Saving completed transactions | Durability | Survive database crashes |
| Document and chunk insertion | Atomicity | Prevent incomplete database updates |
| User-model relationships | Consistency | Prevent orphan records |

### External API Limitation

A PostgreSQL transaction cannot automatically roll back an external LLM API call.

Avoid keeping a database transaction open while waiting for a slow external model.

A practical design is:

```text
Validate Request
       ↓
Reserve Credits → COMMIT
       ↓
Call External LLM
       ↓
Record Outcome
       ↓
Finalize or Release Reservation
       ↓
COMMIT
```

Use idempotency, request tracking and reconciliation to recover from interrupted operations.

---

# 18. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| Forgetting COMMIT or ROLLBACK | Close transactions explicitly |
| Updating related records independently | Use a transaction |
| Assuming an UPDATE always modifies a row | Check RETURNING or affected rows |
| Ignoring concurrent requests | Use conditional updates and appropriate locking |
| Retrying billing operations blindly | Use idempotency keys |
| Keeping transactions open during LLM calls | Use short database transactions |
| Assuming COMMIT can be rolled back | Verify changes before committing |
| Assuming WAL replaces backups | Maintain independent backups |
| Ignoring aborted transaction state | Roll back before continuing |

---

# 19. Practice Problems

## 🟢 Beginner

1. Start a transaction and insert a new user.
2. Update a user's token balance and commit.
3. Update a user's balance and roll back.
4. Delete a user inside a transaction and restore using rollback.
5. Create a savepoint and reverse subsequent changes.
6. Simulate a CHECK constraint violation.
7. Check the current transaction isolation level.
8. Create a read-only transaction.

## 🟡 Intermediate

### Problem 9. Token Transfer System

Transfer 1,000 tokens from Akshit to Rahul.

Requirements:

- Verify both accounts exist.
- Verify sufficient sender balance.
- Prevent negative balances.
- Update both accounts atomically.
- Ensure the combined balance remains unchanged.

### Problem 10. Subscription Purchase

Create two tables:

```text
subscriptions
payment_history
```

Implement a transaction that:

- Records a successful payment.
- Activates a subscription.
- Adds allocated tokens.
- Rolls back all database changes if any operation fails.

### Problem 11. Partial Rollback

Execute the following sequence:

- Add 1,000 tokens to User A.
- Create savepoint A.
- Add 2,000 tokens to User B.
- Create savepoint B.
- Add 3,000 tokens to User C.
- Roll back to savepoint B.
- Commit the transaction.
- Verify final balances.

### Problem 12. Concurrent Deduction

Open two independent pgAdmin Query Tool sessions.

Set a user's balance to 1,000 tokens.

Both sessions should attempt to deduct 700 tokens using conditional updates.

Investigate:

- Which transaction waits?
- Which transaction succeeds?
- What happens if the first transaction rolls back?
- What is the final balance after both attempts?

---

## 🔴 Advanced

### Problem 13. Idempotent AI Billing System

Create a billing system containing:

```text
request_id
user_id
model_name
tokens_consumed
cost_usd
status
created_at
```

Requirements:

- Prevent duplicate request IDs.
- Deduct credits exactly once per successful logical charge.
- Handle insufficient balance.
- Record successful billing transactions.
- Handle concurrent duplicate requests.
- Verify that retries do not change the balance again.

### Problem 14. Atomic RAG Document Ingestion

Create the following tables:

```text
documents
document_chunks
embedding_jobs
```

Implement a single database transaction that:

1. Inserts document metadata.
2. Inserts document chunks.
3. Creates pending embedding jobs.
4. Rolls back everything when chunk insertion fails.
5. Commits when all database operations succeed.

Process actual embedding generation outside this transaction.

### Problem 15. Transaction Integrity Testing

Simulate these failures:

- Duplicate primary key.
- Missing foreign key reference.
- Negative balance.
- Invalid token usage.
- Division by zero.
- Insufficient credits.
- Duplicate billing request.

Verify that each failed transaction preserves the expected database state.

---

# 20. Interview Questions

1. What is a database transaction?
2. Explain ACID properties with a real-world example.
3. What is the difference between atomicity and consistency?
4. What is the difference between COMMIT and ROLLBACK?
5. What is a savepoint?
6. Can a committed transaction be rolled back?
7. What is autocommit?
8. What happens when a query fails inside a transaction?
9. What is PostgreSQL's default isolation level?
10. How does PostgreSQL maintain durability?
11. What is Write-Ahead Logging?
12. What is an idempotency key?
13. How would you prevent concurrent token overspending?
14. How would you prevent duplicate AI billing?
15. Can a PostgreSQL transaction roll back an external API request?
16. Why should database transactions remain short?

**Notes:** `27-acid-properties-transactions.md`

**Practice:** `27-transactions-practice.sql`

**Mini-project:** `27-transactional-ai-billing.sql`

## Study Priority

| Topic | Priority |
|---|---|
| ACID properties | Very High |
| BEGIN, COMMIT, ROLLBACK | Very High |
| Transaction failure handling | Very High |
| Concurrent updates | Very High |
| Idempotency | Very High |
| Transactional AI billing | Very High |
| Savepoints | High |
| Autocommit | High |
| WAL fundamentals | High |
| WAL internals | Low for now |

**Key takeaway:** Production AI engineering requires reliable database operations alongside model integration. Master transactions, concurrency and idempotency to prevent duplicate billing, corrupted records and inconsistent application state.