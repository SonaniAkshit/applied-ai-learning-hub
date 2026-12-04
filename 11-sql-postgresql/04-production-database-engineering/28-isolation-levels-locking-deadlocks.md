# 28. Isolation Levels, Locking & Deadlocks

**Module 04 — Production Database Engineering**

## 1. Transaction Isolation

Isolation controls how concurrent transactions see each other's changes.

**Real-world example:** A user has 1,000 AI tokens. Two simultaneous API requests attempt to consume 700 tokens each. Incorrect concurrency handling could produce a negative balance.

## 2. Concurrency Problems

| Problem | Meaning |
|---|---|
| Dirty Read | Reading uncommitted data |
| Non-Repeatable Read | Reading the same row twice and getting different values |
| Phantom Read | Repeating a query and finding different matching rows |
| Lost Update | One transaction overwrites another transaction's update |
| Deadlock | Transactions wait indefinitely for each other's locks until PostgreSQL intervenes |

## 3. Isolation Levels

PostgreSQL supports four standard isolation levels.

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|---|
| Read Uncommitted | Prevented | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Prevented |
| Serializable | Prevented | Prevented | Prevented |

In PostgreSQL, Read Uncommitted behaves like Read Committed. Repeatable Read also prevents phantom reads, although serialization anomalies remain possible. [postgresql.org](https://www.postgresql.org/docs/current/transaction-iso.html?utm_source=chatgpt.com)

### Read Committed

Default isolation level. Each statement sees committed data available when that statement starts.

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

SELECT * FROM users;

COMMIT;
```

### Repeatable Read

Maintains a consistent snapshot throughout the transaction, established by its first data-access statement.

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;

SELECT * FROM users;

COMMIT;
```

### Serializable

Ensures successfully committed transactions behave as if executed sequentially.

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;

SELECT * FROM users;

COMMIT;
```

### Check Current Isolation Level

```sql
SHOW transaction_isolation;
```

## 4. Locking

Locking controls concurrent access to database resources.

| Lock | Purpose |
|---|---|
| Row-level lock | Protect specific rows |
| Table-level lock | Control access to a table |
| Shared lock | Allow compatible concurrent access |
| Exclusive lock | Prevent conflicting operations |

### SELECT FOR UPDATE

Locks selected rows against conflicting modifications until the transaction ends.

```sql
BEGIN;

SELECT *
FROM users
WHERE id = 1
FOR UPDATE;

UPDATE users
SET tokens = tokens - 100
WHERE id = 1;

COMMIT;
```

Ordinary `SELECT` queries can still read previously committed data.

### NOWAIT

Returns an error immediately if the requested row lock is unavailable.

```sql
SELECT *
FROM users
WHERE id = 1
FOR UPDATE NOWAIT;
```

### SKIP LOCKED

Skips rows that other transactions have locked.

```sql
SELECT *
FROM tasks
WHERE status = 'pending'
ORDER BY id
LIMIT 1
FOR UPDATE SKIP LOCKED;
```

**AI application:** Multiple background workers processing document embedding jobs. Claim and update the task within the same transaction.

## 5. Practical — Concurrent Token Deduction

Open two separate Query Tool tabs in pgAdmin connected to your `ai_engineering` database.

Keep auto-commit enabled and execute each step separately.

### Setup — Tab A

```sql
CREATE SCHEMA IF NOT EXISTS transactions_lab;

CREATE TABLE transactions_lab.lock_demo (
    id INT PRIMARY KEY,
    tokens INT NOT NULL CHECK (tokens >= 0)
);

INSERT INTO transactions_lab.lock_demo
VALUES (1, 1000), (2, 1000);
```

Check that both tabs have different connection IDs.

```sql
SELECT pg_backend_pid();
```

### Step 1 — Tab A

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

UPDATE transactions_lab.lock_demo
SET tokens = tokens - 700
WHERE id = 1 AND tokens >= 700
RETURNING tokens;
```

Output: `300`

Do not commit yet.

### Step 2 — Tab B

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

UPDATE transactions_lab.lock_demo
SET tokens = tokens - 700
WHERE id = 1 AND tokens >= 700
RETURNING tokens;
```

Tab B will wait.

### Step 3 — Tab A

```sql
COMMIT;
```

Tab B resumes and updates zero rows because PostgreSQL checks the condition again against the updated balance. [postgresql.org](https://www.postgresql.org/docs/current/transaction-iso.html?utm_source=chatgpt.com)

### Step 4 — Tab B

```sql
ROLLBACK;

SELECT *
FROM transactions_lab.lock_demo
WHERE id = 1;
```

**Final balance:** 300 tokens.

This atomic conditional update prevents overspending.

## 6. Deadlock

A deadlock occurs when transactions hold resources that other transactions in a circular chain need.

### Practical — Create a Deadlock

Execute the following steps in order.

**Step 1 — Tab A**

```sql
BEGIN;

SELECT * FROM transactions_lab.lock_demo
WHERE id = 1 FOR UPDATE;
```

**Step 2 — Tab B**

```sql
BEGIN;

SELECT * FROM transactions_lab.lock_demo
WHERE id = 2 FOR UPDATE;
```

**Step 3 — Tab A**

```sql
SELECT * FROM transactions_lab.lock_demo
WHERE id = 2 FOR UPDATE;
```

Tab A waits.

**Step 4 — Tab B**

```sql
SELECT * FROM transactions_lab.lock_demo
WHERE id = 1 FOR UPDATE;
```

Expected error in one tab:

```text
ERROR: deadlock detected
SQLSTATE: 40P01
```

PostgreSQL automatically detects the deadlock and aborts one transaction. [postgresql.org](https://www.postgresql.org/docs/current/explicit-locking.html?utm_source=chatgpt.com)

Run this in both tabs afterward.

```sql
ROLLBACK;
```

## 7. Deadlock Prevention

- Access rows in a consistent order.
- Keep transactions short.
- Avoid unnecessary locks.
- Avoid external API calls inside open transactions.
- Implement bounded transaction retries.

| Error Code | Meaning |
|---|---|
| `40P01` | Deadlock detected |
| `40001` | Serialization failure |

Retry the entire transaction when handling these transient failures. [postgresql.org](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html?utm_source=chatgpt.com)

## 8. AI Engineering Use Cases

| Application | Technique |
|---|---|
| AI token billing | Atomic conditional update |
| Concurrent document processing | SKIP LOCKED |
| Background AI job queue | Row-level locking |
| Consistent evaluation reports | Repeatable Read |
| Complex credit allocation | Serializable |

## 9. Practice Problems

### Easy

1. Check the default isolation level.
2. Start a Repeatable Read transaction.
3. Lock a specific row using `FOR UPDATE`.
4. Release a lock using `ROLLBACK`.

### Intermediate

5. Demonstrate a non-repeatable read using two tabs.
6. Repeat the experiment using Repeatable Read.
7. Demonstrate `NOWAIT` and `SKIP LOCKED`.
8. Simulate two concurrent AI token deductions.

### Advanced

9. Create and resolve a deadlock.
10. Build a concurrent AI task queue using `SKIP LOCKED`.
11. Implement a safe token transfer between two users.
12. Design a transaction that prevents duplicate AI job processing.

## 10. Interview Questions

- What is the default isolation level in PostgreSQL?
- What is the difference between blocking and deadlock?
- What is MVCC?
- What is the difference between NOWAIT and SKIP LOCKED?
- Why can Serializable transactions fail?
- How would you prevent concurrent users from overspending API credits?

**Notes:** `28-isolation-levels-locking-deadlocks.md`

**Practice:** `28-concurrency-practice.sql`
