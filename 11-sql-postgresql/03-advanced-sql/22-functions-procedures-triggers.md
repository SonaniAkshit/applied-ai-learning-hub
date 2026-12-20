# 22. Functions, Stored Procedures and Triggers

**Module 03 — Advanced SQL**

## 1. Quick Overview

PostgreSQL allows developers to implement reusable logic directly inside the database.

| Feature | Function | Stored Procedure | Trigger |
|---|---|---|---|
| Purpose | Calculate or retrieve results | Execute database operations | Automatically respond to events |
| Keyword | `CREATE FUNCTION` | `CREATE PROCEDURE` | `CREATE TRIGGER` |
| Execution | `SELECT` | `CALL` | Automatic |
| Return value | Declared return type | Optional output parameters | Trigger function |
| Transaction control | No | Supported under specific conditions | No independent transaction control |
| AI use case | Calculate API cost | Process token billing | Maintain audit logs |

---

# PART 1 — Functions

## 2. What is a Function?

A function is a reusable block of SQL or procedural logic that accepts parameters and returns a result.

PostgreSQL supports:

- Built-in functions
- User-defined functions
- SQL functions
- PL/pgSQL functions
- Table-returning functions

### Basic Syntax

```sql
CREATE OR REPLACE FUNCTION function_name(
    parameter_name data_type
)
RETURNS return_type
LANGUAGE plpgsql
AS $$
BEGIN

    -- Function logic

    RETURN result;

END;
$$;
```

### Important Keywords

| Keyword | Purpose |
|---|---|
| `CREATE OR REPLACE` | Create or update function definition |
| `RETURNS` | Specify return type |
| `LANGUAGE` | Specify implementation language |
| `$$` | Dollar-quoted function body |
| `DECLARE` | Declare local variables |
| `BEGIN` | Start procedural block |
| `RETURN` | Return result |
| `END` | End procedural block |

---

## 3. Basic SQL Function

```sql
CREATE OR REPLACE FUNCTION practice.add_numbers(
    a INT,
    b INT
)
RETURNS INT
LANGUAGE SQL
AS $$
    SELECT a + b;
$$;
```

### Execution

```sql
SELECT practice.add_numbers(10, 20);
```

```text
30
```

---

# 4. PL/pgSQL

PL/pgSQL is PostgreSQL's procedural programming language.

It supports:

- Variables
- Conditional statements
- Loops
- Exception handling
- Functions and procedures
- Trigger functions

## 4.1 Function with Variables

```sql
CREATE OR REPLACE FUNCTION practice.calculate_accuracy(
    correct_predictions INT,
    total_predictions INT
)
RETURNS NUMERIC
LANGUAGE plpgsql
AS $$
DECLARE
    accuracy NUMERIC;

BEGIN

    accuracy := (
        correct_predictions * 100.0
        / NULLIF(total_predictions, 0)
    );

    RETURN ROUND(accuracy, 2);

END;
$$;
```

```sql
SELECT practice.calculate_accuracy(875, 1000);
```

```text
87.50
```

`:=` assigns a value to a PL/pgSQL variable.

---

## 4.2 Function with IF-ELSE

```sql
CREATE OR REPLACE FUNCTION practice.classify_model(
    accuracy NUMERIC
)
RETURNS TEXT
LANGUAGE plpgsql
AS $$
BEGIN

    IF accuracy IS NULL THEN
        RETURN 'Not Evaluated';

    ELSIF accuracy < 0 OR accuracy > 100 THEN
        RETURN 'Invalid';

    ELSIF accuracy >= 95 THEN
        RETURN 'Excellent';

    ELSIF accuracy >= 90 THEN
        RETURN 'Good';

    ELSE
        RETURN 'Needs Improvement';

    END IF;

END;
$$;
```

### Execution

```sql
SELECT practice.classify_model(96.50);
```

```text
Excellent
```

### Apply Function to Existing Table

```sql
SELECT
    model_name,
    accuracy,
    practice.classify_model(accuracy) AS performance

FROM practice.models;
```

---

# 5. Function with Default Parameters

```sql
CREATE OR REPLACE FUNCTION practice.token_cost(
    tokens BIGINT,
    price_per_million NUMERIC DEFAULT 2.50
)
RETURNS NUMERIC
LANGUAGE SQL
IMMUTABLE
AS $$
    SELECT ROUND(
        tokens * price_per_million / 1000000,
        8
    );
$$;
```

### Using Default Price

```sql
SELECT practice.token_cost(10000);
```

```text
0.02500000
```

### Using Custom Price

```sql
SELECT practice.token_cost(10000, 5.00);
```

```text
0.05000000
```

Prices are hypothetical.

---

# 6. Function Returning a Table

PostgreSQL functions can return multiple records using `RETURNS TABLE`.

```sql
CREATE OR REPLACE FUNCTION practice.get_top_models(
    min_accuracy NUMERIC
)
RETURNS TABLE (
    model_name VARCHAR,
    accuracy NUMERIC,
    latency_ms INT
)
LANGUAGE SQL
STABLE
AS $$

    SELECT
        m.model_name,
        m.accuracy,
        m.latency_ms

    FROM practice.models AS m

    WHERE m.accuracy >= min_accuracy

    ORDER BY m.accuracy DESC, m.model_id;

$$;
```

### Execution

```sql
SELECT *
FROM practice.get_top_models(95);
```

### Expected Output

| Model | Accuracy | Latency |
|---|---:|---:|
| Model_E | 97.00 | 100 |
| Model_I | 97.00 | 110 |
| Model_A | 95.50 | 120 |

---

# 7. Function Volatility Categories

PostgreSQL uses volatility classifications to understand function behaviour during query optimization.

| Category | Meaning | Example |
|---|---|---|
| `IMMUTABLE` | Same inputs always produce the same result | Mathematical calculation |
| `STABLE` | Same inputs produce consistent results within a statement | Database lookup |
| `VOLATILE` | Results may change between calls or modify data | Random values, data modification |

`VOLATILE` is the default.

```sql
CREATE OR REPLACE FUNCTION practice.square_number(
    n NUMERIC
)
RETURNS NUMERIC
LANGUAGE SQL
IMMUTABLE
AS $$
    SELECT n * n;
$$;
```

Only declare a function `IMMUTABLE` when its result is genuinely independent of database state, time and external configuration.

---

# PART 2 — Stored Procedures

## 8. What is a Stored Procedure?

A stored procedure is a reusable database routine designed to perform operations such as inserting, updating and deleting records.

### Syntax

```sql
CREATE OR REPLACE PROCEDURE procedure_name(
    parameter_name data_type
)
LANGUAGE plpgsql
AS $$
BEGIN

    -- Database operations

END;
$$;
```

### Execution

```sql
CALL procedure_name(value);
```

---

# 9. Basic Stored Procedure

## Create Practice Table

```sql
CREATE TABLE practice.ai_accounts (

    user_id INT PRIMARY KEY,

    username TEXT NOT NULL,

    token_balance BIGINT NOT NULL
        CHECK (token_balance >= 0),

    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

```sql
INSERT INTO practice.ai_accounts
    (user_id, username, token_balance)
VALUES
    (101, 'Akshit', 10000),
    (102, 'Rahul', 5000),
    (103, 'Priya', 2000);
```

## Create Token Recharge Procedure

```sql
CREATE OR REPLACE PROCEDURE practice.add_tokens(
    p_user_id INT,
    p_tokens BIGINT
)
LANGUAGE plpgsql
AS $$
BEGIN

    IF p_tokens IS NULL OR p_tokens <= 0 THEN
        RAISE EXCEPTION 'Tokens must be positive';
    END IF;

    UPDATE practice.ai_accounts

    SET token_balance = token_balance + p_tokens,
        updated_at = NOW()

    WHERE user_id = p_user_id;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'User not found';
    END IF;

END;
$$;
```

### Execution

```sql
CALL practice.add_tokens(101, 5000);
```

```sql
SELECT username, token_balance
FROM practice.ai_accounts
WHERE user_id = 101;
```

| Username | Token Balance |
|---|---:|
| Akshit | 15000 |

`FOUND` indicates whether the preceding UPDATE affected any rows.

---

# 10. Token Deduction Procedure

```sql
CREATE OR REPLACE PROCEDURE practice.deduct_tokens(
    p_user_id INT,
    p_tokens BIGINT
)
LANGUAGE plpgsql
AS $$
BEGIN

    IF p_tokens IS NULL OR p_tokens <= 0 THEN
        RAISE EXCEPTION 'Invalid token amount';
    END IF;

    UPDATE practice.ai_accounts

    SET token_balance = token_balance - p_tokens,
        updated_at = NOW()

    WHERE user_id = p_user_id
      AND token_balance >= p_tokens;

    IF NOT FOUND THEN
        RAISE EXCEPTION
            'User missing or insufficient balance';
    END IF;

END;
$$;
```

### Successful Execution

```sql
CALL practice.deduct_tokens(101, 1500);
```

Remaining balance after the previous recharge:

```text
13500
```

### Failed Execution

```sql
CALL practice.deduct_tokens(103, 10000);
```

```text
ERROR: User missing or insufficient balance
```

The conditional UPDATE prevents the balance from becoming negative during concurrent deductions.

---

# 11. Exception Handling in PL/pgSQL

Similar to Python exception handling.

| Python | PL/pgSQL |
|---|---|
| `try` | `BEGIN` |
| `except` | `EXCEPTION WHEN` |
| `raise` | `RAISE EXCEPTION` |
| `print()` | `RAISE NOTICE` |

```sql
CREATE OR REPLACE FUNCTION practice.safe_divide(
    a NUMERIC,
    b NUMERIC
)
RETURNS NUMERIC
LANGUAGE plpgsql
AS $$
BEGIN

    RETURN a / b;

EXCEPTION

    WHEN division_by_zero THEN

        RAISE NOTICE 'Division by zero';

        RETURN NULL;

END;
$$;
```

```sql
SELECT practice.safe_divide(100, 0);
```

```text
NOTICE: Division by zero

NULL
```

### Common Messages

| Statement | Purpose |
|---|---|
| `RAISE NOTICE` | Informational message |
| `RAISE WARNING` | Warning message |
| `RAISE EXCEPTION` | Raise an error |

For simple division-by-zero handling, `NULLIF()` is usually preferable.

---

# 12. Function vs Stored Procedure

**Important interview question.**

| Feature | Function | Stored Procedure |
|---|---|---|
| Creation | CREATE FUNCTION | CREATE PROCEDURE |
| Execution | SELECT | CALL |
| Return | Declared return type, including VOID | Optional OUT/INOUT parameters |
| Use inside SELECT | Yes | No |
| Data modification | Supported | Supported |
| Transaction control | Cannot commit or rollback independently | Supported under restrictions |
| Primary use | Reusable calculations and queries | Operational workflows |

A PostgreSQL procedure can perform transaction control under appropriate calling conditions, including a top-level CALL outside an explicit transaction block. [postgresql.org](https://www.postgresql.org/docs/current/xproc.html?utm_source=chatgpt.com)

---

# PART 3 — Triggers

## 13. What is a Trigger?

A trigger automatically executes a specified trigger function when a database event occurs.

**AI use cases:**

- Automatically updating timestamps
- Tracking token balance changes
- Maintaining audit logs
- Detecting document modifications
- Recording changes requiring embedding regeneration

### Execution Flow

```text
INSERT / UPDATE / DELETE
          ↓
       Trigger
          ↓
   Trigger Function
          ↓
    Automatic Action
```

---

# 14. Types of Triggers

## Based on Timing

| Trigger | Execution |
|---|---|
| BEFORE | Before an operation |
| AFTER | After an operation |
| INSTEAD OF | Instead of an operation on a view |

## Based on Events

| Event | Purpose |
|---|---|
| INSERT | New records |
| UPDATE | Modified records |
| DELETE | Removed records |
| TRUNCATE | Table truncation |

## Based on Execution Level

| Type | Behaviour |
|---|---|
| FOR EACH ROW | Executes once per affected row |
| FOR EACH STATEMENT | Executes once per SQL statement |

---

# 15. OLD and NEW Keywords

Trigger functions use special variables to access affected records.

| Operation | OLD | NEW |
|---|---|---|
| INSERT | Unavailable | Inserted record |
| UPDATE | Previous record | Updated record |
| DELETE | Deleted record | Unavailable |

These record values are available in row-level triggers.

### Other Trigger Variables

| Variable | Purpose |
|---|---|
| `TG_OP` | INSERT, UPDATE, DELETE or TRUNCATE |
| `TG_TABLE_NAME` | Name of affected table |
| `TG_NAME` | Trigger name |
| `TG_WHEN` | Trigger timing |

---

# 16. BEFORE UPDATE Trigger

## Automatically Update Timestamp

### Step 1. Create Trigger Function

```sql
CREATE OR REPLACE FUNCTION practice.set_updated_at()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN

    NEW.updated_at := CURRENT_TIMESTAMP;

    RETURN NEW;

END;
$$;
```

### Step 2. Create Trigger

```sql
CREATE TRIGGER trg_update_timestamp

BEFORE UPDATE
ON practice.ai_accounts

FOR EACH ROW

EXECUTE FUNCTION practice.set_updated_at();
```

### Step 3. Test Trigger

```sql
UPDATE practice.ai_accounts
SET username = 'Akshit Patel'
WHERE user_id = 101
RETURNING username, updated_at;
```

The `updated_at` column is populated automatically.

PostgreSQL BEFORE row-level triggers can modify `NEW` before returning the record. [postgresql.org](https://www.postgresql.org/docs/current/plpgsql-trigger.html?utm_source=chatgpt.com)

---

# 17. AFTER UPDATE Trigger — Audit Logging

## Step 1. Create Audit Table

```sql
CREATE TABLE practice.token_audit (

    audit_id BIGINT
        GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    user_id INT,

    old_balance BIGINT,

    new_balance BIGINT,

    token_change BIGINT,

    changed_at TIMESTAMPTZ DEFAULT NOW()
);
```

## Step 2. Create Audit Function

```sql
CREATE OR REPLACE FUNCTION practice.log_token_changes()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN

    INSERT INTO practice.token_audit (
        user_id,
        old_balance,
        new_balance,
        token_change
    )

    VALUES (
        NEW.user_id,
        OLD.token_balance,
        NEW.token_balance,
        NEW.token_balance - OLD.token_balance
    );

    RETURN NEW;

END;
$$;
```

## Step 3. Create Trigger

```sql
CREATE TRIGGER trg_token_audit

AFTER UPDATE OF token_balance

ON practice.ai_accounts

FOR EACH ROW

WHEN (
    OLD.token_balance IS DISTINCT FROM NEW.token_balance
)

EXECUTE FUNCTION practice.log_token_changes();
```

## Step 4. Execute Procedure

```sql
CALL practice.deduct_tokens(101, 1000);
```

## Step 5. Check Audit History

```sql
SELECT *
FROM practice.token_audit
ORDER BY audit_id;
```

### Expected Output

Assuming you executed the earlier recharge and deduction examples once.

| User ID | Old Balance | New Balance | Token Change |
|---:|---:|---:|---:|
| 101 | 13500 | 12500 | -1000 |

The audit record is generated automatically whenever the token balance changes.

---

# 18. Combining Functions, Procedures and Triggers

### AI Token Management Architecture

```text
AI Application
      ↓
Calculate API Cost
    FUNCTION
      ↓
Deduct User Tokens
 STORED PROCEDURE
      ↓
Update Timestamp
 BEFORE TRIGGER
      ↓
Record Token Changes
 AFTER TRIGGER
      ↓
   Audit Table
```

### Practical Test

```sql
BEGIN;

-- Calculate hypothetical API cost
SELECT practice.token_cost(2000, 2.50);

-- Deduct tokens
CALL practice.deduct_tokens(101, 2000);

-- Check account balance
SELECT *
FROM practice.ai_accounts
WHERE user_id = 101;

-- Check audit records
SELECT *
FROM practice.token_audit
WHERE user_id = 101
ORDER BY audit_id DESC;

ROLLBACK;
```

Both account changes and audit-table changes are rolled back because they belong to the same transaction.

This is a learning implementation. A production billing system would also need idempotency keys to prevent duplicate deductions during retries.

---

# 19. Managing Database Objects

## Delete Function

```sql
DROP FUNCTION IF EXISTS practice.add_numbers(INT, INT);
```

## Delete Procedure

```sql
DROP PROCEDURE IF EXISTS practice.add_tokens(INT, BIGINT);
```

## Delete Trigger

```sql
DROP TRIGGER IF EXISTS trg_token_audit
ON practice.ai_accounts;
```

## List Functions and Procedures

```sql
SELECT
    routine_name,
    routine_type

FROM information_schema.routines

WHERE routine_schema = 'practice';
```

## List Triggers

```sql
SELECT
    trigger_name,
    event_manipulation,
    event_object_table,
    action_timing

FROM information_schema.triggers

WHERE trigger_schema = 'practice';
```

---

# 20. Production Best Practices

| Avoid | Prefer |
|---|---|
| Complex hidden trigger logic | Small, predictable triggers |
| External LLM calls inside triggers | Background workers and task queues |
| Repeated SQL calculations | Reusable functions |
| Unnecessary database loops | Set-based SQL operations |
| Silently ignoring exceptions | Explicit error handling |
| Incorrect volatility declarations | Accurate function classification |
| Duplicate billing operations | Idempotent transaction design |
| Hardcoded API credentials | Secure application configuration |

**Important:** Avoid generating embeddings or calling external AI APIs directly inside database triggers. A better design is to insert a processing job into a queue table and let a background worker handle the external operation.

---

# 21. Practice Problems

## 🟢 Beginner

1. Create a function that returns the square of a number.
2. Create a function calculating model accuracy.
3. Create a function converting milliseconds into seconds.
4. Create a function calculating API cost.
5. Create a function classifying confidence scores.
6. Create a function with default parameters.
7. Create a procedure to register a new user.
8. Create a procedure to recharge user tokens.
9. Create a trigger to update modification timestamps.
10. Display all functions and triggers in the practice schema.

## 🟡 Intermediate

### Problem 11. Model Evaluation Function

```sql
practice.evaluate_model(
    accuracy,
    latency_ms,
    cost
)
```

Return:

- Production Ready
- Needs Optimization
- Rejected
- Missing Information

Define appropriate thresholds.

### Problem 12. Model Retrieval Function

Create a table-returning function accepting:

- Minimum accuracy
- Maximum latency
- Maximum cost
- Number of results

Return the best eligible active models.

### Problem 13. Subscription Upgrade Procedure

Create a procedure that:

- Validates user existence.
- Checks the requested subscription plan.
- Updates subscription details.
- Adds allocated tokens.
- Raises exceptions for invalid requests.

### Problem 14. Model Audit Trigger

Automatically record model accuracy changes.

Store:

- Model ID
- Previous accuracy
- New accuracy
- Accuracy difference
- Database user
- Modification timestamp

### Problem 15. Input Validation Trigger

Create a BEFORE INSERT trigger that:

- Normalizes prompt whitespace.
- Rejects empty prompts.
- Rejects negative token counts.
- Records creation time.

Identify which rules would be simpler to implement using ordinary constraints or column defaults.

---

## 🔴 Advanced

### Problem 16. Idempotent AI Billing System

Create a procedure accepting:

```text
request_id
user_id
tokens_used
model_name
```

Requirements:

- Prevent duplicate request processing.
- Validate token balance.
- Deduct tokens safely.
- Calculate API cost using a function.
- Record transaction history.
- Maintain audit records automatically.
- Prevent partial database updates.

### Problem 17. RAG Document Update System

Create three tables:

```text
documents
embeddings
embedding_jobs
```

Whenever document content changes:

- Detect the modification using a trigger.
- Mark the previous embedding as outdated.
- Create an embedding regeneration job.
- Avoid duplicate pending jobs.
- Store document version and timestamp.

### Problem 18. AI Model Performance Alert

Create a trigger that records an alert when:

- Accuracy decreases by more than five percentage points.
- Latency increases by more than 30%.
- API cost increases by more than 20%.

Store alerts in a separate table.

---

# 22. Interview Questions

1. What is a user-defined function?
2. What is PL/pgSQL?
3. What is the difference between a function and a stored procedure?
4. Can a PostgreSQL function modify table data?
5. Can a function return multiple rows?
6. What is the difference between IMMUTABLE, STABLE and VOLATILE?
7. What is the purpose of `RAISE EXCEPTION`?
8. What is a database trigger?
9. What is the difference between BEFORE and AFTER triggers?
10. What are OLD and NEW records?
11. What is the difference between row-level and statement-level triggers?
12. What happens when a trigger raises an exception?
13. Can trigger changes be rolled back?
14. Why should external API calls be avoided inside triggers?
15. How would you prevent duplicate token deductions?
16. How would you automatically detect documents requiring embedding regeneration?

**Notes:** `22-functions-procedures-triggers.md`

**Practice:** `22-functions-procedures-triggers-practice.sql`

**Mini-project:** `22-ai-token-billing-system.sql`

## Study Priority

| Topic | Priority |
|---|---|
| User-defined functions | Very High |
| Table-returning functions | High |
| Stored procedures | High |
| BEFORE and AFTER triggers | High |
| OLD and NEW | Very High |
| Exception handling | High |
| Audit logging | Very High |
| Function volatility | Medium |
| Advanced PL/pgSQL loops | Low |
| AI billing and background job design | Very High |

**My recommendation:** Learn to write reliable database functions and small audit triggers. Keep complex AI orchestration, external API calls and model inference in your Python application layer.
