# 07. Filtering, Sorting and Limiting

## 1. Quick Overview

| Clause | Purpose |
|---|---|
| `WHERE` | Filter records |
| `ORDER BY` | Sort records |
| `LIMIT` | Restrict the number of returned records |
| `OFFSET` | Skip records |
| `DISTINCT` | Remove duplicate results |
| `FETCH` | Standard SQL alternative to LIMIT |

**AI use cases:** Filtering predictions, ranking models, retrieving chat history, selecting top-K documents and API pagination.

---

# 2. Practice Dataset

Use your existing `ai_engineering` database.

```sql
CREATE SCHEMA IF NOT EXISTS practice;

CREATE TABLE practice.models (
    model_id INT PRIMARY KEY,
    model_name VARCHAR(100),
    provider VARCHAR(50),
    accuracy NUMERIC(5,2),
    latency_ms INT,
    cost NUMERIC(10,4),
    is_active BOOLEAN
);
```

```sql
INSERT INTO practice.models
VALUES
    (1, 'Model_A', 'OpenAI',    95.50, 120, 0.005, TRUE),
    (2, 'Model_B', 'Google',    89.00, 180, 0.003, TRUE),
    (3, 'Model_C', 'Meta',      92.50, 150, 0.002, TRUE),
    (4, 'Model_D', 'OpenAI',    85.00, 300, 0.008, FALSE),
    (5, 'Model_E', 'Google',    97.00, 100, 0.006, TRUE),
    (6, 'Model_F', 'Meta',      88.50, 250, 0.001, FALSE),
    (7, 'Model_G', 'Anthropic', 94.00, 130, 0.004, TRUE),
    (8, 'Model_H', 'OpenAI',    91.00, 200, 0.007, TRUE),
    (9, 'Model_I', 'Google',    97.00, 110, 0.005, TRUE),
    (10,'Model_J', 'Meta',       NULL, 160, 0.002, TRUE);
```

All performance metrics are fictional practice data.

---

# 3. WHERE — Filtering Records

The `WHERE` clause retrieves records that satisfy a specified condition.

### Syntax

```sql
SELECT columns
FROM table_name
WHERE condition;
```

## 3.1 Single Condition

```sql
SELECT model_name, accuracy
FROM practice.models
WHERE accuracy >= 95;
```

**Expected output**

| model_name | accuracy |
|---|---:|
| Model_A | 95.50 |
| Model_E | 97.00 |
| Model_I | 97.00 |

Without `ORDER BY`, the displayed row order is not guaranteed.

## 3.2 Comparison Operators

| Operator | Meaning | Example |
|---|---|---|
| `=` | Equal | `accuracy = 95` |
| `<>` | Not equal | `provider <> 'Meta'` |
| `!=` | Not equal | `latency_ms != 100` |
| `>` | Greater than | `accuracy > 90` |
| `<` | Less than | `cost < 0.005` |
| `>=` | Greater than or equal | `accuracy >= 95` |
| `<=` | Less than or equal | `latency_ms <= 150` |

## 3.3 Multiple Conditions

### AND

All conditions must be true.

```sql
SELECT model_name, accuracy, latency_ms
FROM practice.models
WHERE accuracy >= 90
  AND latency_ms <= 150;
```

### OR

At least one condition must be true.

```sql
SELECT model_name, provider
FROM practice.models
WHERE provider = 'OpenAI'
   OR provider = 'Google';
```

### NOT

Negates a condition.

```sql
SELECT model_name, provider
FROM practice.models
WHERE NOT provider = 'Meta';
```

### Combining AND and OR

```sql
SELECT *
FROM practice.models
WHERE (provider = 'OpenAI' OR provider = 'Google')
  AND is_active = TRUE;
```

**Important:** `AND` has higher precedence than `OR`. Use parentheses to make your logic clear.

---

# 4. Advanced Filtering

## 4.1 BETWEEN

Filters values within an inclusive range.

```sql
SELECT model_name, accuracy
FROM practice.models
WHERE accuracy BETWEEN 90 AND 95;
```

Equivalent to:

```sql
WHERE accuracy >= 90 AND accuracy <= 95
```

## 4.2 IN

Matches any value from a specified list.

```sql
SELECT model_name, provider
FROM practice.models
WHERE provider IN ('OpenAI', 'Meta');
```

### NOT IN

```sql
SELECT model_name, provider
FROM practice.models
WHERE provider NOT IN ('OpenAI', 'Meta');
```

## 4.3 LIKE

Performs case-sensitive pattern matching.

| Wildcard | Meaning |
|---|---|
| `%` | Zero or more characters |
| `_` | Exactly one character |

```sql
SELECT model_name
FROM practice.models
WHERE model_name LIKE 'Model%';
```

### Ends With

```sql
SELECT model_name
FROM practice.models
WHERE model_name LIKE '%A';
```

### Contains

```sql
SELECT provider
FROM practice.models
WHERE provider LIKE '%Goog%';
```

## 4.4 ILIKE

PostgreSQL's case-insensitive pattern matching operator.

```sql
SELECT model_name, provider
FROM practice.models
WHERE provider ILIKE 'openai';
```

Useful for case-insensitive search in AI applications.

## 4.5 NULL Filtering

```sql
SELECT *
FROM practice.models
WHERE accuracy IS NULL;
```

```sql
SELECT *
FROM practice.models
WHERE accuracy IS NOT NULL;
```

**Incorrect**

```sql
WHERE accuracy = NULL
```

**Correct**

```sql
WHERE accuracy IS NULL
```

---

# 5. ORDER BY — Sorting Records

The `ORDER BY` clause sorts query results.

| Keyword | Meaning |
|---|---|
| `ASC` | Ascending order (default) |
| `DESC` | Descending order |
| `NULLS FIRST` | Display NULL values first |
| `NULLS LAST` | Display NULL values last |

## 5.1 Ascending Order

Find the fastest models.

```sql
SELECT model_name, latency_ms
FROM practice.models
ORDER BY latency_ms ASC;
```

## 5.2 Descending Order

Find models with the highest accuracy.

```sql
SELECT model_name, accuracy
FROM practice.models
ORDER BY accuracy DESC NULLS LAST;
```

## 5.3 Multiple Column Sorting

Sort by highest accuracy, followed by lowest latency.

```sql
SELECT model_name, accuracy, latency_ms
FROM practice.models
ORDER BY
    accuracy DESC NULLS LAST,
    latency_ms ASC,
    model_id ASC;
```

**Expected output**

| model_name | accuracy | latency_ms |
|---|---:|---:|
| Model_E | 97.00 | 100 |
| Model_I | 97.00 | 110 |
| Model_A | 95.50 | 120 |
| Model_G | 94.00 | 130 |
| Model_C | 92.50 | 150 |
| Model_H | 91.00 | 200 |
| Model_B | 89.00 | 180 |
| Model_F | 88.50 | 250 |
| Model_D | 85.00 | 300 |
| Model_J | NULL | 160 |

## 5.4 Sorting Calculated Columns

```sql
SELECT
    model_name,
    cost * 1000 AS cost_per_1000
FROM practice.models
ORDER BY cost_per_1000 ASC, model_id;
```

### PostgreSQL Default NULL Ordering

| Sorting | Default NULL Position |
|---|---|
| `ASC` | Last |
| `DESC` | First |

**Production tip:** Use `DESC NULLS LAST` when ranking nullable model scores. Otherwise, missing scores can appear at the top.

---

# 6. LIMIT — Restricting Records

`LIMIT` restricts the number of rows returned by a query.

## 6.1 Retrieve First Five Records

```sql
SELECT *
FROM practice.models
ORDER BY model_id
LIMIT 5;
```

## 6.2 Top Three Highest-Accuracy Models

```sql
SELECT model_name, accuracy
FROM practice.models
WHERE accuracy IS NOT NULL
ORDER BY accuracy DESC, model_id
LIMIT 3;
```

| model_name | accuracy |
|---|---:|
| Model_E | 97.00 |
| Model_I | 97.00 |
| Model_A | 95.50 |

## 6.3 Cheapest Active Model

```sql
SELECT model_name, cost
FROM practice.models
WHERE is_active = TRUE
ORDER BY cost ASC, model_id
LIMIT 1;
```

## 6.4 FETCH FIRST

Standard SQL alternative to `LIMIT`.

```sql
SELECT model_name, accuracy
FROM practice.models
WHERE accuracy IS NOT NULL
ORDER BY accuracy DESC, model_id
FETCH FIRST 3 ROWS ONLY;
```

### WITH TIES

Returns additional records sharing the final ranking value.

```sql
SELECT model_name, accuracy
FROM practice.models
WHERE accuracy IS NOT NULL
ORDER BY accuracy DESC
FETCH FIRST 1 ROW WITH TIES;
```

**Output**

| model_name | accuracy |
|---|---:|
| Model_E | 97.00 |
| Model_I | 97.00 |

---

# 7. OFFSET — Skipping Records

`OFFSET` skips a specified number of rows before returning results.

```sql
SELECT *
FROM practice.models
ORDER BY model_id
LIMIT 3 OFFSET 2;
```

Returns records with IDs 3, 4 and 5.

## 7.1 Pagination

Pagination divides large results into smaller pages.

### Formula

```text
OFFSET = (page_number - 1) × page_size
```

Suppose each page contains three records.

| Page | LIMIT | OFFSET | Model IDs |
|---|---:|---:|---|
| 1 | 3 | 0 | 1, 2, 3 |
| 2 | 3 | 3 | 4, 5, 6 |
| 3 | 3 | 6 | 7, 8, 9 |
| 4 | 3 | 9 | 10 |

### Page 1

```sql
SELECT *
FROM practice.models
ORDER BY model_id
LIMIT 3 OFFSET 0;
```

### Page 2

```sql
SELECT *
FROM practice.models
ORDER BY model_id
LIMIT 3 OFFSET 3;
```

**AI use cases:** Chat history, document lists, API logs and conversation dashboards.

## 7.2 Keyset Pagination

Large offsets can become expensive because PostgreSQL must process skipped rows.

An alternative is cursor-based or keyset pagination.

```sql
SELECT *
FROM practice.models
WHERE model_id > 3
ORDER BY model_id
LIMIT 3;
```

Here, `3` is the last model ID from the previous page.

| OFFSET Pagination | Keyset Pagination |
|---|---|
| Easy page-number navigation | Cursor-based navigation |
| Simple implementation | Requires a suitable ordering key |
| Can slow down on deep pages | Efficient with suitable indexes |
| Suitable for small datasets | Suitable for large feeds and logs |

---

# 8. DISTINCT — Removing Duplicate Results

`DISTINCT` returns unique combinations of selected columns.

## 8.1 Single Column

```sql
SELECT DISTINCT provider
FROM practice.models
ORDER BY provider;
```

| provider |
|---|
| Anthropic |
| Google |
| Meta |
| OpenAI |

## 8.2 Multiple Columns

```sql
SELECT DISTINCT provider, is_active
FROM practice.models
ORDER BY provider, is_active;
```

Uniqueness applies to the combination of both columns.

## 8.3 Count Unique Values

```sql
SELECT COUNT(DISTINCT provider) AS total_providers
FROM practice.models;
```

```text
4
```

## 8.4 DISTINCT ON — PostgreSQL Specific

Retrieve the highest-accuracy model from each provider.

```sql
SELECT DISTINCT ON (provider)
    provider,
    model_name,
    accuracy
FROM practice.models
WHERE accuracy IS NOT NULL
ORDER BY
    provider,
    accuracy DESC,
    latency_ms ASC,
    model_id;
```

**Expected output**

| provider | model_name | accuracy |
|---|---|---:|
| Anthropic | Model_G | 94.00 |
| Google | Model_E | 97.00 |
| Meta | Model_C | 92.50 |
| OpenAI | Model_A | 95.50 |

The `DISTINCT ON` expressions must match the leftmost `ORDER BY` expressions.

---

# 9. SQL Logical Execution Order

### Query Writing Order

```sql
SELECT DISTINCT columns
FROM table_name
WHERE condition
ORDER BY column_name
LIMIT 10
OFFSET 5;
```

### Simplified Logical Processing Order

```text
FROM
  ↓
WHERE
  ↓
SELECT
  ↓
DISTINCT
  ↓
ORDER BY
  ↓
OFFSET
  ↓
LIMIT
```

This explains why a SELECT alias generally cannot be used in the same query's WHERE clause.

### Incorrect

```sql
SELECT cost * 1000 AS total_cost
FROM practice.models
WHERE total_cost < 5;
```

### Correct

```sql
SELECT cost * 1000 AS total_cost
FROM practice.models
WHERE cost * 1000 < 5;
```

---

# 10. Practical AI Implementation

## Example 1. Model Deployment Selection

### Requirements

- Accuracy ≥ 92%.
- Latency ≤ 150 ms.
- Cost ≤ $0.005 per request.
- Active models only.
- Select the best three models.

```sql
SELECT
    model_name,
    provider,
    accuracy,
    latency_ms,
    cost
FROM practice.models
WHERE accuracy >= 92
  AND latency_ms <= 150
  AND cost <= 0.005
  AND is_active = TRUE
ORDER BY
    accuracy DESC,
    latency_ms ASC,
    model_id
LIMIT 3;
```

**Expected output**

| Model | Accuracy | Latency | Cost |
|---|---:|---:|---:|
| Model_I | 97.00 | 110 | 0.005 |
| Model_A | 95.50 | 120 | 0.005 |
| Model_G | 94.00 | 130 | 0.004 |

---

## Example 2. Top-K RAG Document Retrieval

```sql
CREATE TEMP TABLE retrieval_results (
    document_id INT PRIMARY KEY,
    title TEXT,
    similarity_score NUMERIC(5,4)
);
```

```sql
INSERT INTO retrieval_results
VALUES
    (1, 'Python Basics', 0.8500),
    (2, 'Machine Learning', 0.9600),
    (3, 'SQL Fundamentals', 0.7200),
    (4, 'Generative AI', 0.9800),
    (5, 'Deep Learning', 0.9100);
```

### Retrieve Top Three Relevant Documents

```sql
SELECT
    document_id,
    title,
    similarity_score
FROM retrieval_results
WHERE similarity_score >= 0.80
ORDER BY similarity_score DESC, document_id
LIMIT 3;
```

| document_id | title | similarity_score |
|---:|---|---:|
| 4 | Generative AI | 0.9800 |
| 2 | Machine Learning | 0.9600 |
| 5 | Deep Learning | 0.9100 |

This demonstrates the ranking stage of RAG using precomputed similarity scores. We'll implement actual vector similarity search later using pgvector.

---

## Example 3. Recent Chat History

Assuming a messages table with timestamps:

```sql
SELECT
    role,
    content,
    created_at
FROM chatbot.messages
WHERE conversation_id = 101
ORDER BY created_at DESC, message_id DESC
LIMIT 10;
```

This retrieves the latest ten messages, newest first. Reverse their order before sending chronological context to an LLM.

---

# 11. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| `LIMIT` without `ORDER BY` | Define deterministic ordering |
| `WHERE accuracy = NULL` | Use `IS NULL` |
| Incorrect AND/OR precedence | Use parentheses |
| Using `==` for equality | Use `=` |
| Ignoring NULL sorting | Specify `NULLS LAST` |
| Using SELECT aliases in WHERE | Repeat the expression or use a subquery |
| Large OFFSET values | Consider keyset pagination |
| Assuming DISTINCT sorts results | Explicitly use ORDER BY |
| Ignoring tied values | Add a unique tie-breaker |
| Using DISTINCT to hide incorrect JOINs | Fix the JOIN logic |

---

# 12. Practice Problems

Use the `practice.models` dataset. Solve independently.

## 🟢 Beginner

1. Retrieve all active models.
2. Retrieve models with accuracy above 90%.
3. Find models with latency below 150 ms.
4. Retrieve models belonging to Google.
5. Find models with missing accuracy.
6. Retrieve models costing between $0.002 and $0.005.
7. Display all unique providers alphabetically.
8. Retrieve the five fastest models.
9. Find all inactive models.
10. Retrieve the most accurate model with known accuracy.

## 🟡 Intermediate

11. Retrieve active models with accuracy above 90% and latency below 200 ms.
12. Retrieve models belonging to Google or Meta using `IN`.
13. Find models whose names end with A or B.
14. Retrieve the three cheapest active models with known accuracy.
15. Find the second-highest **distinct** accuracy.
16. Retrieve all models sharing the highest accuracy.
17. Calculate the estimated cost of 10,000 requests for each model and sort by cost.
18. Retrieve page three with three records per page.
19. Sort models by accuracy descending, latency ascending and model ID ascending.
20. Find the fastest active model from each provider using `DISTINCT ON`.

## 🔴 Advanced

### Problem 21. Model Recommendation Engine

Requirements:

- Accuracy ≥ 90%.
- Latency ≤ 180 ms.
- Maximum cost per 1,000 requests of $5.
- Active models only.
- Exclude missing accuracy.
- Rank by highest accuracy, then lowest cost.
- Return the top three.

### Problem 22. Cost-Efficient Model Selection

Calculate a simplified efficiency score:

\[
\text{Efficiency Score} =
\frac{\text{Accuracy}}{\text{Cost per Request}}
\]

Requirements:

- Exclude missing values.
- Prevent division by zero.
- Include active models only.
- Return the five highest-scoring models.

### Problem 23. Provider-Level Selection

Using `DISTINCT ON`, retrieve:

- Most accurate model per provider.
- Cheapest active model per provider.
- Lowest-latency model per provider.

### Problem 24. Keyset Pagination

Implement pagination using `model_id`.

- Page size of three.
- Avoid OFFSET.
- Retrieve successive pages using the last returned ID.
- Ensure no duplicate records for an unchanged dataset.

---

# 13. Interview Questions

1. What is the difference between WHERE and ORDER BY?
2. What is the difference between LIMIT and OFFSET?
3. Does PostgreSQL guarantee record order without ORDER BY?
4. What is the difference between DISTINCT and DISTINCT ON?
5. How do you retrieve the second-highest distinct salary?
6. What is the difference between LIKE and ILIKE?
7. Is BETWEEN inclusive or exclusive?
8. How does PostgreSQL sort NULL values?
9. Why can large OFFSET values reduce performance?
10. What is keyset pagination?
11. Why can't we generally use SELECT aliases inside WHERE?
12. What is the difference between LIMIT and FETCH WITH TIES?
13. How would you retrieve the top-K relevant documents in a RAG application?

---

**Notes:** `07-filtering-sorting-limiting.md`

**Practice:** `07-filtering-sorting-limiting-practice.sql`


## Study Priority

| Topic | Priority |
|---|---|
| WHERE | Very High |
| AND, OR, NOT | Very High |
| ORDER BY | Very High |
| LIMIT | Very High |
| Multiple-column sorting | Very High |
| DISTINCT | Very High |
| LIKE and ILIKE | High |
| Pagination | High |
| DISTINCT ON | High |
| NULL ordering | High |
| FETCH WITH TIES | Medium |
