# 24. Arrays and Advanced PostgreSQL Data Types

**Module 03 — Advanced SQL**

## 1. Quick Overview

PostgreSQL supports advanced data types for storing complex and specialized information.

| Data Type | Purpose | AI Engineering Use Case |
|---|---|---|
| ARRAY | Multiple values of the same type | Document tags |
| JSONB | Semi-structured data | LLM responses |
| UUID | Unique identifiers | Request and session IDs |
| ENUM | Predefined values | Job status |
| RANGE | Range of values | Subscription validity |
| COMPOSITE | Multiple related attributes | Structured predictions |
| DOMAIN | Custom constrained type | Confidence scores |
| BYTEA | Binary data | Small binary files |
| INET | IP addresses | API access logs |
| TSVECTOR | Full-text search | Keyword retrieval |
| VECTOR | Numerical vectors through pgvector | Embeddings |

---

# PART 1 — PostgreSQL Arrays

## 2. What is an Array?

An array stores multiple values of the same data type inside a single column.

### Syntax

```sql
TEXT[]
INTEGER[]
NUMERIC[]
BOOLEAN[]
```

### AI Use Cases

- Document tags
- Supported languages
- Model capabilities
- Classification labels
- Lists of keywords

---

## 3. Create an Array Table

```sql
CREATE TABLE practice.ai_documents (

    document_id INT PRIMARY KEY,

    title TEXT NOT NULL,

    tags TEXT[] NOT NULL DEFAULT '{}',

    supported_languages TEXT[],

    scores NUMERIC[]
);
```

### Insert Records

```sql
INSERT INTO practice.ai_documents
VALUES
(
    1,
    'Python Fundamentals',
    ARRAY['Python', 'Programming', 'AI'],
    ARRAY['English', 'Hindi'],
    ARRAY[0.95, 0.85, 0.90]
),
(
    2,
    'Machine Learning',
    ARRAY['ML', 'Python', 'Statistics'],
    ARRAY['English'],
    ARRAY[0.88, 0.92, 0.96]
),
(
    3,
    'Generative AI',
    ARRAY['AI', 'LLM', 'RAG'],
    ARRAY['English', 'Gujarati'],
    ARRAY[0.97, 0.93, 0.89]
);
```

---

# 4. Accessing Array Elements

## 4.1 First Element

```sql
SELECT
    title,
    tags[1] AS first_tag
FROM practice.ai_documents;
```

| Title | First Tag |
|---|---|
| Python Fundamentals | Python |
| Machine Learning | ML |
| Generative AI | AI |

## 4.2 Array Slicing

```sql
SELECT
    title,
    tags[1:2] AS first_two_tags
FROM practice.ai_documents;
```

## 4.3 Last Element

```sql
SELECT
    title,
    tags[array_upper(tags, 1)] AS last_tag
FROM practice.ai_documents;
```

**Important:** PostgreSQL arrays normally use one-based indexing, while Python lists and JSON arrays use zero-based indexing.

---

# 5. Important Array Functions

| Function | Purpose |
|---|---|
| `array_length(arr, 1)` | Length of first dimension |
| `cardinality(arr)` | Total number of elements |
| `array_append()` | Add element at the end |
| `array_prepend()` | Add element at the beginning |
| `array_remove()` | Remove matching elements |
| `array_replace()` | Replace matching elements |
| `array_position()` | Find first matching position |
| `array_positions()` | Find all matching positions |
| `array_cat()` | Combine arrays |
| `array_to_string()` | Convert array to text |
| `string_to_array()` | Convert text to array |
| `unnest()` | Convert array elements into rows |
| `array_agg()` | Collect rows into an array |

## 5.1 Count Array Elements

```sql
SELECT
    title,
    cardinality(tags) AS total_tags
FROM practice.ai_documents;
```

## 5.2 Append Element

```sql
SELECT array_append(
    ARRAY['Python', 'SQL'],
    'FastAPI'
);
```

```text
{Python,SQL,FastAPI}
```

## 5.3 Remove Element

```sql
SELECT array_remove(
    ARRAY['AI', 'ML', 'Python'],
    'ML'
);
```

```text
{AI,Python}
```

## 5.4 Replace Element

```sql
SELECT array_replace(
    ARRAY['AI', 'ML'],
    'ML',
    'Machine Learning'
);
```

## 5.5 Find Element Position

```sql
SELECT array_position(
    ARRAY['AI', 'ML', 'RAG'],
    'RAG'
);
```

```text
3
```

## 5.6 Convert Array to String

```sql
SELECT
    title,
    array_to_string(tags, ', ') AS tag_list
FROM practice.ai_documents;
```

## 5.7 Convert String to Array

```sql
SELECT string_to_array(
    'Python,SQL,FastAPI',
    ','
);
```

```text
{Python,SQL,FastAPI}
```

### ARRAY_LENGTH vs CARDINALITY

```sql
SELECT
    array_length(ARRAY[]::INT[], 1),
    cardinality(ARRAY[]::INT[]);
```

| array_length | cardinality |
|---|---:|
| NULL | 0 |

---

# 6. Array Operators

| Operator | Meaning |
|---|---|
| `@>` | Contains all specified elements |
| `<@` | Is contained within another array |
| `&&` | Shares at least one element |
| `\|\|` | Concatenates arrays |
| `ANY()` | Matches at least one element |
| `ALL()` | Satisfies comparison against every element |

Array containment ignores duplicate occurrence counts. [postgresql.org](https://www.postgresql.org/docs/current/functions-array.html?utm_source=chatgpt.com)

## 6.1 Contains — `@>`

Find documents containing both AI and RAG.

```sql
SELECT title
FROM practice.ai_documents
WHERE tags @> ARRAY['AI', 'RAG'];
```

```text
Generative AI
```

## 6.2 Overlap — `&&`

Find documents containing Python or RAG.

```sql
SELECT title
FROM practice.ai_documents
WHERE tags && ARRAY['Python', 'RAG'];
```

## 6.3 ANY

```sql
SELECT title
FROM practice.ai_documents
WHERE 'Gujarati' = ANY(supported_languages);
```

```text
Generative AI
```

## 6.4 ALL

Find documents where every score exceeds 0.80, requiring at least one score.

```sql
SELECT title
FROM practice.ai_documents
WHERE cardinality(scores) > 0
  AND 0.80 < ALL(scores);
```

---

# 7. Updating Arrays

## Add a New Tag

```sql
UPDATE practice.ai_documents

SET tags = array_append(tags, 'GenAI')

WHERE document_id = 3
  AND NOT tags @> ARRAY['GenAI'];
```

## Remove a Tag

```sql
UPDATE practice.ai_documents

SET tags = array_remove(tags, 'GenAI')

WHERE document_id = 3;
```

## Update a Specific Element

```sql
BEGIN;

UPDATE practice.ai_documents

SET tags[1] = 'Artificial Intelligence'

WHERE document_id = 3

RETURNING tags;

ROLLBACK;
```

---

# 8. UNNEST and ARRAY_AGG

## 8.1 UNNEST()

Converts array elements into individual rows.

```sql
SELECT
    document_id,
    title,
    UNNEST(tags) AS tag

FROM practice.ai_documents;
```

### Sample Output

| Document ID | Title | Tag |
|---:|---|---|
| 1 | Python Fundamentals | Python |
| 1 | Python Fundamentals | Programming |
| 1 | Python Fundamentals | AI |
| 2 | Machine Learning | ML |
| 2 | Machine Learning | Python |
| 2 | Machine Learning | Statistics |

## 8.2 Tag Frequency Analysis

```sql
SELECT
    tag,
    COUNT(*) AS frequency

FROM practice.ai_documents

CROSS JOIN LATERAL UNNEST(tags) AS t(tag)

GROUP BY tag

ORDER BY frequency DESC, tag;
```

### Expected Output

| Tag | Frequency |
|---|---:|
| AI | 2 |
| Python | 2 |
| LLM | 1 |
| ML | 1 |
| Programming | 1 |
| RAG | 1 |
| Statistics | 1 |

## 8.3 ARRAY_AGG()

Converts multiple rows into an array.

```sql
SELECT
    provider,

    ARRAY_AGG(
        model_name ORDER BY model_name
    ) AS models

FROM practice.models

GROUP BY provider;
```

### UNNEST vs ARRAY_AGG

```text
UNNEST

Array → Individual Rows

ARRAY_AGG

Individual Rows → Array
```

---

# 9. Multidimensional Arrays

PostgreSQL supports arrays containing multiple dimensions.

```sql
SELECT ARRAY[
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
] AS matrix;
```

### Access an Element

```sql
SELECT (
    ARRAY[
        [1, 2, 3],
        [4, 5, 6]
    ]
)[2][3];
```

```text
6
```

### Important AI Engineering Distinction

| PostgreSQL Array | pgvector VECTOR |
|---|---|
| General-purpose collection | Specialized numerical vector |
| Tags, labels, lists | Embeddings |
| Array operators | Vector distance operators |
| GIN indexing for supported array searches | HNSW and IVFFlat similarity indexes |

Use pgvector for dedicated embedding similarity search. We'll cover it in Module 06.

---

# PART 2 — Advanced PostgreSQL Data Types

# 10. UUID

UUID stands for Universally Unique Identifier.

```sql
SELECT gen_random_uuid();
```

Example output:

```text
550e8400-e29b-41d4-a716-446655440000
```

```sql
CREATE TABLE practice.ai_sessions (

    session_id UUID PRIMARY KEY
        DEFAULT gen_random_uuid(),

    username TEXT NOT NULL,

    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

**AI applications:** Request IDs, conversation IDs, document IDs and distributed systems.

---

# 11. ENUM

ENUM defines a custom data type containing a predefined collection of allowed values.

## Create ENUM

```sql
CREATE TYPE practice.job_status AS ENUM (
    'pending',
    'running',
    'completed',
    'failed'
);
```

## Use ENUM in a Table

```sql
CREATE TABLE practice.embedding_jobs (

    job_id BIGINT GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    document_id INT,

    status practice.job_status
        NOT NULL DEFAULT 'pending'
);
```

### Insert Record

```sql
INSERT INTO practice.embedding_jobs (
    document_id,
    status
)
VALUES (101, 'running');
```

### Add New ENUM Value

```sql
ALTER TYPE practice.job_status
ADD VALUE 'cancelled';
```

### ENUM vs CHECK

| ENUM | CHECK |
|---|---|
| Reusable custom type | Constraint on a table |
| Suitable for stable categories | Easier to change when requirements evolve |
| Defined ordering | Uses underlying column type ordering |
| Removing values is difficult | Constraint can be replaced |

---

# 12. RANGE Data Types

Range types store intervals of values.

| Type | Purpose |
|---|---|
| `int4range` | Integer range |
| `int8range` | BIGINT range |
| `numrange` | Numeric range |
| `daterange` | Date range |
| `tsrange` | Timestamp range |
| `tstzrange` | Timestamp with timezone range |

## Example: Subscription Validity

```sql
CREATE TABLE practice.subscriptions (

    user_id INT PRIMARY KEY,

    plan_name TEXT,

    valid_period DATERANGE
);
```

```sql
INSERT INTO practice.subscriptions
VALUES (
    101,
    'Premium',
    '[2026-12-01,2027-01-01)'
);
```

### Boundary Meaning

| Symbol | Meaning |
|---|---|
| `[` | Inclusive start |
| `(` | Exclusive start |
| `]` | Inclusive end |
| `)` | Exclusive end |

The example subscription includes December 1 and excludes January 1.

### Check Subscription Validity

```sql
SELECT *
FROM practice.subscriptions
WHERE valid_period @> DATE '2026-12-21';
```

### Check Overlapping Dates

```sql
SELECT *
FROM practice.subscriptions
WHERE valid_period &&
      DATERANGE('2026-12-15', '2027-01-15');
```

### Extract Range Boundaries

```sql
SELECT
    LOWER(valid_period) AS start_date,
    UPPER(valid_period) AS end_date
FROM practice.subscriptions;
```

---

# 13. DOMAIN

A DOMAIN creates a reusable data type with validation constraints.

### Example: Confidence Score

```sql
CREATE DOMAIN practice.confidence_score
AS NUMERIC(5,4)

CHECK (
    VALUE BETWEEN 0 AND 1
);
```

### Use Domain

```sql
CREATE TABLE practice.prediction_results (

    prediction_id INT PRIMARY KEY,

    label TEXT NOT NULL,

    confidence practice.confidence_score NOT NULL
);
```

### Valid Record

```sql
INSERT INTO practice.prediction_results
VALUES (1, 'Positive', 0.95);
```

### Invalid Record

```sql
INSERT INTO practice.prediction_results
VALUES (2, 'Negative', 1.50);
```

The invalid record violates the domain constraint.

**AI use case:** Reuse probability, confidence and similarity validation rules across multiple tables.

---

# 14. Composite Data Types

A composite type groups multiple related attributes into a single structured value.

```sql
CREATE TYPE practice.prediction_type AS (

    label TEXT,

    confidence NUMERIC,

    latency_ms INT
);
```

```sql
CREATE TABLE practice.inference_results (

    request_id INT PRIMARY KEY,

    prediction practice.prediction_type
);
```

### Insert Data

```sql
INSERT INTO practice.inference_results
VALUES (
    1,
    ROW('Positive', 0.95, 120)
);
```

### Extract Fields

```sql
SELECT
    request_id,
    (prediction).label,
    (prediction).confidence,
    (prediction).latency_ms

FROM practice.inference_results;
```

| Request ID | Label | Confidence | Latency |
|---:|---|---:|---:|
| 1 | Positive | 0.95 | 120 |

---

# 15. BYTEA

Stores binary data.

```sql
CREATE TABLE practice.binary_files (

    file_id INT PRIMARY KEY,

    file_name TEXT,

    file_content BYTEA
);
```

```sql
SELECT convert_to(
    'AI Engineering',
    'UTF8'
);
```

For large datasets, model weights, images and PDFs, object storage with database references is often more practical.

---

# 16. Network Address Types

| Type | Purpose |
|---|---|
| `INET` | IP address or network |
| `CIDR` | Network address block |
| `MACADDR` | MAC address |

```sql
CREATE TABLE practice.api_access_logs (

    request_id UUID DEFAULT gen_random_uuid()
        PRIMARY KEY,

    client_ip INET,

    request_time TIMESTAMPTZ DEFAULT NOW()
);
```

Useful for application monitoring and access auditing. Apply appropriate privacy and retention controls to IP address records.

---

# 17. TSVECTOR and TSQUERY

PostgreSQL provides native full-text search capabilities.

| Type | Purpose |
|---|---|
| `TSVECTOR` | Processed representation of searchable text |
| `TSQUERY` | Search conditions |

## Convert Text into Searchable Terms

```sql
SELECT TO_TSVECTOR(
    'english',
    'Machine learning is transforming AI applications'
);
```

## Perform Full-Text Search

```sql
SELECT
    TO_TSVECTOR(
        'english',
        'Machine learning is transforming AI applications'
    )
    @@
    PLAINTO_TSQUERY(
        'english',
        'machine learning'
    ) AS matched;
```

```text
TRUE
```

## Search Documents

```sql
SELECT title
FROM practice.ai_documents

WHERE TO_TSVECTOR('english', title)
      @@
      PLAINTO_TSQUERY('english', 'machine learning');
```

```text
Machine Learning
```

**AI use case:** Keyword-based retrieval and hybrid RAG search.

We'll study full-text search in detail in Topic 42.

---

# 18. Array Indexing with GIN

Create a GIN index for array containment and overlap queries.

```sql
CREATE INDEX idx_ai_document_tags

ON practice.ai_documents

USING GIN(tags);
```

### Search by Multiple Tags

```sql
SELECT *
FROM practice.ai_documents
WHERE tags @> ARRAY['AI', 'RAG'];
```

### Search by Any Matching Tag

```sql
SELECT *
FROM practice.ai_documents
WHERE tags && ARRAY['Python', 'LLM'];
```

Test index performance using `EXPLAIN ANALYZE` on a realistically sized dataset.

---

# 19. ARRAY vs JSONB vs Normalized Tables

| Feature | ARRAY | JSONB | Relational Tables |
|---|---|---|---|
| Data structure | Same-type elements | Flexible nested data | Structured records |
| Relationships | Limited | Limited | Strong |
| Foreign key per element | No | No | Yes |
| Validation | Element data type | Custom constraints | Strong constraints |
| Typical use | Small tag lists | Dynamic metadata | Users, orders, payments |

### AI Database Design Recommendations

| Data | Recommended Type |
|---|---|
| Document ID | UUID |
| Document content | TEXT |
| Document tags | TEXT[] |
| Dynamic metadata | JSONB |
| Embedding | VECTOR(n) |
| Processing status | ENUM or TEXT with CHECK |
| Confidence score | NUMERIC or DOMAIN |
| Subscription validity | DATERANGE |
| Request timestamp | TIMESTAMPTZ |
| Searchable document representation | TSVECTOR |
| API cost | NUMERIC |

If individual tags need their own IDs, descriptions, permissions or relationships, use normalized tables and a junction table.

---

# 20. Production Practical — RAG Document Management

Combine multiple advanced data types into a single document storage design.

```sql
CREATE TABLE practice.rag_documents (

    document_id UUID PRIMARY KEY
        DEFAULT gen_random_uuid(),

    title TEXT NOT NULL,

    content TEXT NOT NULL,

    tags TEXT[] NOT NULL
        DEFAULT '{}',

    metadata JSONB NOT NULL
        DEFAULT '{}'::JSONB,

    processing_status practice.job_status
        NOT NULL DEFAULT 'pending',

    confidence practice.confidence_score,

    search_vector TSVECTOR
        GENERATED ALWAYS AS (
            TO_TSVECTOR('english', content)
        ) STORED,

    created_at TIMESTAMPTZ
        NOT NULL DEFAULT NOW(),

    CHECK (jsonb_typeof(metadata) = 'object')
);
```

## Insert Document

```sql
INSERT INTO practice.rag_documents (
    title,
    content,
    tags,
    metadata
)
VALUES (
    'Introduction to RAG',

    'Retrieval augmented generation combines search with language models',

    ARRAY['AI', 'RAG', 'LLM'],

    '{
        "source": "rag.pdf",
        "page": 5,
        "language": "English"
    }'
);
```

## Create Indexes

```sql
CREATE INDEX idx_rag_tags
ON practice.rag_documents
USING GIN(tags);
```

```sql
CREATE INDEX idx_rag_metadata
ON practice.rag_documents
USING GIN(metadata);
```

```sql
CREATE INDEX idx_rag_search
ON practice.rag_documents
USING GIN(search_vector);
```

## Combined Retrieval Query

```sql
SELECT
    title,
    tags,
    metadata ->> 'source' AS source

FROM practice.rag_documents

WHERE tags @> ARRAY['RAG']

AND metadata @> '{"language":"English"}'

AND search_vector @@
    PLAINTO_TSQUERY('english', 'retrieval generation');
```

### Expected Output

| Title | Tags | Source |
|---|---|---|
| Introduction to RAG | {AI,RAG,LLM} | rag.pdf |

This implements metadata filtering and keyword retrieval. Semantic vector retrieval will be added later using pgvector.

---

# 21. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| Starting native array indexing at 0 | Normally start at 1 |
| Assuming arrays prevent duplicate values | Validate or remove duplicates |
| Confusing `@>` and `&&` | All elements vs any overlap |
| Using arrays for complex relationships | Use normalized tables |
| Treating FLOAT[] as a vector search engine | Use pgvector |
| Using ENUM for frequently changing categories | Consider lookup tables |
| Assuming DOMAIN prevents NULL automatically | Add NOT NULL when required |
| Storing every attribute inside JSONB | Maintain appropriate relational columns |
| Adding unnecessary indexes | Benchmark actual queries |

---

# 22. Practice Problems

## 🟢 Beginner

1. Create a table containing a text array.
2. Insert five documents with multiple tags.
3. Retrieve the first and last tag of every document.
4. Calculate the number of tags per document.
5. Append a new tag.
6. Remove an existing tag.
7. Replace a tag with another value.
8. Convert a comma-separated string into an array.
9. Generate five UUIDs.
10. Create an ENUM for AI request status.

## 🟡 Intermediate

11. Find documents containing both Python and AI.
12. Find documents containing either ML or RAG.
13. Find documents with more than three tags.
14. Expand all document tags using UNNEST.
15. Calculate the frequency of every tag.
16. Calculate average prediction scores stored inside arrays.
17. Create a reusable DOMAIN for valid probabilities.
18. Find subscriptions active on a specified date.
19. Retrieve overlapping subscription periods.
20. Implement full-text search on document content.

---

## 🔴 Advanced

### Problem 21. Multi-Model Evaluation

Create a table containing:

```text
model_id
model_name
accuracy_scores[]
latency_scores[]
evaluation_dates[]
```

Calculate:

- Average accuracy per model.
- Maximum accuracy.
- Minimum latency.
- Number of evaluations.
- Models where every accuracy score exceeds 90%.
- Models with inconsistent array lengths.

### Problem 22. RAG Metadata Search

Create 50 sample documents containing:

- UUID document IDs
- TEXT content
- TEXT[] tags
- JSONB metadata
- ENUM processing status
- TSVECTOR search representation

Implement:

- Multiple-tag filtering.
- Language filtering.
- Category filtering.
- Full-text search.
- Missing metadata detection.
- Processing status analytics.

### Problem 23. Subscription Management

Using range types:

- Find active subscriptions.
- Find expired subscriptions.
- Identify overlapping subscriptions for the same user.
- Calculate remaining subscription days.
- Find subscriptions expiring within seven days.
- Investigate exclusion constraints for preventing overlapping periods.

---

# 23. Interview Questions

1. What is an array in PostgreSQL?
2. What is the difference between ARRAY and JSONB?
3. How do you access an array element?
4. What is the difference between UNNEST and ARRAY_AGG?
5. What is the difference between `@>` and `&&`?
6. What is the difference between ARRAY_LENGTH and CARDINALITY?
7. When should you normalize an array into a separate table?
8. What is the difference between ENUM and CHECK?
9. What is a PostgreSQL DOMAIN?
10. What is the purpose of range data types?
11. What is the difference between TSVECTOR and TSQUERY?
12. What is the difference between PostgreSQL arrays and pgvector?
13. Why are GIN indexes useful for arrays?
14. How would you design a RAG document storage table?

**Notes:** `24-arrays-advanced-data-types.md`

**Practice:** `24-advanced-data-types-practice.sql`

**Mini-project:** `24-rag-document-management.sql`

## Study Priority

| Topic | Priority |
|---|---|
| Arrays | Very High |
| UNNEST and ARRAY_AGG | Very High |
| Array filtering | Very High |
| UUID | Very High |
| JSONB integration | Very High |
| Full-text search | Very High |
| GIN indexes | High |
| ENUM | High |
| Range types | Medium |
| DOMAIN | Medium |
| Composite types | Medium |
| Network data types | Low |

---

# Module 03 — Advanced SQL Completed

| No. | Topic | Status |
|---|---|---|
| 17 | Window Functions | ✅ Covered |
| 18 | ROW_NUMBER, RANK, DENSE_RANK | ✅ Covered |
| 19 | LEAD, LAG, Running Totals and Moving Averages | ✅ Covered |
| 20 | Recursive CTEs | ✅ Covered |
| 21 | Views and Materialized Views | ✅ Covered |
| 22 | Functions, Procedures and Triggers | ✅ Covered |
| 23 | JSON and JSONB | ✅ Covered |
| 24 | Arrays and Advanced Data Types | ✅ Covered |

## Overall PostgreSQL Progress

| Module | Status |
|---|---|
| 01. SQL Fundamentals | ✅ Covered |
| 02. Intermediate SQL | ✅ Covered |
| 03. Advanced SQL | ✅ Covered |
| 04. Production Database Engineering | Upcoming |
| 05. PostgreSQL with Python | Upcoming |
| 06. PostgreSQL for AI Engineering | Upcoming |

You've crossed halfway through the syllabus. Your practical proficiency still depends on how many queries you can independently write, debug and optimize.
