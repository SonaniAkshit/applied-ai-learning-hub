# 05. CRUD Operations in PostgreSQL

## 1. What is CRUD?

CRUD represents the four fundamental operations performed on database records.

| Operation | SQL Command | HTTP Method | AI Application |
|---|---|---|---|
| Create | INSERT | POST | Save a new conversation |
| Read | SELECT | GET | Retrieve chat history |
| Update | UPDATE | PUT / PATCH | Update model configuration |
| Delete | DELETE | DELETE | Delete conversation history |

**Important:** CREATE in CRUD refers to inserting records. `CREATE TABLE` belongs to DDL.

---

# 2. Practice Database Setup

Use the existing `ai_engineering` database.

```sql
CREATE SCHEMA IF NOT EXISTS practice;
```

```sql
CREATE TABLE practice.llm_models (

    model_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    model_name VARCHAR(100) UNIQUE NOT NULL,

    provider VARCHAR(100) NOT NULL,

    accuracy NUMERIC(5,2)
        CHECK (accuracy BETWEEN 0 AND 100),

    latency_ms INT CHECK (latency_ms >= 0),

    cost_per_request NUMERIC(10,6)
        CHECK (cost_per_request >= 0),

    is_active BOOLEAN NOT NULL DEFAULT TRUE,

    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

All model names and performance metrics below are fictional practice data.

---

# 3. CREATE — INSERT

The `INSERT` statement adds new records to a table.

## 3.1 Insert Single Record

### Syntax

```sql
INSERT INTO table_name (column1, column2)
VALUES (value1, value2);
```

### Example

```sql
INSERT INTO practice.llm_models
    (model_name, provider, accuracy, latency_ms, cost_per_request)
VALUES
    ('Model_A', 'Provider_X', 95.50, 120, 0.003);
```

## 3.2 Insert Multiple Records

```sql
INSERT INTO practice.llm_models
    (model_name, provider, accuracy, latency_ms, cost_per_request)
VALUES
    ('Model_B', 'Provider_Y', 89.50, 180, 0.002),
    ('Model_C', 'Provider_X', 92.00, 150, 0.004),
    ('Model_D', 'Provider_Z', 85.00, 300, 0.001),
    ('Model_E', 'Provider_Y', 97.50, 100, 0.008),
    ('Model_F', 'Provider_Z', 88.00, 250, 0.005);
```

## 3.3 INSERT with RETURNING

Retrieves newly inserted values immediately.

```sql
INSERT INTO practice.llm_models
    (model_name, provider, accuracy, latency_ms)
VALUES
    ('Model_G', 'Provider_X', 93.50, 160)
RETURNING model_id, model_name, created_at;
```

Useful when an API needs the newly generated record ID.

## 3.4 INSERT Using SELECT

Copy records from one table into another.

```sql
CREATE TEMP TABLE top_models AS
SELECT model_name, accuracy
FROM practice.llm_models
WITH NO DATA;
```

```sql
INSERT INTO top_models (model_name, accuracy)
SELECT model_name, accuracy
FROM practice.llm_models
WHERE accuracy >= 95;
```

---

# 4. READ — SELECT

The `SELECT` statement retrieves records from a database.

## 4.1 Retrieve All Records

```sql
SELECT *
FROM practice.llm_models
ORDER BY model_id;
```

## 4.2 Retrieve Specific Columns

```sql
SELECT model_name, accuracy, latency_ms
FROM practice.llm_models;
```

## 4.3 Retrieve a Single Record

```sql
SELECT *
FROM practice.llm_models
WHERE model_id = 1;
```

## 4.4 Filter Records

```sql
SELECT model_name, accuracy
FROM practice.llm_models
WHERE accuracy >= 93
ORDER BY accuracy DESC;
```

**Expected output**

| model_name | accuracy |
|---|---:|
| Model_E | 97.50 |
| Model_A | 95.50 |
| Model_G | 93.50 |

## 4.5 Multiple Conditions

```sql
SELECT model_name, accuracy, latency_ms
FROM practice.llm_models
WHERE accuracy >= 90
  AND latency_ms <= 150
  AND is_active = TRUE;
```

## 4.6 Column Aliases

```sql
SELECT
    model_name AS model,
    accuracy AS accuracy_percentage,
    latency_ms AS response_time
FROM practice.llm_models;
```

## 4.7 Calculated Columns

Calculate the estimated cost of 1,000 requests.

```sql
SELECT
    model_name,
    cost_per_request,
    cost_per_request * 1000 AS cost_per_1000
FROM practice.llm_models;
```

## 4.8 Retrieve Unique Values

```sql
SELECT DISTINCT provider
FROM practice.llm_models
ORDER BY provider;
```

```text
Provider_X
Provider_Y
Provider_Z
```

## 4.9 Retrieve Top Three Models

```sql
SELECT model_name, accuracy
FROM practice.llm_models
ORDER BY accuracy DESC NULLS LAST, model_id
LIMIT 3;
```

---

# 5. UPDATE

The `UPDATE` statement modifies existing records.

## 5.1 Update Single Record

```sql
UPDATE practice.llm_models
SET accuracy = 91.50
WHERE model_name = 'Model_B';
```

## 5.2 Update Multiple Columns

```sql
UPDATE practice.llm_models
SET
    accuracy = 94.00,
    latency_ms = 130,
    cost_per_request = 0.003
WHERE model_name = 'Model_C';
```

## 5.3 Update Multiple Records

Disable models with accuracy below 90%.

```sql
UPDATE practice.llm_models
SET is_active = FALSE
WHERE accuracy < 90;
```

## 5.4 Arithmetic Update

Increase request cost by 10%.

```sql
UPDATE practice.llm_models
SET cost_per_request = cost_per_request * 1.10
WHERE provider = 'Provider_X';
```

Running this query multiple times compounds the increase.

## 5.5 UPDATE with RETURNING

```sql
UPDATE practice.llm_models
SET latency_ms = 90
WHERE model_name = 'Model_A'
RETURNING model_name, latency_ms;
```

**Output**

| model_name | latency_ms |
|---|---:|
| Model_A | 90 |

## 5.6 Safe Update Workflow

```sql
BEGIN;

SELECT *
FROM practice.llm_models
WHERE model_name = 'Model_A';

UPDATE practice.llm_models
SET accuracy = 99.00
WHERE model_name = 'Model_A'
RETURNING *;

ROLLBACK;
```

Use `COMMIT` when you have verified the changes and want to save them.

---

# 6. DELETE

The `DELETE` statement removes records from a table.

## 6.1 Delete Single Record

```sql
BEGIN;

DELETE FROM practice.llm_models
WHERE model_name = 'Model_F';

ROLLBACK;
```

## 6.2 Delete Multiple Records

```sql
BEGIN;

DELETE FROM practice.llm_models
WHERE accuracy < 90;

ROLLBACK;
```

## 6.3 DELETE with RETURNING

```sql
BEGIN;

DELETE FROM practice.llm_models
WHERE model_name = 'Model_D'
RETURNING model_id, model_name;

ROLLBACK;
```

## 6.4 Delete All Records

```sql
BEGIN;

DELETE FROM practice.llm_models;

ROLLBACK;
```

These examples use rollback to preserve your practice dataset.

**Warning:** An `UPDATE` or `DELETE` without `WHERE` targets every row.

---

# 7. Soft Delete vs Hard Delete

An important production database concept.

## Hard Delete

Physically removes a record from the table's logical contents.

```sql
DELETE FROM practice.llm_models
WHERE model_name = 'Model_D';
```

## Soft Delete

Marks a record as deleted while retaining its data.

### Add Deletion Timestamp

```sql
ALTER TABLE practice.llm_models
ADD COLUMN IF NOT EXISTS deleted_at TIMESTAMPTZ;
```

### Mark Record as Deleted

```sql
UPDATE practice.llm_models
SET deleted_at = NOW()
WHERE model_name = 'Model_D';
```

### Retrieve Non-Deleted Records

```sql
SELECT *
FROM practice.llm_models
WHERE deleted_at IS NULL;
```

### Restore Record

```sql
UPDATE practice.llm_models
SET deleted_at = NULL
WHERE model_name = 'Model_D';
```

| Hard Delete | Soft Delete |
|---|---|
| Removes record | Retains record |
| Recovery may require backup | Easy restoration |
| No deletion filter required | Requires deletion filters |
| Useful for permanent removal | Useful for recoverable records |

Soft deletion does not satisfy requirements for permanent data erasure by itself.

---

# 8. UPSERT — INSERT or UPDATE

UPSERT inserts a new record or updates an existing record when a specified uniqueness conflict occurs.

PostgreSQL supports UPSERT through `ON CONFLICT`.

## 8.1 ON CONFLICT DO NOTHING

```sql
INSERT INTO practice.llm_models
    (model_name, provider, accuracy)
VALUES
    ('Model_A', 'Provider_X', 98.00)
ON CONFLICT (model_name)
DO NOTHING;
```

If `Model_A` already exists, the insertion is skipped.

## 8.2 ON CONFLICT DO UPDATE

```sql
INSERT INTO practice.llm_models
    (model_name, provider, accuracy, latency_ms)
VALUES
    ('Model_A', 'Provider_X', 98.00, 85)

ON CONFLICT (model_name)
DO UPDATE SET
    accuracy = EXCLUDED.accuracy,
    latency_ms = EXCLUDED.latency_ms

RETURNING model_name, accuracy, latency_ms;
```

**Expected output**

| model_name | accuracy | latency_ms |
|---|---:|---:|
| Model_A | 98.00 | 85 |

### EXCLUDED Keyword

`EXCLUDED` represents the proposed insertion values that encountered a conflict.

### Execution Flow

```text
Incoming Record
       ↓
Unique conflict?
    ├── No  → INSERT
    └── Yes → UPDATE or DO NOTHING
```

### Common AI Use Cases

- Updating model evaluation results
- Synchronizing document metadata
- Updating user preferences
- Preventing duplicate document ingestion
- Maintaining embedding cache records

The conflict target generally requires an appropriate unique constraint or unique index.

---

# 9. CRUD with JSONB

AI applications frequently store flexible metadata and configuration.

## Create Table

```sql
CREATE TABLE practice.model_settings (
    model_id INT PRIMARY KEY,
    config JSONB NOT NULL
);
```

### CREATE

```sql
INSERT INTO practice.model_settings
VALUES (
    1,
    '{
        "temperature": 0.7,
        "max_tokens": 1024,
        "stream": true
    }'
);
```

### READ

```sql
SELECT
    config ->> 'temperature' AS temperature
FROM practice.model_settings;
```

### UPDATE

```sql
UPDATE practice.model_settings
SET config = jsonb_set(
    config,
    '{temperature}',
    '0.3'::JSONB
)
WHERE model_id = 1;
```

### DELETE a JSON Key

```sql
UPDATE practice.model_settings
SET config = config - 'stream'
WHERE model_id = 1;
```

### Final Result

```json
{
    "temperature": 0.3,
    "max_tokens": 1024
}
```

---

# 10. Production Practical: AI Token Credit System

## Step 1. Create Table

```sql
CREATE TABLE practice.user_credits (

    user_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    username VARCHAR(100) UNIQUE NOT NULL,

    available_tokens BIGINT NOT NULL
        CHECK (available_tokens >= 0),

    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

## Step 2. Insert Users

```sql
INSERT INTO practice.user_credits
    (username, available_tokens)
VALUES
    ('Akshit', 10000),
    ('Rahul', 5000),
    ('Priya', 500);
```

## Step 3. Check Token Balance

```sql
SELECT username, available_tokens
FROM practice.user_credits
WHERE username = 'Akshit';
```

## Step 4. Deduct Tokens Safely

```sql
UPDATE practice.user_credits
SET
    available_tokens = available_tokens - 1500,
    updated_at = NOW()
WHERE username = 'Akshit'
  AND available_tokens >= 1500
RETURNING username, available_tokens;
```

**Output**

| username | available_tokens |
|---|---:|
| Akshit | 8500 |

## Step 5. Test Insufficient Balance

```sql
UPDATE practice.user_credits
SET available_tokens = available_tokens - 1500
WHERE username = 'Priya'
  AND available_tokens >= 1500
RETURNING *;
```

**Expected result:** Zero rows updated.

Combining the balance check and deduction in one statement helps prevent concurrent requests from overspending the available balance.

A complete billing system also needs transaction records and protection against duplicate deductions during retries.

---

# 11. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| INSERT without specifying columns | Explicitly specify columns |
| UPDATE without WHERE | Verify target records |
| DELETE without WHERE | Add intended conditions |
| Using `= NULL` | Use `IS NULL` |
| Using `SELECT *` everywhere | Select required columns |
| LIMIT without ORDER BY | Define deterministic ordering |
| Inserting duplicate records | Use constraints and UPSERT |
| Manually generating IDs | Use identity columns or UUID |
| Building SQL using Python f-strings | Use parameterized queries |
| Assuming UPDATE always succeeds | Check affected rows or RETURNING |

---

# 12. Practice Problems

## 🟢 Beginner

Using `practice.llm_models`:

1. Insert five additional AI models.
2. Retrieve all model names and providers.
3. Retrieve models with accuracy above 90%.
4. Retrieve all inactive models.
5. Display unique providers.
6. Update the accuracy of `Model_B` to 95%.
7. Reduce the latency of `Model_D` by 20 milliseconds.
8. Display the three fastest models.
9. Delete one model inside a transaction and roll back.
10. Calculate the estimated cost of 10,000 requests for each model.

## 🟡 Intermediate

### Problem 11. Model Deployment Eligibility

A model is eligible when:

- Accuracy ≥ 92%.
- Latency ≤ 200 ms.
- Cost per request ≤ $0.005.
- Model is active.

Retrieve all eligible models and rank them by accuracy.

### Problem 12. Dynamic Pricing

- Increase Provider_X prices by 15%.
- Reduce Provider_Y prices by 10%.
- Leave Provider_Z prices unchanged.
- Return updated prices.
- Roll back after verification.

### Problem 13. Model Registry UPSERT

Create an UPSERT operation that:

- Inserts new model records.
- Updates existing model accuracy and latency.
- Preserves the existing creation timestamp.
- Prevents duplicate model names.
- Returns the affected record.

### Problem 14. Soft Delete System

Add soft deletion support to a user table.

Implement:

- Delete a user logically.
- Retrieve active users.
- Retrieve deleted users.
- Restore a deleted user.
- Count deleted users.

---

## 🔴 Advanced

### Problem 15. Document Ingestion

Create a `documents` table.

| Column | Data Type |
|---|---|
| document_id | UUID |
| source_url | TEXT UNIQUE |
| title | TEXT |
| content | TEXT |
| metadata | JSONB |
| created_at | TIMESTAMPTZ |
| updated_at | TIMESTAMPTZ |

Implement:

- Insert five documents.
- Prevent duplicate source URLs.
- Update existing documents using UPSERT.
- Modify individual JSONB metadata fields.
- Retrieve documents by metadata.
- Delete outdated documents inside a transaction.

### Problem 16. Concurrent Token Deduction

Create a user with 1,000 available tokens.

Open two separate pgAdmin Query Tool sessions and attempt to deduct 700 tokens from each using a conditional UPDATE.

Investigate:

- Which transaction succeeds?
- Does the second transaction wait?
- What is the final token balance?
- Can the balance become negative?

---

# 13. Mini Project: AI Conversation Management System

Design CRUD operations for a chatbot application.

### Required Tables

```text
users
    └── conversations
            └── messages
```

### Users

| Column | Data Type |
|---|---|
| user_id | BIGINT IDENTITY |
| username | VARCHAR(100) |
| email | TEXT UNIQUE |
| created_at | TIMESTAMPTZ |
| deleted_at | TIMESTAMPTZ |

### Conversations

| Column | Data Type |
|---|---|
| conversation_id | UUID |
| user_id | BIGINT |
| title | TEXT |
| model_name | TEXT |
| created_at | TIMESTAMPTZ |

### Messages

| Column | Data Type |
|---|---|
| message_id | BIGINT IDENTITY |
| conversation_id | UUID |
| role | VARCHAR(20) |
| content | TEXT |
| tokens_used | INT |
| created_at | TIMESTAMPTZ |

### Requirements

- Create primary and foreign key relationships.
- Register five users.
- Create ten conversations.
- Insert at least 30 messages.
- Retrieve a user's conversations.
- Retrieve conversation messages chronologically.
- Rename a conversation.
- Update a user profile.
- Calculate conversation token usage.
- Soft-delete a user.
- Delete a conversation and its dependent messages safely.
- Use transactions for multi-table modifications.

Some requirements introduce JOINs and aggregation, which you'll cover in upcoming lessons. Revisit those queries after completing the relevant topics.

---

# 14. Interview Questions

1. What are CRUD operations?
2. What is the difference between CREATE and INSERT?
3. How do you insert multiple records in one query?
4. What is the purpose of RETURNING?
5. What happens when UPDATE has no WHERE clause?
6. What is the difference between soft delete and hard delete?
7. What is UPSERT?
8. What does EXCLUDED represent in PostgreSQL?
9. How do you prevent duplicate records?
10. Why should production applications avoid unnecessary `SELECT *`?
11. How would you safely deduct account credits?
12. How would you prevent duplicate API requests from causing repeated deductions?

**Notes:** `05-crud-operations.md`

**Practice:** `05-crud-operations-practice.sql`

**Mini-project:** `05-ai-conversation-management.sql`


## Study Priority

| Topic | Priority |
|---|---|
| INSERT | Very High |
| SELECT | Very High |
| UPDATE | Very High |
| DELETE | Very High |
| RETURNING | Very High |
| UPSERT | Very High |
| Safe transaction handling | Very High |
| Soft delete | High |
| JSONB CRUD | High |
