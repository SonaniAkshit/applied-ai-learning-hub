# 03. Databases, Schemas, Tables and Data Types

## 1. Database

A database is an organized collection of data containing schemas, tables, views, functions and other database objects.

### PostgreSQL Hierarchy

```text
PostgreSQL Server
    └── Database (ai_engineering)
         ├── Schema (public)
         ├── Schema (chatbot)
         │    ├── users
         │    └── conversations
         └── Schema (analytics)
              ├── token_usage
              └── model_metrics
```

### Create Database

```sql
CREATE DATABASE ai_engineering;
```

Skip this command if you created the database in the previous lesson.

### List All Databases

```sql
SELECT datname
FROM pg_database;
```

### Check Current Database

```sql
SELECT current_database();
```

### Rename Database

```sql
ALTER DATABASE old_database
RENAME TO new_database;
```

### Delete Database

```sql
DROP DATABASE database_name;
```

**Warning:** `DROP DATABASE` permanently removes the database and its contents. You must connect to another database before dropping or renaming the current database.

---

# 2. Schema

A schema is a logical namespace inside a database that organizes tables, views, functions and other objects.

### Why Use Schemas?

- Organize related tables.
- Avoid naming conflicts.
- Manage access permissions.
- Separate application components.

PostgreSQL commonly uses `public` as the default schema.

## 2.1 Create Schema

```sql
CREATE SCHEMA chatbot;
```

```sql
CREATE SCHEMA IF NOT EXISTS analytics;
```

## 2.2 List Schemas

```sql
SELECT schema_name
FROM information_schema.schemata;
```

## 2.3 Check Current Schema

```sql
SELECT current_schema();
```

## 2.4 Search Path

The search path determines where PostgreSQL looks for objects when a schema name is omitted.

```sql
SHOW search_path;
```

Typical default output:

```text
"$user", public
```

```sql
SET search_path TO chatbot, public;
```

PostgreSQL searches these schemas in order until it finds a matching object. [postgresql.org](https://www.postgresql.org/docs/current/ddl-schemas.html?utm_source=chatgpt.com)

### Schema-Qualified Names

```sql
SELECT * FROM chatbot.users;
```

```sql
SELECT * FROM analytics.users;
```

Both tables can have the same name because they belong to different schemas.

### Reset Search Path

```sql
RESET search_path;
```

---

# 3. Tables

A table stores structured data in rows and columns.

- **Row:** Individual record.
- **Column:** Individual attribute.
- **Data type:** Determines the kind of value a column accepts.
- **Constraint:** Enforces data integrity rules.

## 3.1 Create Table

### Syntax

```sql
CREATE TABLE schema_name.table_name (
    column_name data_type constraints
);
```

### Example

```sql
CREATE TABLE chatbot.users (
    user_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

## 3.2 Insert Sample Data

```sql
INSERT INTO chatbot.users (full_name, email)
VALUES
    ('Akshit', 'akshit@example.com'),
    ('Rahul', 'rahul@example.com'),
    ('Priya', 'priya@example.com');
```

## 3.3 Retrieve Data

```sql
SELECT user_id, full_name, email, is_active
FROM chatbot.users
ORDER BY user_id;
```

| user_id | full_name | email | is_active |
|---:|---|---|---|
| 1 | Akshit | akshit@example.com | true |
| 2 | Rahul | rahul@example.com | true |
| 3 | Priya | priya@example.com | true |

## 3.4 List All Tables

```sql
SELECT table_schema, table_name
FROM information_schema.tables
WHERE table_schema = 'chatbot';
```

## 3.5 View Table Structure

```sql
SELECT
    column_name,
    data_type,
    is_nullable,
    column_default
FROM information_schema.columns
WHERE table_schema = 'chatbot'
  AND table_name = 'users'
ORDER BY ordinal_position;
```

---

# 4. Modifying Tables

### Add Column

```sql
ALTER TABLE chatbot.users
ADD COLUMN city VARCHAR(100);
```

### Rename Column

```sql
ALTER TABLE chatbot.users
RENAME COLUMN city TO location;
```

### Change Data Type

```sql
ALTER TABLE chatbot.users
ALTER COLUMN location TYPE TEXT;
```

### Delete Column

```sql
ALTER TABLE chatbot.users
DROP COLUMN location;
```

### Rename Table

```sql
ALTER TABLE chatbot.users
RENAME TO app_users;
```

### Delete Table

```sql
DROP TABLE table_name;
```

Treat these as independent syntax examples. Keep the original `chatbot.users` table for the following exercises.

---

# 5. PostgreSQL Data Types

A data type defines the kind of value a column can store and the operations supported on that value.

## 5.1 Numeric Data Types

| Data Type | Storage | Use Case |
|---|---:|---|
| `SMALLINT` | 2 bytes | Small integer values |
| `INTEGER` / `INT` | 4 bytes | Counts and quantities |
| `BIGINT` | 8 bytes | Large IDs and token counts |
| `NUMERIC(p,s)` | Variable | Exact decimal values |
| `DECIMAL(p,s)` | Variable | Financial calculations |
| `REAL` | 4 bytes | Approximate decimal values |
| `DOUBLE PRECISION` | 8 bytes | Scientific calculations |

### Integer Ranges

| Data Type | Range |
|---|---|
| SMALLINT | -32,768 to 32,767 |
| INTEGER | Approximately ±2.14 billion |
| BIGINT | Approximately ±9.22 quintillion |

### Example

```sql
CREATE TABLE analytics.model_stats (
    model_id BIGINT,
    total_requests INTEGER,
    accuracy NUMERIC(5,2),
    api_cost NUMERIC(12,6),
    similarity_score DOUBLE PRECISION
);
```

### Understanding NUMERIC(p,s)

```sql
NUMERIC(5,2)
```

- Precision `5` means five total digits.
- Scale `2` means two digits after the decimal.

| Value | Stored Result |
|---:|---|
| 95.50 | 95.50 |
| 100.00 | 100.00 |
| 999.99 | 999.99 |
| 12.345 | 12.35 |
| 1000.00 | Error |

PostgreSQL rounds excess fractional digits before checking whether the value exceeds the available integer digits. [postgresql.org](https://www.postgresql.org/docs/current/datatype-numeric.html?utm_source=chatgpt.com)

**Production tip:** Use `NUMERIC` for API billing and financial calculations where exact decimal arithmetic matters.

---

## 5.2 Character Data Types

| Data Type | Description | Use Case |
|---|---|---|
| `CHAR(n)` | Fixed-length, space-padded | Fixed-length codes |
| `VARCHAR(n)` | Variable length with limit | Names, titles |
| `TEXT` | Variable length without declared limit | Prompts, documents, responses |

```sql
CREATE TABLE chatbot.messages (
    message_id BIGINT,
    language_code CHAR(2),
    sender_name VARCHAR(100),
    message_content TEXT
);
```

**Recommendation:** Use `TEXT` for LLM prompts and responses. Use `VARCHAR(n)` when a length restriction serves a business requirement.

---

## 5.3 Boolean Data Type

Stores logical values.

```sql
BOOLEAN
```

Possible states:

- `TRUE`
- `FALSE`
- `NULL` (unknown)

```sql
CREATE TABLE chatbot.settings (
    streaming_enabled BOOLEAN DEFAULT TRUE,
    memory_enabled BOOLEAN DEFAULT FALSE
);
```

---

## 5.4 Date and Time Data Types

| Data Type | Example | Use Case |
|---|---|---|
| `DATE` | `2026-12-21` | Registration date |
| `TIME` | `10:30:00` | Time of day |
| `TIMESTAMP` | `2026-12-21 10:30:00` | Local date and time |
| `TIMESTAMPTZ` | `2026-12-21 10:30:00+05:30` | Global application events |
| `INTERVAL` | `2 hours` | Duration |

```sql
SELECT CURRENT_DATE;
```

```sql
SELECT CURRENT_TIME;
```

```sql
SELECT CURRENT_TIMESTAMP;
```

### Date Arithmetic

```sql
SELECT CURRENT_DATE + 7;
```

```sql
SELECT NOW() + INTERVAL '30 days';
```

### TIMESTAMP vs TIMESTAMPTZ

| TIMESTAMP | TIMESTAMPTZ |
|---|---|
| Stores date and time without timezone | Represents an absolute instant |
| Useful for local wall-clock values | Useful for global application events |
| No timezone conversion | Displayed according to session timezone |

`TIMESTAMPTZ` does not preserve the original timezone name or offset. [postgresql.org](https://www.postgresql.org/docs/current/datatype-datetime.html?utm_source=chatgpt.com)

**Production recommendation:** Use `TIMESTAMPTZ` for request timestamps, chat history, logs and model execution events.

---

## 5.5 UUID

UUID stands for Universally Unique Identifier.

It is useful for distributed applications, request IDs, document IDs and session IDs.

```sql
SELECT gen_random_uuid();
```

Example output:

```text
550e8400-e29b-41d4-a716-446655440000
```

```sql
CREATE TABLE chatbot.sessions (
    session_id UUID PRIMARY KEY
        DEFAULT gen_random_uuid(),

    created_at TIMESTAMPTZ
        DEFAULT CURRENT_TIMESTAMP
);
```

### BIGINT vs UUID

| BIGINT | UUID |
|---|---|
| 8 bytes | 16 bytes |
| Often sequential | Can be randomly generated |
| Compact indexes | Larger indexes |
| Internal record IDs | Distributed and public-facing identifiers |

---

## 5.6 JSON and JSONB

Store semi-structured JSON data.

**AI use cases:**

- Model configurations
- API responses
- Document metadata
- Tool arguments
- LLM evaluation results

```sql
CREATE TABLE chatbot.model_configs (
    model_id INT,
    config JSONB
);
```

```sql
INSERT INTO chatbot.model_configs
VALUES (
    1,
    '{
        "temperature": 0.7,
        "max_tokens": 1024,
        "stream": true
    }'
);
```

### Extract JSON Value

```sql
SELECT config ->> 'temperature'
FROM chatbot.model_configs;
```

```text
0.7
```

### JSON vs JSONB

| JSON | JSONB |
|---|---|
| Stores original JSON text | Stores decomposed binary representation |
| Preserves formatting and key order | Does not preserve original formatting |
| Requires reparsing for processing | Generally faster for repeated processing |
| Limited indexing options | Supports specialized indexes |

**Recommendation:** Prefer `JSONB` for searchable AI metadata and configurations.

---

## 5.7 Array Data Type

Stores multiple values of the same element type in a single column.

```sql
CREATE TABLE chatbot.documents (
    document_id INT,
    title TEXT,
    tags TEXT[]
);
```

```sql
INSERT INTO chatbot.documents
VALUES (
    1,
    'Introduction to AI',
    ARRAY['Python', 'AI', 'ML']
);
```

### Access Array Element

```sql
SELECT tags[1]
FROM chatbot.documents;
```

```text
Python
```

PostgreSQL arrays normally use one-based indexing.

---

## 5.8 Binary Data Type

`BYTEA` stores raw binary data.

```sql
CREATE TABLE chatbot.files (
    file_id INT,
    file_name TEXT,
    file_data BYTEA
);
```

For large AI documents, images, videos and model files, consider object storage with database references.

---

# 6. Auto-Incrementing IDs

## SERIAL

Traditional PostgreSQL approach.

```sql
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    name TEXT
);
```

## Identity Column

Modern SQL-standard approach.

```sql
CREATE TABLE customers (
    customer_id BIGINT
        GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    name TEXT NOT NULL
);
```

| Identity Type | Behaviour |
|---|---|
| `GENERATED ALWAYS` | Automatically generates values by default and restricts explicit inserts |
| `GENERATED BY DEFAULT` | Allows explicitly supplied values |

**Recommendation:** Prefer identity columns when designing new tables with automatically generated integer IDs.

---

# 7. NULL and Default Values

## NULL

Represents missing, unknown or unavailable data.

```sql
SELECT NULL IS NULL;
```

```text
true
```

### NULL vs Zero vs Empty String

| Value | Meaning |
|---|---|
| `NULL` | Missing or unknown |
| `0` | Known numeric zero |
| `''` | Empty text |
| `FALSE` | Known Boolean false |

### Default Values

```sql
CREATE TABLE chatbot.accounts (
    account_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    credits NUMERIC(10,2) DEFAULT 100.00,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

A default applies when the column is omitted or `DEFAULT` is explicitly specified. Supplying `NULL` does not automatically trigger the default.

---

# 8. Type Casting

Type casting converts a value from one data type into another.

### Using CAST()

```sql
SELECT CAST('100' AS INTEGER);
```

```sql
SELECT CAST('2026-12-21' AS DATE);
```

### PostgreSQL Short Syntax

```sql
SELECT '100'::INTEGER;
```

```sql
SELECT '0.95'::NUMERIC;
```

```sql
SELECT 100::TEXT;
```

### Common Interview Problem

```sql
SELECT 5 / 2;
```

```text
2
```

```sql
SELECT 5::NUMERIC / 2;
```

```text
2.5000000000000000
```

Integer division truncates the fractional part.

---

# 9. Production AI Database Design

## Example: LLM Request Tracking Table

```sql
CREATE TABLE analytics.llm_requests (

    request_id UUID PRIMARY KEY
        DEFAULT gen_random_uuid(),

    user_id BIGINT NOT NULL
        REFERENCES chatbot.users(user_id),

    model_name TEXT NOT NULL,

    prompt TEXT NOT NULL,

    response TEXT,

    input_tokens INTEGER NOT NULL
        CHECK (input_tokens >= 0),

    output_tokens INTEGER
        CHECK (output_tokens >= 0),

    cost_usd NUMERIC(14,8)
        CHECK (cost_usd >= 0),

    latency_ms INTEGER
        CHECK (latency_ms >= 0),

    success BOOLEAN NOT NULL,

    metadata JSONB DEFAULT '{}'::JSONB,

    created_at TIMESTAMPTZ NOT NULL
        DEFAULT CURRENT_TIMESTAMP
);
```

### Insert Sample Request

```sql
INSERT INTO analytics.llm_requests (
    user_id,
    model_name,
    prompt,
    response,
    input_tokens,
    output_tokens,
    cost_usd,
    latency_ms,
    success,
    metadata
)
VALUES (
    1,
    'demo-model',
    'Explain machine learning',
    'Machine learning learns patterns from data.',
    120,
    80,
    0.00150000,
    450,
    TRUE,
    '{"temperature": 0.7}'
);
```

### Calculate Total Token Usage

```sql
SELECT
    model_name,
    input_tokens + output_tokens AS total_tokens,
    cost_usd,
    latency_ms
FROM analytics.llm_requests;
```

| model_name | total_tokens | cost_usd | latency_ms |
|---|---:|---:|---:|
| demo-model | 200 | 0.00150000 | 450 |

For production systems, establish appropriate privacy and retention controls before storing raw prompts and responses.

---

# 10. Data Type Selection Cheat Sheet

| AI Application Field | Recommended Data Type |
|---|---|
| User ID | BIGINT / UUID |
| Request ID | UUID |
| Session ID | UUID |
| Username | VARCHAR(100) |
| Email | TEXT |
| Prompt | TEXT |
| LLM Response | TEXT |
| Token Count | INTEGER |
| Lifetime Token Usage | BIGINT |
| API Cost | NUMERIC(14,8) |
| Confidence Score | DOUBLE PRECISION |
| Request Status | BOOLEAN |
| Latency | INTEGER |
| Model Configuration | JSONB |
| Document Metadata | JSONB |
| Tags | TEXT[] |
| Created At | TIMESTAMPTZ |
| Embeddings | VECTOR(n), using pgvector |

---

# 11. Practice Problems

## 🟢 Beginner

1. Create a database named `ai_learning`.
2. Create three schemas named `users`, `models` and `analytics`.
3. Create a student table containing five appropriate data types.
4. Create a table with an automatically generated primary key.
5. Add a new column to an existing practice table.
6. Rename a column.
7. Change a column's data type.
8. Display all tables belonging to a particular schema.

## 🟡 Intermediate

### Problem 9. AI Model Registry

Create a table named `models.model_registry`.

| Column | Requirement |
|---|---|
| model_id | Auto-generated primary key |
| model_name | Mandatory text |
| model_version | Maximum 30 characters |
| accuracy | Exact decimal percentage |
| latency_ms | Positive integer |
| configuration | JSONB |
| is_active | Default TRUE |
| created_at | Automatic timestamp |

Insert five sample models.

### Problem 10. Document Storage

Create a table containing:

- UUID document ID
- Document title
- Document content
- Source URL
- Array of tags
- JSONB metadata
- Upload timestamp

Insert three documents and retrieve the first tag of each document.

### Problem 11. Type Casting

Convert the following values into appropriate PostgreSQL data types.

```text
'1500'
'0.956'
'2026-12-21'
'true'
'{"model":"Llama"}'
```

### Problem 12. Storage Design

Choose appropriate data types for:

- One billion API requests
- API costs smaller than $0.0001
- Multilingual documents
- Global user login timestamps
- AI model configurations
- Distributed request identifiers

Explain your reasoning.

---

## 🔴 Industry Problem: AI SaaS Database

Design a database for an AI chatbot platform.

### Required Schemas and Tables

```text
ai_saas
    ├── accounts
    │    ├── users
    │    └── subscriptions
    ├── chatbot
    │    ├── conversations
    │    └── messages
    ├── models
    │    └── model_registry
    └── analytics
         ├── token_usage
         └── api_requests
```

### Requirements

- Create four schemas and seven tables.
- Use appropriate PostgreSQL data types.
- Use identity columns and UUIDs where suitable.
- Store model configurations using JSONB.
- Store timestamps using TIMESTAMPTZ.
- Prevent negative token counts.
- Store API costs using exact decimals.
- Establish appropriate relationships.
- Insert at least five sample records per table.

---

# 12. Interview Questions

1. What is the difference between a database, schema and table?
2. Can two tables have the same name in PostgreSQL?
3. What is `search_path`?
4. What is the difference between CHAR, VARCHAR and TEXT?
5. Explain precision and scale in NUMERIC.
6. Why should financial values use NUMERIC instead of floating-point types?
7. What is the difference between TIMESTAMP and TIMESTAMPTZ?
8. What is the difference between JSON and JSONB?
9. When should you use UUID instead of BIGINT?
10. What is the difference between SERIAL and IDENTITY?
11. What is the difference between NULL and an empty string?
12. What is type casting?
13. Which data types would you use to design an LLM request logging table?

---

**Practice:** `03-databases-schemas-tables-practice.sql`

## Study Priority

| Topic | Priority |
|---|---|
| Database and schema management | High |
| Table creation and modification | Very High |
| Data type selection | Very High |
| NUMERIC and precision | Very High |
| TEXT and VARCHAR | Very High |
| TIMESTAMPTZ | Very High |
| JSONB | Very High |
| UUID and identity columns | High |
| Type casting | High |
| Arrays | Medium |
