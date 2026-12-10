# 12. Subqueries and Correlated Subqueries

**Module 02 — Intermediate SQL**

## 1. What is a Subquery?

A subquery is a SQL query written inside another SQL query. It is also called a nested query or inner query.

**AI use cases:**

- Find models with above-average accuracy.
- Identify high-cost API users.
- Retrieve documents without embeddings.
- Find the best-performing model per provider.
- Detect abnormal token consumption.

### Basic Syntax

```sql
SELECT column_name
FROM table_name
WHERE column_name operator (
    SELECT column_name
    FROM table_name
);
```

### Example

Find models with above-average accuracy.

```sql
SELECT model_name, accuracy
FROM practice.models
WHERE accuracy > (
    SELECT AVG(accuracy)
    FROM practice.models
);
```

### Logical Execution Flow

```text
Inner Query
Calculate average accuracy → 92.1667
             ↓
Outer Query
Retrieve models with accuracy > 92.1667
             ↓
Final Result
```

### Expected Output

| model_name | accuracy |
|---|---:|
| Model_A | 95.50 |
| Model_C | 92.50 |
| Model_E | 97.00 |
| Model_G | 94.00 |
| Model_I | 97.00 |

The database optimizer determines the actual physical execution strategy.

---

# 2. Types of Subqueries

| Type | Description |
|---|---|
| Scalar Subquery | Returns one column and at most one row |
| Single-Row Subquery | Returns one row, potentially multiple columns |
| Multi-Row Subquery | Returns multiple rows |
| Multi-Column Subquery | Returns multiple columns |
| Non-Correlated Subquery | Executes independently of the outer query |
| Correlated Subquery | References columns from the outer query |
| Nested Subquery | Contains another subquery |
| Derived Table | Subquery used inside FROM |

**Practice datasets:**

- `practice.models` — Topic 07
- `practice.join_users` — Topic 11
- `practice.join_requests` — Topic 11
- `practice.join_models` — Topic 11

---

# 3. Scalar Subquery

A scalar subquery returns a single value.

```sql
SELECT model_name, accuracy
FROM practice.models
WHERE accuracy = (
    SELECT MAX(accuracy)
    FROM practice.models
);
```

### Output

| model_name | accuracy |
|---|---:|
| Model_E | 97.00 |
| Model_I | 97.00 |

### Important Rules

- One row and one column produces a single value.
- Zero rows produces NULL.
- More than one row produces an error.

### Example: Cheapest Model

```sql
SELECT model_name, cost
FROM practice.models
WHERE cost = (
    SELECT MIN(cost)
    FROM practice.models
);
```

---

# 4. Multi-Row Subquery

A multi-row subquery returns multiple records.

Commonly used with:

- `IN`
- `NOT IN`
- `ANY`
- `ALL`
- `EXISTS`

## 4.1 IN

Find users who have made API requests.

```sql
SELECT user_id, username
FROM practice.join_users
WHERE user_id IN (
    SELECT user_id
    FROM practice.join_requests
)
ORDER BY user_id;
```

### Output

| user_id | username |
|---:|---|
| 101 | Akshit |
| 102 | Rahul |
| 103 | Priya |

## 4.2 NOT IN

Find users without API requests.

```sql
SELECT user_id, username
FROM practice.join_users
WHERE user_id NOT IN (
    SELECT user_id
    FROM practice.join_requests
    WHERE user_id IS NOT NULL
);
```

### Output

| user_id | username |
|---:|---|
| 104 | Neha |
| 105 | Aman |

The inner `IS NOT NULL` condition prevents NULL-related `NOT IN` problems.

## 4.3 ANY

Returns true when a comparison succeeds for at least one returned value.

```sql
SELECT model_name, accuracy
FROM practice.models
WHERE accuracy > ANY (
    SELECT accuracy
    FROM practice.models
    WHERE provider = 'Google'
      AND accuracy IS NOT NULL
);
```

Google accuracy values:

```text
89.00, 97.00, 97.00
```

For this dataset, the condition is equivalent to:

```sql
WHERE accuracy > 89
```

## 4.4 ALL

Returns true when a comparison succeeds for every returned value.

```sql
SELECT model_name, accuracy
FROM practice.models
WHERE accuracy > ALL (
    SELECT accuracy
    FROM practice.models
    WHERE provider = 'Meta'
      AND accuracy IS NOT NULL
);
```

Meta accuracy values:

```text
92.50, 88.50
```

For this dataset, the condition is equivalent to:

```sql
WHERE accuracy > 92.50
```

### ANY vs ALL

| Expression | Meaning |
|---|---|
| `> ANY` | Greater than at least one value |
| `> ALL` | Greater than every value |
| `< ANY` | Less than at least one value |
| `< ALL` | Less than every value |
| `= ANY` | Equivalent to IN |
| `<> ALL` | Equivalent to NOT IN |

**Interview tip:** For an empty subquery result, `ANY` returns FALSE and `ALL` returns TRUE.

---

# 5. Multi-Column Subquery

Compares multiple columns against the result of another query.

### Example: Highest-Accuracy Models per Provider

```sql
SELECT
    provider,
    model_name,
    accuracy

FROM practice.models

WHERE (provider, accuracy) IN (

    SELECT
        provider,
        MAX(accuracy)

    FROM practice.models
    GROUP BY provider
)

ORDER BY provider, model_name;
```

### Output

| provider | model_name | accuracy |
|---|---|---:|
| Anthropic | Model_G | 94.00 |
| Google | Model_E | 97.00 |
| Google | Model_I | 97.00 |
| Meta | Model_C | 92.50 |
| OpenAI | Model_A | 95.50 |

Both Google models are returned because they share the highest accuracy.

---

# 6. Subquery Inside SELECT

A scalar subquery can generate an additional calculated column.

### Compare Individual Accuracy with Overall Average

```sql
SELECT
    model_name,
    accuracy,

    (
        SELECT ROUND(AVG(accuracy), 2)
        FROM practice.models
    ) AS overall_average

FROM practice.models;
```

### Sample Output

| model_name | accuracy | overall_average |
|---|---:|---:|
| Model_A | 95.50 | 92.17 |
| Model_B | 89.00 | 92.17 |
| Model_C | 92.50 | 92.17 |

### Calculate Difference from Average

```sql
SELECT
    model_name,
    accuracy,

    ROUND(
        accuracy - (
            SELECT AVG(accuracy)
            FROM practice.models
        ), 2
    ) AS difference_from_average

FROM practice.models;
```

---

# 7. Subquery Inside FROM — Derived Table

A subquery inside `FROM` creates a temporary query result that can be treated like a table.

```sql
SELECT *
FROM (
    SELECT
        provider,
        ROUND(AVG(accuracy), 2) AS avg_accuracy

    FROM practice.models
    GROUP BY provider

) AS provider_stats

WHERE avg_accuracy > 92
ORDER BY avg_accuracy DESC;
```

### Output

| provider | avg_accuracy |
|---|---:|
| Google | 94.33 |
| Anthropic | 94.00 |

### Execution Logic

```text
Original Table
      ↓
Group by Provider
      ↓
Calculate Average Accuracy
      ↓
Derived Table (provider_stats)
      ↓
Filter Average Accuracy > 92
```

Useful for multi-stage analytics and aggregation.

---

# 8. Subquery Inside HAVING

Find providers whose average accuracy exceeds the overall model average.

```sql
SELECT
    provider,
    ROUND(AVG(accuracy), 2) AS avg_accuracy

FROM practice.models

GROUP BY provider

HAVING AVG(accuracy) > (
    SELECT AVG(accuracy)
    FROM practice.models
)

ORDER BY avg_accuracy DESC;
```

### Output

| provider | avg_accuracy |
|---|---:|
| Google | 94.33 |
| Anthropic | 94.00 |

---

# 9. Correlated Subquery

A correlated subquery references a column from the outer query.

Its result depends on the current outer row.

### Syntax

```sql
SELECT columns
FROM table_a AS a
WHERE column_name > (
    SELECT aggregate_function(column_name)
    FROM table_b AS b
    WHERE b.id = a.id
);
```

## Example 1. Above-Average Models Within Each Provider

```sql
SELECT
    m1.provider,
    m1.model_name,
    m1.accuracy

FROM practice.models AS m1

WHERE m1.accuracy > (

    SELECT AVG(m2.accuracy)

    FROM practice.models AS m2

    WHERE m2.provider = m1.provider
)

ORDER BY m1.provider, m1.model_name;
```

### How It Works

```text
Model_A → OpenAI average = 90.50 → 95.50 > 90.50 ✓
Model_B → Google average = 94.33 → 89.00 > 94.33 ✗
Model_C → Meta average   = 90.50 → 92.50 > 90.50 ✓
```

### Expected Output

| provider | model_name | accuracy |
|---|---|---:|
| Google | Model_E | 97.00 |
| Google | Model_I | 97.00 |
| Meta | Model_C | 92.50 |
| OpenAI | Model_A | 95.50 |
| OpenAI | Model_H | 91.00 |

The correlation occurs here:

```sql
WHERE m2.provider = m1.provider
```

The inner query depends on the provider of the outer row.

## Example 2. Cheapest Model per Provider

```sql
SELECT
    m1.provider,
    m1.model_name,
    m1.cost

FROM practice.models AS m1

WHERE m1.cost = (

    SELECT MIN(m2.cost)

    FROM practice.models AS m2

    WHERE m2.provider = m1.provider
);
```

## Example 3. Total Requests per User

```sql
SELECT
    u.user_id,
    u.username,

    (
        SELECT COUNT(*)

        FROM practice.join_requests AS r

        WHERE r.user_id = u.user_id

    ) AS total_requests

FROM practice.join_users AS u

ORDER BY u.user_id;
```

| user_id | username | total_requests |
|---:|---|---:|
| 101 | Akshit | 2 |
| 102 | Rahul | 1 |
| 103 | Priya | 1 |
| 104 | Neha | 0 |
| 105 | Aman | 0 |

---

# 10. Normal vs Correlated Subquery

| Feature | Non-Correlated | Correlated |
|---|---|---|
| Outer query dependency | Independent | Dependent |
| Can run independently | Yes | No |
| Logical evaluation | Independent result | Based on each outer row |
| Performance | Often inexpensive when evaluated once | Can become expensive |
| Example | Overall average accuracy | Provider-specific average accuracy |

### Non-Correlated

```sql
SELECT *
FROM practice.models
WHERE accuracy > (
    SELECT AVG(accuracy)
    FROM practice.models
);
```

### Correlated

```sql
SELECT *
FROM practice.models AS m1
WHERE accuracy > (
    SELECT AVG(m2.accuracy)
    FROM practice.models AS m2
    WHERE m2.provider = m1.provider
);
```

PostgreSQL may optimize or rewrite subqueries. A correlated subquery does not necessarily execute physically once per outer row.

---

# 11. EXISTS

`EXISTS` checks whether a subquery returns at least one row.

It returns a Boolean value.

## Find Users with API Activity

```sql
SELECT
    u.user_id,
    u.username

FROM practice.join_users AS u

WHERE EXISTS (

    SELECT 1

    FROM practice.join_requests AS r

    WHERE r.user_id = u.user_id
);
```

### Output

| user_id | username |
|---:|---|
| 101 | Akshit |
| 102 | Rahul |
| 103 | Priya |

### Why SELECT 1?

`EXISTS` checks whether a matching record exists. The selected value is generally irrelevant.

```sql
EXISTS (SELECT 1 ...)
```

```sql
EXISTS (SELECT * ...)
```

Both commonly produce the same existence-check result.

---

# 12. NOT EXISTS

Returns true when the subquery returns zero rows.

## Find Users Without API Requests

```sql
SELECT
    u.user_id,
    u.username

FROM practice.join_users AS u

WHERE NOT EXISTS (

    SELECT 1

    FROM practice.join_requests AS r

    WHERE r.user_id = u.user_id
);
```

### Output

| user_id | username |
|---:|---|
| 104 | Neha |
| 105 | Aman |

## Find Orphan API Requests

```sql
SELECT
    r.request_id,
    r.user_id,
    r.model_name

FROM practice.join_requests AS r

WHERE NOT EXISTS (

    SELECT 1

    FROM practice.join_users AS u

    WHERE u.user_id = r.user_id
);
```

| request_id | user_id | model_name |
|---:|---:|---|
| 5 | 106 | Llama |

---

# 13. IN vs EXISTS vs JOIN

| Feature | IN | EXISTS | JOIN |
|---|---|---|---|
| Main purpose | Value membership | Record existence | Combine records |
| Returns inner columns | No | No | Yes |
| Multiplies outer rows | No | No | Possible |
| Correlated queries | Supported | Common | Matching condition |
| Missing-record detection | NOT IN | NOT EXISTS | LEFT JOIN + IS NULL |
| NULL handling | Requires care | Safer for existence checks | Depends on condition |

**Important:** There is no universal rule that EXISTS is faster than IN or JOIN. Performance depends on indexes, data distribution and PostgreSQL's execution plan.

---

# 14. Nested Subqueries

A nested subquery contains another subquery.

### Example: Users Who Used OpenAI Models

```sql
SELECT
    username

FROM practice.join_users

WHERE user_id IN (

    SELECT user_id

    FROM practice.join_requests

    WHERE model_name IN (

        SELECT model_name

        FROM practice.join_models

        WHERE provider = 'OpenAI'
    )
);
```

### Execution Logic

```text
Find OpenAI models
        ↓
Find requests using those models
        ↓
Find users making those requests
```

### Output

| username |
|---|
| Akshit |
| Priya |

For deeply nested queries, CTEs often improve readability.

---

# 15. Subqueries with UPDATE and DELETE

## 15.1 UPDATE Using Subquery

Deactivate models performing below average.

```sql
BEGIN;

UPDATE practice.models
SET is_active = FALSE

WHERE accuracy < (
    SELECT AVG(accuracy)
    FROM practice.models
)

RETURNING model_name, accuracy, is_active;

ROLLBACK;
```

## 15.2 DELETE Using Subquery

Remove API requests belonging to missing users.

```sql
BEGIN;

DELETE FROM practice.join_requests AS r

WHERE NOT EXISTS (

    SELECT 1

    FROM practice.join_users AS u

    WHERE u.user_id = r.user_id
)

RETURNING *;

ROLLBACK;
```

The rollback preserves your original practice dataset.

---

# 16. Important Interview Problems

## 16.1 Second-Highest Distinct Accuracy

```sql
SELECT MAX(accuracy) AS second_highest_accuracy

FROM practice.models

WHERE accuracy < (
    SELECT MAX(accuracy)
    FROM practice.models
);
```

```text
95.50
```

## 16.2 Models with Second-Highest Distinct Accuracy

```sql
SELECT model_name, accuracy

FROM practice.models

WHERE accuracy = (

    SELECT MAX(accuracy)

    FROM practice.models

    WHERE accuracy < (
        SELECT MAX(accuracy)
        FROM practice.models
    )
);
```

| model_name | accuracy |
|---|---:|
| Model_A | 95.50 |

## 16.3 Users Spending Above Average

```sql
SELECT
    user_id,
    SUM(cost) AS total_cost

FROM practice.join_requests

GROUP BY user_id

HAVING SUM(cost) > (

    SELECT AVG(user_cost)

    FROM (
        SELECT SUM(cost) AS user_cost
        FROM practice.join_requests
        GROUP BY user_id
    ) AS spending
);
```

### Output

| user_id | total_cost |
|---:|---:|
| 101 | 0.012 |

This calculation includes every user ID appearing in the request table, including orphan IDs.

---

# 17. Production AI Example — Missing Embeddings

A RAG application stores documents and their generated embeddings separately.

```sql
CREATE TEMP TABLE documents (
    document_id INT PRIMARY KEY,
    title TEXT
);
```

```sql
CREATE TEMP TABLE embeddings (
    embedding_id INT PRIMARY KEY,
    document_id INT REFERENCES documents(document_id),
    model_name TEXT NOT NULL
);
```

```sql
INSERT INTO documents
VALUES
    (1, 'Python'),
    (2, 'Machine Learning'),
    (3, 'Generative AI'),
    (4, 'PostgreSQL');
```

```sql
INSERT INTO embeddings
VALUES
    (101, 1, 'embedding-v1'),
    (102, 3, 'embedding-v1');
```

### Retrieve Unprocessed Documents

```sql
SELECT
    d.document_id,
    d.title

FROM documents AS d

WHERE NOT EXISTS (

    SELECT 1

    FROM embeddings AS e

    WHERE e.document_id = d.document_id
      AND e.model_name = 'embedding-v1'
);
```

### Output

| document_id | title |
|---:|---|
| 2 | Machine Learning |
| 4 | PostgreSQL |

### AI Pipeline

```text
Document Database
        ↓
Find missing embeddings using NOT EXISTS
        ↓
Generate embeddings for missing documents
        ↓
Store generated embeddings
        ↓
Retrieve relevant documents
```

This allows an ingestion pipeline to avoid unnecessary embedding generation and reduce API costs.

In production, also track document versions or content hashes to detect changed documents.

---

# 18. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| Using `=` with a multi-row subquery | Use IN or appropriate comparison |
| Scalar subquery returning multiple rows | Ensure a single result |
| NOT IN with nullable values | Prefer NOT EXISTS |
| Missing correlation condition | Verify inner and outer aliases |
| Excessive nested queries | Consider CTEs |
| Assuming correlated queries are always slow | Inspect execution plans |
| Using JOIN only to check existence | Consider EXISTS |
| Ignoring duplicate maximum values | Decide how to handle ties |
| Forgetting NULL filtering with ALL | Handle nullable values explicitly |

---

# 19. Practice Problems

## 🟢 Beginner

Using `practice.models`:

1. Retrieve models having above-average accuracy.
2. Find models having below-average latency.
3. Retrieve the most expensive model.
4. Retrieve the cheapest model.
5. Find models with the highest accuracy.
6. Find the second-highest distinct accuracy.
7. Retrieve models costing more than the average cost.
8. Retrieve models faster than the average latency.
9. Display every model alongside the overall average accuracy.
10. Calculate each model's accuracy difference from the overall average.

## 🟡 Intermediate

11. Find the highest-accuracy model per provider.
12. Find the cheapest model per provider.
13. Retrieve models performing below their provider's average accuracy.
14. Find models faster than their provider's average latency.
15. Find providers whose average accuracy exceeds the overall average.
16. Retrieve models more accurate than every evaluated Meta model.
17. Retrieve models more accurate than at least one evaluated Google model.
18. Find users who have never made API requests.
19. Find users who have made more than one API request.
20. Retrieve users who have used both GPT and Gemini using EXISTS.

---

## 🔴 Advanced

### Problem 21. High-Value User Identification

Using `practice.join_users` and `practice.join_requests`, identify registered users whose total spending exceeds the average spending of all registered users.

Requirements:

- Include zero-usage users when calculating average spending.
- Exclude orphan API requests.
- Return username, total spending and overall average spending.

### Problem 22. Provider-Specific Model Selection

Find models satisfying all conditions:

- Accuracy above their provider's average.
- Latency below their provider's average.
- Cost below the overall average.
- Model must be active.

Use correlated and non-correlated subqueries together.

### Problem 23. Missing Model Evaluations

Create two tables:

- `model_registry`
- `model_evaluations`

Find:

- Models without evaluations.
- Models without successful evaluations.
- Models with at least one failed evaluation.
- Models that have never failed an evaluation but have been evaluated.

Use `EXISTS` and `NOT EXISTS`.

### Problem 24. Third-Highest Accuracy

Find the third-highest distinct accuracy using:

- Nested subqueries
- Correlated subqueries
- DISTINCT with LIMIT and OFFSET

Ensure duplicate scores are handled correctly.

### Problem 25. Incremental RAG Pipeline

Using the temporary document and embedding tables:

1. Find documents without embeddings.
2. Find documents missing embeddings for a specific model version.
3. Count processed and unprocessed documents.
4. Calculate embedding completion percentage.
5. Retrieve documents processed by one embedding model but missing from another.
6. Prevent duplicate document-model combinations using a suitable constraint.

---

# 20. Interview Questions

1. What is a subquery?
2. What is a correlated subquery?
3. What is the difference between correlated and non-correlated subqueries?
4. What is a scalar subquery?
5. What happens when a scalar subquery returns multiple rows?
6. What happens when a scalar subquery returns zero rows?
7. What is the difference between IN and EXISTS?
8. Why can NOT IN fail when NULL values are present?
9. What is the difference between ANY and ALL?
10. What is a derived table?
11. Can subqueries be used inside SELECT, FROM, WHERE and HAVING?
12. How do you find the second-highest salary without LIMIT?
13. How do you retrieve the highest-paid employee in each department?
14. Are JOINs always faster than subqueries?
15. How would you identify documents missing embeddings in a RAG system?

**Notes:** `12-subqueries-and-correlated-subqueries.md`

**Practice:** `12-subqueries-and-correlated-subqueries-practice.sql`

## Study Priority

| Topic | Priority |
|---|---|
| Scalar subqueries | Very High |
| Correlated subqueries | Very High |
| EXISTS and NOT EXISTS | Very High |
| IN and NOT IN | Very High |
| Derived tables | Very High |
| Subqueries with aggregation | Very High |
| Second-highest value problems | High |
| Multi-column subqueries | High |
| Nested subqueries | High |
| ANY and ALL | Medium |
| UPDATE and DELETE subqueries | High |

**My recommendation:** Develop the ability to solve the same business problem using JOINs, subqueries and EXISTS. This will improve both your SQL interview preparation and your ability to write reliable AI data pipelines.
