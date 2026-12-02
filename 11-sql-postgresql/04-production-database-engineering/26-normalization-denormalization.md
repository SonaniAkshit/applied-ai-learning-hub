# 26. Normalization and Denormalization

**Module 04 — Production Database Engineering**

## 1. What is Normalization?

Normalization is the process of organizing database tables to reduce unnecessary data duplication, prevent anomalies and maintain data integrity.

### Main Objectives

- Reduce data redundancy.
- Prevent inconsistent information.
- Improve data integrity.
- Simplify database maintenance.
- Establish meaningful relationships.

**AI use cases:** User management, AI model registries, conversation history, token billing and RAG document storage.

---

# 2. What is Data Redundancy?

Data redundancy means unnecessarily storing the same information multiple times.

### Unnormalized Example

| Request ID | Username | Email | Model | Provider | Tokens |
|---:|---|---|---|---|---:|
| 1 | Akshit | a@example.com | GPT | OpenAI | 500 |
| 2 | Akshit | a@example.com | GPT | OpenAI | 700 |
| 3 | Rahul | r@example.com | Llama | Meta | 300 |
| 4 | Akshit | a@example.com | Gemini | Google | 400 |

### Problems

- Akshit's information is repeated three times.
- Provider information is duplicated.
- Updating an email requires changing multiple records.
- Deleting a request could accidentally remove important information.

---

# 3. Database Anomalies

An anomaly is an unwanted inconsistency caused by poor database design.

## 3.1 Insertion Anomaly

Unable to insert information without unrelated information.

**Example:** A new AI model cannot be registered until somebody makes an API request.

## 3.2 Update Anomaly

The same information must be updated in multiple records.

**Example:** Akshit changes his email, but only two of his three records are updated.

## 3.3 Deletion Anomaly

Deleting one record accidentally removes other useful information.

**Example:** Deleting the last Llama request also removes the only stored information about that model.

| Anomaly | Problem |
|---|---|
| Insertion | Cannot independently insert data |
| Update | Inconsistent duplicate values |
| Deletion | Accidental information loss |

---

# 4. Functional Dependency

A functional dependency exists when one attribute or combination of attributes uniquely determines another attribute.

### Representation

```text
user_id → username, email

model_id → model_name, provider

request_id → user_id, model_id, tokens
```

### Example

| user_id | username | email |
|---:|---|---|
| 101 | Akshit | a@example.com |
| 102 | Rahul | r@example.com |

```text
user_id → username
user_id → email
```

Assuming each user ID has exactly one current username and email, knowing the user ID determines both values.

### Important Terminology

| Term | Meaning |
|---|---|
| Determinant | Attribute(s) determining another attribute |
| Dependent | Attribute determined by another attribute |
| Candidate key | Minimal set of attributes uniquely identifying a row |
| Prime attribute | Attribute belonging to a candidate key |
| Non-prime attribute | Attribute belonging to no candidate key |

---

# 5. Normal Forms

| Normal Form | Main Requirement |
|---|---|
| 1NF | Atomic values and no repeating groups |
| 2NF | Remove partial dependencies |
| 3NF | Remove problematic transitive dependencies |
| BCNF | Every non-trivial determinant must be a superkey |
| 4NF | Remove problematic multivalued dependencies |
| 5NF | Remove problematic join dependencies |

For AI Engineering interviews and practical development, prioritize **1NF, 2NF, 3NF and BCNF**.

---

# 6. First Normal Form (1NF)

A table is in First Normal Form when each attribute holds a single value from its domain and repeating groups are eliminated.

## Before 1NF

| user_id | username | models_used |
|---:|---|---|
| 101 | Akshit | GPT, Llama, Gemini |
| 102 | Rahul | GPT, Gemini |

Multiple model names are stored inside one text field.

## After 1NF

| user_id | username | model_name |
|---:|---|---|
| 101 | Akshit | GPT |
| 101 | Akshit | Llama |
| 101 | Akshit | Gemini |
| 102 | Rahul | GPT |
| 102 | Rahul | Gemini |

Each row now represents one user-model association.

### SQL Implementation

```sql
CREATE SCHEMA IF NOT EXISTS normalization;
```

```sql
CREATE TABLE normalization.user_models_1nf (

    user_id INT,

    username TEXT NOT NULL,

    model_name TEXT,

    PRIMARY KEY (user_id, model_name)
);
```

**Important:** PostgreSQL arrays and JSONB have legitimate uses. When individual elements require relationships, foreign keys or independent updates, separate tables are usually preferable.

---

# 7. Second Normal Form (2NF)

A table is in 2NF when:

- It satisfies 1NF.
- Every non-prime attribute depends on the whole of each candidate key, with no partial dependency.

## What is Partial Dependency?

A partial dependency occurs when a non-prime attribute depends on only part of a composite candidate key.

### Before 2NF

| user_id | model_id | username | model_name | total_tokens |
|---:|---:|---|---|---:|
| 101 | 1 | Akshit | GPT | 1200 |
| 101 | 2 | Akshit | Llama | 500 |
| 102 | 1 | Rahul | GPT | 800 |

### Composite Primary Key

```text
(user_id, model_id)
```

### Dependencies

```text
user_id             → username
model_id            → model_name
(user_id, model_id) → total_tokens
```

`username` and `model_name` depend on only part of the composite key.

## After 2NF

### Users Table

| user_id | username |
|---:|---|
| 101 | Akshit |
| 102 | Rahul |

### Models Table

| model_id | model_name |
|---:|---|
| 1 | GPT |
| 2 | Llama |

### User Usage Table

| user_id | model_id | total_tokens |
|---:|---:|---:|
| 101 | 1 | 1200 |
| 101 | 2 | 500 |
| 102 | 1 | 800 |

### SQL Implementation

```sql
CREATE TABLE normalization.users (

    user_id INT PRIMARY KEY,

    username TEXT NOT NULL
);
```

```sql
CREATE TABLE normalization.models (

    model_id INT PRIMARY KEY,

    model_name TEXT NOT NULL
);
```

```sql
CREATE TABLE normalization.user_usage (

    user_id INT REFERENCES
        normalization.users(user_id),

    model_id INT REFERENCES
        normalization.models(model_id),

    total_tokens BIGINT NOT NULL
        CHECK (total_tokens >= 0),

    PRIMARY KEY (user_id, model_id)
);
```

---

# 8. Third Normal Form (3NF)

A table is in 3NF when it satisfies 2NF and avoids problematic dependencies between non-key attributes.

### Formal Rule

For every non-trivial functional dependency `X → A`, at least one condition must hold:

- X is a superkey.
- A is a prime attribute.

## What is Transitive Dependency?

A transitive dependency occurs when an attribute depends indirectly on a key through another attribute.

```text
A → B
B → C

Therefore:

A → C
```

## Before 3NF

| model_id | model_name | provider_id | provider_name |
|---:|---|---:|---|
| 1 | GPT | 101 | OpenAI |
| 2 | Llama | 102 | Meta |
| 3 | Gemini | 103 | Google |
| 4 | GPT-mini | 101 | OpenAI |

### Dependency

```text
model_id → provider_id → provider_name
```

The provider name depends on the provider ID.

## After 3NF

### Providers Table

| provider_id | provider_name |
|---:|---|
| 101 | OpenAI |
| 102 | Meta |
| 103 | Google |

### Models Table

| model_id | model_name | provider_id |
|---:|---|---:|
| 1 | GPT | 101 |
| 2 | Llama | 102 |
| 3 | Gemini | 103 |
| 4 | GPT-mini | 101 |

### SQL Implementation

```sql
CREATE TABLE normalization.providers (

    provider_id INT PRIMARY KEY,

    provider_name TEXT UNIQUE NOT NULL
);
```

```sql
ALTER TABLE normalization.models

ADD COLUMN provider_id INT

REFERENCES normalization.providers(provider_id);
```

---

# 9. BCNF — Boyce-Codd Normal Form

BCNF is a stricter version of 3NF.

### Rule

For every non-trivial functional dependency:

```text
X → Y
```

X must be a superkey.

## Example

Consider a training allocation table.

| Student | Course | Instructor |
|---|---|---|
| Akshit | Python | Rahul |
| Priya | SQL | Neha |
| Aman | Python | Rahul |

### Business Rules

- A student has one instructor per course.
- Each instructor teaches exactly one course.
- A course can have multiple instructors.

### Functional Dependencies

```text
(Student, Course) → Instructor

Instructor → Course
```

Candidate keys:

```text
(Student, Course)
(Student, Instructor)
```

`Instructor → Course` violates BCNF because Instructor alone is not a superkey.

## After BCNF

### Instructor-Course Table

| Instructor | Course |
|---|---|
| Rahul | Python |
| Neha | SQL |

### Student-Instructor Table

| Student | Instructor |
|---|---|
| Akshit | Rahul |
| Priya | Neha |
| Aman | Rahul |

This decomposition removes the BCNF violation. However, enforcing one instructor per student-course combination may require additional validation across the decomposed tables.

---

# 10. 1NF vs 2NF vs 3NF vs BCNF

| Feature | 1NF | 2NF | 3NF | BCNF |
|---|---|---|---|---|
| Atomic values | Yes | Yes | Yes | Yes |
| Removes partial dependencies | No guarantee | Yes | Yes | Yes |
| Removes problematic transitive dependencies | No guarantee | No guarantee | Yes | Yes |
| Every non-trivial determinant is a superkey | No guarantee | No guarantee | No guarantee | Yes |

### Easy Memory Trick

```text
1NF  → One value per attribute
2NF  → Depend on the whole key
3NF  → Avoid indirect non-key dependencies
BCNF → Every determinant must be a superkey
```

---

# 11. Fourth and Fifth Normal Forms

## 4NF — Fourth Normal Form

Handles independent multivalued dependencies.

### Example

A model supports multiple languages and multiple tasks independently.

| Model | Language | Task |
|---|---|---|
| GPT | English | Translation |
| GPT | English | Summarization |
| GPT | Hindi | Translation |
| GPT | Hindi | Summarization |

Separate the independent facts into:

```text
Model_Languages
    model_id
    language

Model_Tasks
    model_id
    task
```

## 5NF — Fifth Normal Form

Handles complex join dependencies where a relation can be losslessly reconstructed from smaller relations.

**Priority:** Understand the basic definitions for now. Detailed 4NF and 5NF theory has lower priority for your current AI Engineering preparation.

---

# 12. Denormalization

Denormalization intentionally introduces redundancy or precomputed data to improve specific read operations.

### Why Use Denormalization?

- Reduce repeated expensive JOINs.
- Improve analytical query performance.
- Reduce dashboard response time.
- Precompute frequently requested metrics.
- Support read-heavy applications.

## Normalized Database

```text
Users
    ↓
API Requests
    ↓
AI Models
    ↓
Providers
```

A report may require multiple JOINs and aggregate calculations.

## Denormalized Reporting Table

```text
Daily Usage Summary

user_id
request_date
total_requests
total_tokens
total_cost
average_latency
```

The application can retrieve precomputed metrics directly.

---

# 13. Practical Denormalization Using Materialized Views

Use `practice.join_users` and `practice.join_requests` from Topic 11.

## Step 1. Normalized Query

```sql
SELECT
    u.user_id,
    u.username,

    COUNT(r.request_id) AS total_requests,

    COALESCE(SUM(r.tokens), 0) AS total_tokens,

    COALESCE(SUM(r.cost), 0) AS total_cost

FROM practice.join_users AS u

LEFT JOIN practice.join_requests AS r
    ON u.user_id = r.user_id

GROUP BY u.user_id, u.username;
```

## Step 2. Create Precomputed Summary

```sql
CREATE MATERIALIZED VIEW
    normalization.user_usage_summary AS

SELECT
    u.user_id,
    u.username,

    COUNT(r.request_id) AS total_requests,

    COALESCE(SUM(r.tokens), 0) AS total_tokens,

    COALESCE(SUM(r.cost), 0) AS total_cost

FROM practice.join_users AS u

LEFT JOIN practice.join_requests AS r
    ON u.user_id = r.user_id

GROUP BY u.user_id, u.username;
```

## Step 3. Retrieve Summary

```sql
SELECT *
FROM normalization.user_usage_summary
ORDER BY total_tokens DESC, user_id;
```

### Expected Output

| Username | Requests | Tokens | Cost |
|---|---:|---:|---:|
| Akshit | 2 | 1200 | 0.012 |
| Priya | 1 | 400 | 0.004 |
| Rahul | 1 | 300 | 0.003 |
| Neha | 0 | 0 | 0 |
| Aman | 0 | 0 | 0 |

## Step 4. Refresh Summary

```sql
REFRESH MATERIALIZED VIEW
    normalization.user_usage_summary;
```

The normalized tables remain the source of truth. The materialized view provides a precomputed reporting layer.

---

# 14. Normalization vs Denormalization

**Important interview question.**

| Feature | Normalization | Denormalization |
|---|---|---|
| Data redundancy | Reduced | Intentionally introduced |
| Data consistency | Easier to maintain | Requires synchronization |
| Storage | Generally lower | Generally higher |
| JOIN requirements | Often more | Often fewer |
| Read performance | Query-dependent | Can improve targeted reads |
| Write complexity | Generally lower | Can increase |
| Maintenance | Usually simpler | Requires additional logic |
| Common workload | Transaction processing | Read-heavy analytics |

**Production rule:** Start with a normalized design and denormalize specific workloads after measuring performance bottlenecks.

---

# 15. OLTP vs OLAP

| Feature | OLTP | OLAP |
|---|---|---|
| Full form | Online Transaction Processing | Online Analytical Processing |
| Purpose | Daily application operations | Analytics and reporting |
| Operations | INSERT, UPDATE, DELETE | Complex SELECT queries |
| Data | Operational | Often historical |
| Design | Usually normalized | Often dimensional or denormalized |
| AI example | Saving chat messages | Monthly token usage analysis |

### AI Platform Architecture

```text
AI Application
      ↓
Operational Database (OLTP)
      ↓
Data Transformation
      ↓
Analytics Tables (OLAP)
      ↓
Monitoring Dashboard
```

---

# 16. Production AI Database Design

## Recommended Normalized Structure

```text
Providers
    └── Models
          └── Model Versions
                └── Evaluations

Users
    ├── Conversations
    │       └── Messages
    ├── API Requests
    ├── Subscriptions
    └── Payments

Documents
    └── Document Chunks
            └── Embeddings
```

## Recommended Denormalized Reporting Layer

| Reporting Object | Purpose |
|---|---|
| `daily_token_summary` | Daily token usage |
| `monthly_billing_summary` | Monthly API spending |
| `model_performance_summary` | Model evaluation dashboard |
| `user_activity_summary` | User engagement analytics |
| `rag_processing_summary` | Document processing status |

### Important Design Decisions

- Store model configuration separately from individual predictions.
- Maintain model versions for reproducibility.
- Preserve historical billing prices when pricing changes.
- Avoid duplicating complete documents unnecessarily.
- Store frequently queried metadata in appropriate indexed columns.
- Use current transactional data for balance validation.

Historical prices and model-version snapshots can represent legitimate historical facts. Removing them solely to reduce duplication can make past billing or evaluations impossible to reproduce.

---

# 17. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| Assuming more tables automatically mean better design | Identify actual functional dependencies |
| Adding an ID and assuming the table is normalized | Examine all candidate keys and dependencies |
| Confusing partial and transitive dependencies | Identify the determinant of each attribute |
| Normalizing everything into excessive tables | Consider maintainability and query requirements |
| Denormalizing without benchmarks | Measure performance first |
| Using stale summaries for billing | Query authoritative transactional records |
| Storing duplicate calculated metrics manually | Use generated columns or maintained summaries |
| Assuming every 3NF table satisfies BCNF | Check every non-trivial determinant |

---

# 18. Practice Problems

## 🟢 Beginner

1. Define normalization and denormalization.
2. Identify redundant data in a student database.
3. Explain insertion, update and deletion anomalies.
4. Identify functional dependencies in a users table.
5. Convert a table containing multiple phone numbers into 1NF.
6. Identify partial dependencies in a composite-key table.
7. Identify transitive dependencies in an employee table.
8. Explain the difference between 3NF and BCNF.

---

## 🟡 Intermediate

### Problem 9. Student Course Database

Consider the following table.

| student_id | student_name | course_id | course_name | instructor | marks |
|---:|---|---:|---|---|---:|
| 1 | Akshit | 101 | Python | Rahul | 90 |
| 1 | Akshit | 102 | SQL | Neha | 95 |
| 2 | Priya | 101 | Python | Rahul | 88 |

Assume every course has one instructor and every student receives one mark per course.

Tasks:

- Identify the candidate key.
- Identify functional dependencies.
- Identify partial dependencies.
- Convert the table into 2NF and 3NF.
- Create PostgreSQL tables.
- Reconstruct the original table using JOINs.

### Problem 10. AI Model Database

```text
model_id
model_name
provider_id
provider_name
provider_country
model_version
release_date
accuracy
```

Assume release date and accuracy belong to a specific model version.

Tasks:

- Identify functional dependencies.
- Remove redundancy.
- Create separate provider, model and version tables.
- Define primary and foreign keys.
- Reconstruct the original dataset.

### Problem 11. E-commerce Database

```text
order_id
customer_id
customer_name
customer_email
product_id
product_name
unit_price_at_purchase
quantity
```

Assume a product occurs once per order.

Normalize into:

- Customers
- Orders
- Products
- Order items

Preserve the historical purchase price.

---

## 🔴 Advanced

### Problem 12. AI Chatbot Normalization

Given a single table containing:

```text
request_id
user_id
username
email
conversation_id
conversation_title
model_id
model_name
provider_name
input_tokens
output_tokens
cost
latency
request_time
```

Tasks:

- Identify functional dependencies.
- Identify insertion, update and deletion anomalies.
- Normalize the database into 3NF.
- Define all relationships.
- Create database constraints.
- Write queries to reconstruct the complete request history.

### Problem 13. RAG Database Normalization

Design a normalized database containing:

- Users
- Documents
- Document versions
- Document chunks
- Embeddings
- Embedding models
- Tags
- Document-tag mappings

Requirements:

- Prevent duplicate embeddings for the same chunk and model version.
- Maintain document version history.
- Avoid duplicate tag definitions.
- Support multiple embedding models.
- Track processing status.

### Problem 14. Normalization Performance Benchmark

Create a dataset of 100,000 simulated API requests.

Compare:

1. A normalized schema using JOINs.
2. A denormalized reporting table.
3. A materialized view.
4. An indexed materialized view.

Measure:

- Query execution time.
- Storage consumption.
- Insert performance.
- Update complexity.
- Data freshness.
- Refresh duration.

Use the following commands:

```sql
EXPLAIN ANALYZE
SELECT ...;
```

```sql
SELECT pg_size_pretty(
    pg_total_relation_size('schema_name.table_name')
);
```

---

# 19. Interview Questions

1. What is database normalization?
2. Why do we normalize databases?
3. What is data redundancy?
4. Explain the three database anomalies.
5. What is functional dependency?
6. What is partial dependency?
7. What is transitive dependency?
8. Explain 1NF, 2NF and 3NF with examples.
9. What is the difference between 3NF and BCNF?
10. Can a table satisfy 3NF but violate BCNF?
11. What is a lossless decomposition?
12. What is dependency preservation?
13. What is denormalization?
14. When should you denormalize a database?
15. What is the difference between OLTP and OLAP?
16. Does normalization always improve performance?
17. How would you normalize an AI chatbot database?
18. How would you optimize a read-heavy AI analytics dashboard?

**Notes:** `26-normalization-denormalization.md`

**Practice:** `26-normalization-practice.sql`

**Mini-project:** `26-ai-database-normalization.sql`

## Study Priority

| Topic | Priority |
|---|---|
| Functional dependencies | Very High |
| Database anomalies | Very High |
| 1NF, 2NF and 3NF | Very High |
| Normalization vs denormalization | Very High |
| Practical database design | Very High |
| BCNF | High |
| OLTP vs OLAP | High |
| Lossless decomposition | Medium |
| 4NF and 5NF | Low |

**Key takeaway:** For production AI applications, build a reliable normalized database first. Introduce denormalized reporting tables and materialized views when performance measurements justify them.