# 06. Constraints and Keys in PostgreSQL

## 1. What are Constraints?

Constraints are rules applied to table columns or rows to maintain data accuracy, consistency and integrity.

**AI use cases:** Prevent duplicate users, invalid confidence scores, negative token balances and orphan conversation records.

### Types of Constraints

| Constraint | Purpose |
|---|---|
| `NOT NULL` | Prevent missing values |
| `UNIQUE` | Prevent duplicate values |
| `PRIMARY KEY` | Uniquely identify each record |
| `FOREIGN KEY` | Maintain relationships between tables |
| `CHECK` | Validate conditions |
| `EXCLUDE` | Prevent conflicting combinations of values |
| `DEFAULT` | Supply a value when omitted |

Technically, `DEFAULT` is a column default rather than an integrity constraint.

---

# 2. NOT NULL Constraint

Ensures a column cannot contain `NULL`.

```sql
CREATE TABLE practice.customers (
    customer_id INT,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL
);
```

### Valid Insert

```sql
INSERT INTO practice.customers
VALUES (1, 'Akshit', 'akshit@example.com');
```

### Invalid Insert

```sql
INSERT INTO practice.customers
VALUES (2, NULL, 'user@example.com');
```

```text
ERROR: null value in column "username" violates not-null constraint
```

**Important:** `NOT NULL` still permits empty strings.

```sql
username TEXT NOT NULL CHECK (BTRIM(username) <> '')
```

This also prevents empty or space-only usernames.

---

# 3. UNIQUE Constraint

Ensures that duplicate non-NULL values cannot be inserted into a column or combination of columns.

```sql
CREATE TABLE practice.accounts (
    account_id INT,
    email VARCHAR(255) UNIQUE,
    username VARCHAR(100) UNIQUE
);
```

```sql
INSERT INTO practice.accounts
VALUES (1, 'akshit@example.com', 'akshit');
```

```sql
INSERT INTO practice.accounts
VALUES (2, 'akshit@example.com', 'rahul');
```

The second insertion fails because the email already exists.

### Multiple Column UNIQUE

```sql
CREATE TABLE practice.model_versions (
    model_name TEXT NOT NULL,
    version TEXT NOT NULL,

    UNIQUE (model_name, version)
);
```

| model_name | version | Result |
|---|---|---|
| Llama | v1 | Valid |
| Llama | v2 | Valid |
| GPT | v1 | Valid |
| Llama | v1 | Duplicate error |

### UNIQUE and NULL

PostgreSQL permits multiple NULL values in a UNIQUE column by default.

PostgreSQL 15+ also supports:

```sql
email TEXT UNIQUE NULLS NOT DISTINCT
```

This treats NULL values as equal for uniqueness checking.

---

# 4. PRIMARY KEY

A primary key uniquely identifies every record in a table.

### Properties

- Unique values.
- Cannot contain NULL.
- Only one primary key constraint per table.
- Can contain multiple columns.
- PostgreSQL automatically creates a unique B-tree index.

```sql
CREATE TABLE practice.app_users (
    user_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);
```

```sql
INSERT INTO practice.app_users (username, email)
VALUES
    ('Akshit', 'akshit@example.com'),
    ('Rahul', 'rahul@example.com'),
    ('Priya', 'priya@example.com');
```

### Expected Output

| user_id | username | email |
|---:|---|---|
| 1 | Akshit | akshit@example.com |
| 2 | Rahul | rahul@example.com |
| 3 | Priya | priya@example.com |

---

# 5. FOREIGN KEY

A foreign key creates a relationship between tables and maintains referential integrity.

It ensures that a non-NULL referencing value corresponds to an existing referenced record.

## 5.1 Parent Table

Use the previous `practice.app_users` table.

## 5.2 Child Table

```sql
CREATE TABLE practice.conversations (

    conversation_id BIGINT
        GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    user_id BIGINT NOT NULL,

    title TEXT NOT NULL,

    created_at TIMESTAMPTZ DEFAULT NOW(),

    FOREIGN KEY (user_id)
        REFERENCES practice.app_users(user_id)
);
```

### Relationship

```text
app_users
    user_id (PK)
         |
         | One-to-Many
         |
conversations
    user_id (FK)
```

### Valid Insert

```sql
INSERT INTO practice.conversations (user_id, title)
VALUES
    (1, 'Introduction to AI'),
    (1, 'Understanding RAG'),
    (2, 'Python Fundamentals');
```

### Invalid Insert

```sql
INSERT INTO practice.conversations (user_id, title)
VALUES (999, 'Unknown User');
```

The insertion fails if user ID 999 does not exist.

**Important:** PostgreSQL does not automatically create an index on the referencing foreign key column.

```sql
CREATE INDEX idx_conversations_user_id
ON practice.conversations(user_id);
```

---

# 6. Foreign Key Actions

Foreign key actions determine what happens when a referenced record is deleted or updated.

| Action | Behaviour |
|---|---|
| `NO ACTION` | Default action, rejects unresolved violations |
| `RESTRICT` | Immediately prevents conflicting deletion |
| `CASCADE` | Propagates deletion or update |
| `SET NULL` | Sets referencing columns to NULL |
| `SET DEFAULT` | Assigns default values, which must remain valid |

## 6.1 ON DELETE CASCADE

```sql
CREATE TABLE practice.chat_messages (

    message_id BIGINT
        GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    conversation_id BIGINT NOT NULL,

    content TEXT NOT NULL,

    FOREIGN KEY (conversation_id)
        REFERENCES practice.conversations(conversation_id)
        ON DELETE CASCADE
);
```

Deleting a conversation automatically deletes its associated messages.

## 6.2 ON DELETE SET NULL

```sql
user_id BIGINT
    REFERENCES practice.app_users(user_id)
    ON DELETE SET NULL
```

Useful when historical records must remain after the parent record is removed.

## 6.3 ON DELETE RESTRICT

```sql
user_id BIGINT
    REFERENCES practice.app_users(user_id)
    ON DELETE RESTRICT
```

Prevents deletion of a user who still has dependent records.

## 6.4 ON UPDATE CASCADE

```sql
user_id BIGINT
    REFERENCES practice.app_users(user_id)
    ON UPDATE CASCADE
```

Updates matching foreign key values when the referenced key changes.

**Production tip:** Avoid blindly applying `CASCADE` to billing records, audit logs and other historical data.

---

# 7. CHECK Constraint

Ensures that values satisfy a specified condition.

```sql
CREATE TABLE practice.model_metrics (

    model_id INT PRIMARY KEY,

    accuracy NUMERIC(5,2) NOT NULL
        CHECK (accuracy BETWEEN 0 AND 100),

    confidence NUMERIC(5,4) NOT NULL
        CHECK (confidence BETWEEN 0 AND 1),

    latency_ms INT
        CHECK (latency_ms >= 0),

    cost_usd NUMERIC(12,6)
        CHECK (cost_usd >= 0)
);
```

### Valid Insert

```sql
INSERT INTO practice.model_metrics
VALUES (1, 95.50, 0.9200, 150, 0.003);
```

### Invalid Insert

```sql
INSERT INTO practice.model_metrics
VALUES (2, 120.00, 1.5000, -50, 0.005);
```

### Multiple Column CHECK

```sql
CREATE TABLE practice.token_usage (

    request_id INT PRIMARY KEY,

    input_tokens INT NOT NULL
        CHECK (input_tokens >= 0),

    output_tokens INT NOT NULL
        CHECK (output_tokens >= 0),

    total_tokens BIGINT NOT NULL,

    CHECK (
        total_tokens = input_tokens::BIGINT + output_tokens
    )
);
```

**Important:** A CHECK constraint accepts conditions that evaluate to NULL. Combine it with `NOT NULL` when a value is mandatory.

---

# 8. DEFAULT Values

Automatically supplies a value when a column is omitted during insertion.

```sql
CREATE TABLE practice.model_settings_v2 (

    model_id INT PRIMARY KEY,

    temperature NUMERIC(3,2)
        NOT NULL DEFAULT 0.70,

    max_tokens INT
        NOT NULL DEFAULT 1024,

    is_active BOOLEAN
        NOT NULL DEFAULT TRUE,

    created_at TIMESTAMPTZ
        NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

```sql
INSERT INTO practice.model_settings_v2 (model_id)
VALUES (1)
RETURNING *;
```

| model_id | temperature | max_tokens | is_active |
|---:|---:|---:|---|
| 1 | 0.70 | 1024 | true |

Explicitly inserting NULL does not trigger the default.

---

# 9. Types of Database Keys

| Key | Definition |
|---|---|
| Super Key | Any combination of columns that uniquely identifies a row |
| Candidate Key | Minimal super key |
| Primary Key | Selected candidate key |
| Alternate Key | Candidate key not selected as primary |
| Foreign Key | Key referencing another eligible key |
| Composite Key | Key containing multiple columns |
| Natural Key | Key derived from meaningful business data |
| Surrogate Key | Artificially generated identifier |

### Example

| user_id | email | phone | username |
|---:|---|---|---|
| 101 | a@example.com | 9000000001 | Akshit |
| 102 | b@example.com | 9000000002 | Rahul |

Assuming user ID, email and phone are mandatory and individually unique:

| Key Type | Example |
|---|---|
| Super Key | `(user_id, email)` |
| Candidate Keys | `user_id`, `email`, `phone` |
| Primary Key | `user_id` |
| Alternate Keys | `email`, `phone` |
| Natural Key | `email` |
| Surrogate Key | Generated `user_id` |

---

# 10. Composite Primary Key

A composite primary key uniquely identifies records using multiple columns together.

### AI Example: Document Tags

```sql
CREATE TABLE practice.document_tags (

    document_id INT,

    tag_id INT,

    PRIMARY KEY (document_id, tag_id)
);
```

```sql
INSERT INTO practice.document_tags
VALUES
    (1, 101),
    (1, 102),
    (2, 101);
```

| document_id | tag_id | Result |
|---:|---:|---|
| 1 | 101 | Valid |
| 1 | 102 | Valid |
| 2 | 101 | Valid |
| 1 | 101 | Duplicate error |

Useful for many-to-many relationships.

---

# 11. Primary Key vs Unique Key vs Foreign Key

| Property | Primary Key | Unique Key | Foreign Key |
|---|---|---|---|
| Duplicate values | No | No, except default NULL behaviour | Allowed |
| NULL values | No | Allowed by default | Allowed unless restricted |
| Constraints per table | One | Multiple | Multiple |
| Automatic index | Yes | Yes | No on referencing columns |
| Purpose | Record identification | Prevent duplicates | Referential integrity |

---

# 12. Named Constraints

Naming constraints makes database errors and schema modifications easier to manage.

```sql
CREATE TABLE practice.api_requests (

    request_id UUID DEFAULT gen_random_uuid(),

    prompt TEXT NOT NULL,

    tokens INT NOT NULL,

    CONSTRAINT pk_api_requests
        PRIMARY KEY (request_id),

    CONSTRAINT chk_positive_tokens
        CHECK (tokens > 0),

    CONSTRAINT chk_prompt_not_empty
        CHECK (BTRIM(prompt) <> '')
);
```

### Recommended Naming Conventions

| Constraint | Prefix | Example |
|---|---|---|
| Primary Key | `pk_` | `pk_users` |
| Foreign Key | `fk_` | `fk_messages_user` |
| Unique | `uq_` | `uq_users_email` |
| Check | `chk_` | `chk_positive_tokens` |
| Index | `idx_` | `idx_user_id` |

---

# 13. Adding and Removing Constraints

## Add CHECK

```sql
ALTER TABLE practice.api_requests
ADD CONSTRAINT chk_token_limit
CHECK (tokens <= 8192);
```

## Add UNIQUE

```sql
ALTER TABLE practice.customers
ADD CONSTRAINT uq_customer_email
UNIQUE (email);
```

## Add NOT NULL

```sql
ALTER TABLE practice.customers
ALTER COLUMN customer_id SET NOT NULL;
```

## Remove NOT NULL

```sql
ALTER TABLE practice.customers
ALTER COLUMN customer_id DROP NOT NULL;
```

## Drop Constraint

```sql
ALTER TABLE practice.api_requests
DROP CONSTRAINT chk_token_limit;
```

## Add Default

```sql
ALTER TABLE practice.api_requests
ALTER COLUMN tokens SET DEFAULT 100;
```

## Display Existing Constraints

```sql
SELECT
    table_name,
    constraint_name,
    constraint_type
FROM information_schema.table_constraints
WHERE table_schema = 'practice'
ORDER BY table_name;
```

Existing records must satisfy newly added constraints during normal constraint creation.

---

# 14. Production Practical: AI Request Validation

Combine the major constraints into an AI request tracking table.

```sql
CREATE TABLE practice.llm_request_logs (

    request_id UUID
        DEFAULT gen_random_uuid(),

    user_id BIGINT NOT NULL,

    model_name TEXT NOT NULL,

    prompt TEXT NOT NULL,

    temperature NUMERIC(3,2)
        NOT NULL DEFAULT 0.70,

    input_tokens INT NOT NULL,

    output_tokens INT NOT NULL DEFAULT 0,

    cost_usd NUMERIC(14,8)
        NOT NULL DEFAULT 0,

    status VARCHAR(20)
        NOT NULL DEFAULT 'pending',

    created_at TIMESTAMPTZ
        NOT NULL DEFAULT NOW(),

    CONSTRAINT pk_llm_request_logs
        PRIMARY KEY (request_id),

    CONSTRAINT fk_request_user
        FOREIGN KEY (user_id)
        REFERENCES practice.app_users(user_id)
        ON DELETE RESTRICT,

    CONSTRAINT chk_temperature
        CHECK (temperature BETWEEN 0 AND 2),

    CONSTRAINT chk_input_tokens
        CHECK (input_tokens >= 0),

    CONSTRAINT chk_output_tokens
        CHECK (output_tokens >= 0),

    CONSTRAINT chk_cost
        CHECK (cost_usd >= 0),

    CONSTRAINT chk_prompt
        CHECK (BTRIM(prompt) <> ''),

    CONSTRAINT chk_status
        CHECK (
            status IN ('pending', 'success', 'failed')
        )
);
```

### Valid Request

```sql
INSERT INTO practice.llm_request_logs
    (user_id, model_name, prompt, input_tokens)
VALUES
    (1, 'Llama', 'Explain AI', 100)
RETURNING *;
```

### Validation Test Cases

| Input | Expected Result |
|---|---|
| Valid request | Accepted |
| Unknown user ID | Rejected |
| Empty prompt | Rejected |
| Negative input tokens | Rejected |
| Negative cost | Rejected |
| Temperature = 5 | Rejected |
| Status = invalid | Rejected |
| Missing model name | Rejected |

### Pydantic vs PostgreSQL Constraints

| Pydantic | PostgreSQL |
|---|---|
| Application-level validation | Database-level validation |
| `Field(ge=0)` | `CHECK (value >= 0)` |
| Required non-nullable field | `NOT NULL` |
| `Literal` | `CHECK` or ENUM |
| Default value | `DEFAULT` |

**Production rule:** Use both application-level and database-level validation. Database constraints protect data even when another application or script writes directly to the database.

---

# 15. Practice Problems

## 🟢 Beginner

1. Create a student table with a primary key.
2. Prevent duplicate student email addresses.
3. Restrict marks between 0 and 100.
4. Set a default admission date.
5. Prevent empty student names.
6. Create a department table and connect it to students using a foreign key.
7. Add a named CHECK constraint.
8. Display all existing constraints.

## 🟡 Intermediate

### Problem 9. AI Model Registry

Create a table with the following rules.

| Column | Constraint |
|---|---|
| model_id | Auto-generated primary key |
| model_name | Mandatory |
| version | Mandatory |
| accuracy | Between 0 and 100 |
| latency_ms | Greater than zero |
| cost | Non-negative |
| is_active | Default TRUE |
| created_at | Current timestamp |

The same model name and version combination must never appear twice.

### Problem 10. Subscription System

Create `users` and `subscriptions` tables.

Requirements:

- Unique user email.
- Valid user reference.
- Subscription plan limited to Free, Pro and Premium.
- Monthly cost cannot be negative.
- End date must be later than start date.
- Prevent invalid subscription records.

### Problem 11. Foreign Key Actions

Create parent and child tables to independently test:

- ON DELETE CASCADE
- ON DELETE RESTRICT
- ON DELETE SET NULL
- ON UPDATE CASCADE

Observe the child records after each operation.

### Problem 12. Composite Key

Create three tables:

- Documents
- Tags
- Document_tags

Implement a many-to-many relationship and prevent duplicate tag assignments.

---

## 🔴 Advanced

### Problem 13. Duplicate API Request Prevention

Create an API request table containing:

```text
request_id
user_id
idempotency_key
model_name
status
created_at
```

Requirements:

- Automatically generate UUID request IDs.
- Require a valid user.
- Prevent duplicate idempotency keys for the same user.
- Allow different users to use the same key.
- Restrict status to predefined values.
- Test duplicate insertions.

### Problem 14. Token Budget Validation

Create a table containing:

```text
input_tokens
output_tokens
system_tokens
context_limit
```

Ensure:

- No token count is negative.
- Context limit is positive.
- Total tokens cannot exceed the context limit.
- None of the fields accept NULL.

### Problem 15. Database Integrity Testing

Create 15 intentionally invalid INSERT statements covering:

- Duplicate primary keys
- Duplicate unique values
- Invalid foreign keys
- Missing mandatory fields
- Negative costs
- Invalid timestamps
- Invalid status values
- Empty prompts
- Token limit violations

Identify which constraint or data type rejects each statement. Run failing statements independently.

---

# 16. Interview Questions

1. What is a database constraint?
2. What is referential integrity?
3. What is the difference between PRIMARY KEY and UNIQUE?
4. Can a table have multiple primary keys?
5. Can a foreign key contain NULL?
6. Can a foreign key reference a UNIQUE column?
7. What is the difference between candidate and super keys?
8. What is a composite primary key?
9. What is the difference between natural and surrogate keys?
10. Does UNIQUE allow multiple NULL values?
11. What is the difference between CASCADE and RESTRICT?
12. Does PostgreSQL automatically index foreign keys?
13. Can a CHECK constraint accept NULL?
14. Why are named constraints useful?
15. How would you prevent duplicate API billing requests?

**Notes:** `06-constraints-and-keys.md`

**Practice:** `06-constraints-and-keys-practice.sql`


## Study Priority

| Topic | Priority |
|---|---|
| Primary Key | Very High |
| Foreign Key | Very High |
| UNIQUE | Very High |
| CHECK | Very High |
| NOT NULL | Very High |
| Referential integrity | Very High |
| Foreign key actions | High |
| Composite keys | High |
| Named constraints | High |
| Candidate and super keys | Medium |
| EXCLUDE constraints | Low for now |

**Key takeaway:** A well-designed database should reject invalid data automatically. This becomes especially important in AI applications handling billing, token usage, chat history, model configurations and automated agent operations.
