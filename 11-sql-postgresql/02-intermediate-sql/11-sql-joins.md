# 11. All Types of JOINs in PostgreSQL

**Module 02 — Intermediate SQL**

## 1. What is JOIN?

A JOIN combines related records from two or more tables using a matching condition.

**AI use cases:**

- Retrieve users with their conversations.
- Connect AI models with evaluation results.
- Calculate user-wise API costs.
- Retrieve documents with embeddings and metadata.
- Identify users without API activity.

## 2. Types of JOINs

| JOIN Type | Purpose |
|---|---|
| INNER JOIN | Return matching records from both tables |
| LEFT JOIN | Return all left records and matching right records |
| RIGHT JOIN | Return all right records and matching left records |
| FULL OUTER JOIN | Return all records from both tables |
| CROSS JOIN | Return every possible combination |
| SELF JOIN | Join a table with itself |
| NATURAL JOIN | Automatically match columns with identical names |
| SEMI JOIN | Return left records having a match |
| ANTI JOIN | Return left records without a match |
| LATERAL JOIN | Execute a related subquery for each input row |

---

# 3. Practice Dataset

Create these tables in your existing `ai_engineering` database.

## Table 1 — Users

```sql
CREATE SCHEMA IF NOT EXISTS practice;

CREATE TABLE practice.join_users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50),
    city VARCHAR(50)
);
```

```sql
INSERT INTO practice.join_users
VALUES
    (101, 'Akshit', 'Bengaluru'),
    (102, 'Rahul', 'Ahmedabad'),
    (103, 'Priya', 'Mumbai'),
    (104, 'Neha', 'Bengaluru'),
    (105, 'Aman', 'Delhi');
```

| user_id | username | city |
|---:|---|---|
| 101 | Akshit | Bengaluru |
| 102 | Rahul | Ahmedabad |
| 103 | Priya | Mumbai |
| 104 | Neha | Bengaluru |
| 105 | Aman | Delhi |

## Table 2 — API Requests

```sql
CREATE TABLE practice.join_requests (
    request_id INT PRIMARY KEY,
    user_id INT,
    model_name VARCHAR(50),
    tokens INT,
    cost NUMERIC(10,4)
);
```

```sql
INSERT INTO practice.join_requests
VALUES
    (1, 101, 'GPT', 500, 0.005),
    (2, 102, 'Llama', 300, 0.003),
    (3, 101, 'Gemini', 700, 0.007),
    (4, 103, 'GPT', 400, 0.004),
    (5, 106, 'Llama', 600, 0.006);
```

| request_id | user_id | model_name | tokens | cost |
|---:|---:|---|---:|---:|
| 1 | 101 | GPT | 500 | 0.005 |
| 2 | 102 | Llama | 300 | 0.003 |
| 3 | 101 | Gemini | 700 | 0.007 |
| 4 | 103 | GPT | 400 | 0.004 |
| 5 | 106 | Llama | 600 | 0.006 |

A foreign key is intentionally omitted to demonstrate unmatched records.

### Relationship

```text
Users                 API Requests

101 Akshit  ───────── Request 1
            └──────── Request 3

102 Rahul   ───────── Request 2

103 Priya   ───────── Request 4

104 Neha    ───────── No request

105 Aman    ───────── No request

No user     ───────── Request 5 (106)
```

---

# 4. INNER JOIN

Returns only matching records from both tables.

### Syntax

```sql
SELECT columns
FROM table_a
INNER JOIN table_b
ON table_a.id = table_b.id;
```

### Example

```sql
SELECT
    u.username,
    r.request_id,
    r.model_name,
    r.tokens
FROM practice.join_users AS u
INNER JOIN practice.join_requests AS r
    ON u.user_id = r.user_id
ORDER BY r.request_id;
```

### Output

| username | request_id | model_name | tokens |
|---|---:|---|---:|
| Akshit | 1 | GPT | 500 |
| Rahul | 2 | Llama | 300 |
| Akshit | 3 | Gemini | 700 |
| Priya | 4 | GPT | 400 |

**Total rows:** 4

- Neha and Aman are excluded because they have no requests.
- Request 5 is excluded because user 106 does not exist.
- Akshit appears twice because he has two requests.

`JOIN` and `INNER JOIN` are equivalent.

---

# 5. LEFT JOIN

Returns all records from the left table and matching records from the right table.

Unmatched right-side columns contain NULL.

```sql
SELECT
    u.user_id,
    u.username,
    r.request_id,
    r.model_name
FROM practice.join_users AS u
LEFT JOIN practice.join_requests AS r
    ON u.user_id = r.user_id
ORDER BY u.user_id, r.request_id;
```

### Output

| user_id | username | request_id | model_name |
|---:|---|---:|---|
| 101 | Akshit | 1 | GPT |
| 101 | Akshit | 3 | Gemini |
| 102 | Rahul | 2 | Llama |
| 103 | Priya | 4 | GPT |
| 104 | Neha | NULL | NULL |
| 105 | Aman | NULL | NULL |

**Total rows:** 6

`LEFT JOIN` and `LEFT OUTER JOIN` are equivalent.

### Find Users Without API Requests

```sql
SELECT
    u.user_id,
    u.username
FROM practice.join_users AS u
LEFT JOIN practice.join_requests AS r
    ON u.user_id = r.user_id
WHERE r.request_id IS NULL;
```

| user_id | username |
|---:|---|
| 104 | Neha |
| 105 | Aman |

**AI use case:** Identify registered users who have never used the AI application.

---

# 6. RIGHT JOIN

Returns all records from the right table and matching records from the left table.

```sql
SELECT
    u.username,
    r.user_id,
    r.request_id,
    r.model_name
FROM practice.join_users AS u
RIGHT JOIN practice.join_requests AS r
    ON u.user_id = r.user_id
ORDER BY r.request_id;
```

### Output

| username | user_id | request_id | model_name |
|---|---:|---:|---|
| Akshit | 101 | 1 | GPT |
| Rahul | 102 | 2 | Llama |
| Akshit | 101 | 3 | Gemini |
| Priya | 103 | 4 | GPT |
| NULL | 106 | 5 | Llama |

**Total rows:** 5

### Equivalent LEFT JOIN

```sql
SELECT
    u.username,
    r.user_id,
    r.request_id,
    r.model_name
FROM practice.join_requests AS r
LEFT JOIN practice.join_users AS u
    ON r.user_id = u.user_id
ORDER BY r.request_id;
```

**Recommendation:** Prefer LEFT JOIN when reversing table order makes the query easier to understand.

---

# 7. FULL OUTER JOIN

Returns matching and unmatched records from both tables.

```sql
SELECT
    COALESCE(u.user_id, r.user_id) AS user_id,
    u.username,
    r.request_id,
    r.model_name
FROM practice.join_users AS u
FULL OUTER JOIN practice.join_requests AS r
    ON u.user_id = r.user_id
ORDER BY user_id, r.request_id;
```

### Output

| user_id | username | request_id | model_name |
|---:|---|---:|---|
| 101 | Akshit | 1 | GPT |
| 101 | Akshit | 3 | Gemini |
| 102 | Rahul | 2 | Llama |
| 103 | Priya | 4 | GPT |
| 104 | Neha | NULL | NULL |
| 105 | Aman | NULL | NULL |
| 106 | NULL | 5 | Llama |

**Total rows:** 7

### Find All Unmatched Records

```sql
SELECT
    u.user_id,
    u.username,
    r.request_id,
    r.user_id AS request_user_id
FROM practice.join_users AS u
FULL OUTER JOIN practice.join_requests AS r
    ON u.user_id = r.user_id
WHERE u.user_id IS NULL
   OR r.request_id IS NULL;
```

**AI use cases:**

- Dataset reconciliation
- Missing prediction detection
- Comparing two model evaluation datasets
- Data quality auditing

---

# 8. CROSS JOIN

Returns the Cartesian product of two tables.

Every row from the first table is combined with every row from the second table.

### Formula

\[
\text{Total rows} = \text{Rows in A}\times\text{Rows in B}
\]

```sql
SELECT
    u.username,
    r.request_id
FROM practice.join_users AS u
CROSS JOIN practice.join_requests AS r;
```

Total records:

\[
5 \times 5 = 25
\]

## AI Example: Hyperparameter Combinations

```sql
SELECT
    t.temperature,
    m.max_tokens

FROM (
    VALUES (0.2), (0.5), (0.7)
) AS t(temperature)

CROSS JOIN (
    VALUES (512), (1024)
) AS m(max_tokens)

ORDER BY t.temperature, m.max_tokens;
```

### Output

| temperature | max_tokens |
|---:|---:|
| 0.2 | 512 |
| 0.2 | 1024 |
| 0.5 | 512 |
| 0.5 | 1024 |
| 0.7 | 512 |
| 0.7 | 1024 |

Useful for generating model evaluation and hyperparameter combinations.

**Warning:** CROSS JOIN can generate extremely large result sets.

---

# 9. SELF JOIN

A SELF JOIN joins a table with itself using different aliases.

It is a joining technique rather than a separate SQL keyword.

## Example: Find Users from the Same City

```sql
SELECT
    a.username AS user_1,
    b.username AS user_2,
    a.city

FROM practice.join_users AS a

INNER JOIN practice.join_users AS b
    ON a.city = b.city
   AND a.user_id < b.user_id;
```

### Output

| user_1 | user_2 | city |
|---|---|---|
| Akshit | Neha | Bengaluru |

### Why Use `a.user_id < b.user_id`?

It prevents:

- Matching a user with themselves.
- Duplicate reversed pairs such as Akshit–Neha and Neha–Akshit.

### Common Applications

- Employee-manager relationships
- User referral systems
- Comparing model versions
- Finding duplicate records
- Parent-child relationships

---

# 10. NATURAL JOIN

Automatically joins tables using all identically named columns.

```sql
SELECT *
FROM practice.join_users
NATURAL JOIN practice.join_requests;
```

Currently, both tables share only `user_id`, so PostgreSQL joins using that column.

**Production recommendation:** Avoid NATURAL JOIN where possible. Adding another identically named column to both tables can silently change query behaviour.

---

# 11. JOIN Using ON vs USING

## 11.1 ON

Explicitly defines the matching condition.

```sql
SELECT
    u.username,
    r.model_name
FROM practice.join_users AS u
JOIN practice.join_requests AS r
    ON u.user_id = r.user_id;
```

## 11.2 USING

Useful when both tables have an identical joining column name.

```sql
SELECT
    user_id,
    username,
    model_name
FROM practice.join_users
JOIN practice.join_requests
USING (user_id);
```

| ON | USING |
|---|---|
| Supports different column names | Requires matching column names |
| Supports complex conditions | Supports equality conditions |
| Can return both joining columns with `SELECT *` | Combines joining columns in `SELECT *` |

---

# 12. SEMI JOIN

Returns rows from the left table that have at least one matching record in the right table.

PostgreSQL commonly expresses this using `EXISTS`.

```sql
SELECT
    u.user_id,
    u.username
FROM practice.join_users AS u
WHERE EXISTS (
    SELECT 1
    FROM practice.join_requests AS r
    WHERE r.user_id = u.user_id
)
ORDER BY u.user_id;
```

### Output

| user_id | username |
|---:|---|
| 101 | Akshit |
| 102 | Rahul |
| 103 | Priya |

Akshit appears once even though he has two API requests.

### INNER JOIN vs SEMI JOIN

| INNER JOIN | SEMI JOIN |
|---|---|
| Returns matching row combinations | Returns qualifying left-side rows |
| Can repeat left records | Does not multiply left records |
| Can retrieve columns from both tables | Returns left-side columns |

---

# 13. ANTI JOIN

Returns rows from the left table that have no corresponding match in the right table.

## Using NOT EXISTS

```sql
SELECT
    u.user_id,
    u.username
FROM practice.join_users AS u
WHERE NOT EXISTS (
    SELECT 1
    FROM practice.join_requests AS r
    WHERE r.user_id = u.user_id
)
ORDER BY u.user_id;
```

### Output

| user_id | username |
|---:|---|
| 104 | Neha |
| 105 | Aman |

### AI Use Cases

- Documents without embeddings
- Users without conversations
- Models without evaluations
- Requests without predictions
- Unprocessed dataset records

`NOT EXISTS` also avoids the NULL-related problems commonly encountered with `NOT IN`.

---

# 14. LATERAL JOIN

A LATERAL JOIN allows a subquery to reference columns from preceding tables in the FROM clause.

**Important PostgreSQL feature for advanced AI applications.**

## Example: Highest Request ID per User

Assume higher request IDs represent later requests in this practice dataset.

```sql
SELECT
    u.username,
    latest.request_id,
    latest.model_name

FROM practice.join_users AS u

LEFT JOIN LATERAL (

    SELECT request_id, model_name

    FROM practice.join_requests AS r

    WHERE r.user_id = u.user_id

    ORDER BY request_id DESC

    LIMIT 1

) AS latest ON TRUE

ORDER BY u.user_id;
```

### Output

| username | request_id | model_name |
|---|---:|---|
| Akshit | 3 | Gemini |
| Rahul | 2 | Llama |
| Priya | 4 | GPT |
| Neha | NULL | NULL |
| Aman | NULL | NULL |

For production applications, use a timestamp and unique tie-breaker to identify the latest request.

### AI Use Cases

- Top-K documents per query
- Latest conversation per user
- Best prediction per model
- Most recent evaluation per model

---

# 15. Equi JOIN vs Non-Equi JOIN

## Equi JOIN

Uses the equality operator.

```sql
SELECT *
FROM practice.join_users AS u
JOIN practice.join_requests AS r
    ON u.user_id = r.user_id;
```

## Non-Equi JOIN

Uses comparison or range conditions.

### Example: Token Usage Classification

```sql
SELECT
    r.request_id,
    r.tokens,
    t.category

FROM practice.join_requests AS r

JOIN (
    VALUES
        (0, 300, 'Low'),
        (301, 500, 'Medium'),
        (501, 1000, 'High')
) AS t(min_tokens, max_tokens, category)

ON r.tokens BETWEEN t.min_tokens AND t.max_tokens

ORDER BY r.request_id;
```

| request_id | tokens | category |
|---:|---:|---|
| 1 | 500 | Medium |
| 2 | 300 | Low |
| 3 | 700 | High |
| 4 | 400 | Medium |
| 5 | 600 | High |

---

# 16. JOIN with GROUP BY and HAVING

## User-Wise API Usage Report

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

GROUP BY u.user_id, u.username

ORDER BY total_tokens DESC, u.user_id;
```

### Expected Output

| Username | Requests | Tokens | Cost |
|---|---:|---:|---:|
| Akshit | 2 | 1200 | 0.012 |
| Priya | 1 | 400 | 0.004 |
| Rahul | 1 | 300 | 0.003 |
| Neha | 0 | 0 | 0 |
| Aman | 0 | 0 | 0 |

### Find High-Usage Users

```sql
SELECT
    u.username,
    SUM(r.tokens) AS total_tokens

FROM practice.join_users AS u

INNER JOIN practice.join_requests AS r
    ON u.user_id = r.user_id

GROUP BY u.user_id, u.username

HAVING SUM(r.tokens) > 500;
```

| username | total_tokens |
|---|---:|
| Akshit | 1200 |

---

# 17. Important Interview Concept: ON vs WHERE

## Filter Inside ON

```sql
SELECT
    u.username,
    r.model_name

FROM practice.join_users AS u

LEFT JOIN practice.join_requests AS r
    ON u.user_id = r.user_id
   AND r.model_name = 'GPT';
```

Returns all five users, including users without GPT requests.

## Filter Inside WHERE

```sql
SELECT
    u.username,
    r.model_name

FROM practice.join_users AS u

LEFT JOIN practice.join_requests AS r
    ON u.user_id = r.user_id

WHERE r.model_name = 'GPT';
```

Returns only Akshit and Priya.

| Filter in ON | Filter in WHERE |
|---|---|
| Controls matching records | Filters joined results |
| Preserves unmatched left rows | Can remove unmatched left rows |
| Applied during matching | Applied after joining |

This distinction is critical when writing LEFT JOIN queries.

---

# 18. Joining Multiple Tables

Create a third table.

```sql
CREATE TABLE practice.join_models (
    model_name VARCHAR(50) PRIMARY KEY,
    provider VARCHAR(50)
);
```

```sql
INSERT INTO practice.join_models
VALUES
    ('GPT', 'OpenAI'),
    ('Llama', 'Meta'),
    ('Gemini', 'Google');
```

### Three-Table JOIN

```sql
SELECT
    u.username,
    r.request_id,
    r.model_name,
    m.provider,
    r.tokens,
    r.cost

FROM practice.join_users AS u

JOIN practice.join_requests AS r
    ON u.user_id = r.user_id

JOIN practice.join_models AS m
    ON r.model_name = m.model_name

ORDER BY r.request_id;
```

### Output

| Username | Request | Model | Provider | Tokens |
|---|---:|---|---|---:|
| Akshit | 1 | GPT | OpenAI | 500 |
| Rahul | 2 | Llama | Meta | 300 |
| Akshit | 3 | Gemini | Google | 700 |
| Priya | 4 | GPT | OpenAI | 400 |

---

# 19. JOIN Comparison Summary

Based on our practice dataset:

| JOIN | Returned Rows |
|---|---:|
| INNER JOIN | 4 |
| LEFT JOIN | 6 |
| RIGHT JOIN | 5 |
| FULL OUTER JOIN | 7 |
| CROSS JOIN | 25 |
| SEMI JOIN | 3 |
| ANTI JOIN | 2 |

---

# 20. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| Missing joining condition | Specify the required matching condition |
| Incorrect joining columns | Verify table relationships |
| Ambiguous column names | Use table aliases |
| Using WHERE incorrectly with LEFT JOIN | Understand ON vs WHERE |
| Using COUNT(*) to count matched child records | Use COUNT(child.primary_key) |
| Hiding duplicate rows using DISTINCT | Investigate relationship cardinality |
| Joining multiple one-to-many tables directly before aggregation | Aggregate child tables separately when needed |
| Using NATURAL JOIN in changing schemas | Prefer explicit ON or USING |
| Using NOT IN with nullable data | Prefer NOT EXISTS |

**Important:** JOINs can multiply records and silently inflate token usage, billing totals and evaluation metrics.

---

# 21. Practice Problems

## 🟢 Beginner

1. Retrieve all users with their matching API requests using INNER JOIN.
2. Retrieve all users, including those without requests.
3. Retrieve all requests, including those without registered users.
4. Retrieve all matched and unmatched records.
5. Find users who have never made an API request.
6. Find requests belonging to missing users.
7. Retrieve usernames and model names for GPT requests.
8. Find users living in the same city.
9. Generate every possible user-model combination.
10. Retrieve all users who have used at least one model.

## 🟡 Intermediate

11. Calculate total token usage per user.
12. Calculate total API cost per user, including users with zero requests.
13. Find users who have made more than one request.
14. Retrieve the highest-token request for each user.
15. Find users who have used both GPT and Gemini.
16. Find users who have never used GPT.
17. Calculate provider-wise token consumption using three tables.
18. Retrieve all users with their latest request.
19. Find models used by more than one registered user.
20. Find users whose total token consumption exceeds 500.

## 🔴 Advanced

### Problem 21. AI Billing Report

Using all three practice tables, generate:

- User ID
- Username
- Total API requests
- Unique models used
- Unique providers used
- Total token consumption
- Total cost
- Average request cost

Include users without requests.

### Problem 22. Data Quality Audit

Identify:

- Users without requests
- Requests without users
- Requests without registered models
- Models without requests
- Duplicate user-model combinations

### Problem 23. Model Recommendation Comparison

Generate all possible user-model combinations and identify models each user has never used.

Use:

- CROSS JOIN
- LEFT JOIN or NOT EXISTS

### Problem 24. Top-K Requests per User

Using LATERAL JOIN, retrieve the two highest-token requests for every user.

Requirements:

- Include users without requests.
- Sort by token consumption.
- Handle equal token counts deterministically.

### Problem 25. Prevent Double Counting

Suppose an application contains:

```text
Users
  ├── API Requests (One-to-Many)
  └── Payments     (One-to-Many)
```

A user has three requests and two payments.

- Predict the row count after directly joining both child tables.
- Calculate total request cost.
- Calculate total payment amount.
- Prevent duplicated financial calculations.

Use separate pre-aggregation queries before joining the results.

---

# 22. Interview Questions

1. Explain INNER JOIN vs LEFT JOIN.
2. What is the difference between LEFT JOIN and LEFT OUTER JOIN?
3. How does FULL OUTER JOIN work?
4. What is a Cartesian product?
5. When would you use a SELF JOIN?
6. What is the difference between ON and USING?
7. Why can NATURAL JOIN be dangerous?
8. What is the difference between INNER JOIN and SEMI JOIN?
9. How do you find records missing from another table?
10. Explain LEFT JOIN with WHERE vs ON.
11. Can a JOIN return more rows than either input table?
12. Why do duplicate records appear after joining tables?
13. What is a LATERAL JOIN?
14. Why is COUNT(*) sometimes incorrect with LEFT JOIN?
15. How would you prevent double counting in an AI billing system?

**Notes:** `11-sql-joins.md`

**Practice:** `11-sql-joins-practice.sql`

**Dataset:** `11-joins-dataset.sql`


## Study Priority

| Topic | Priority |
|---|---|
| INNER JOIN | Very High |
| LEFT JOIN | Very High |
| Multiple-table JOINs | Very High |
| JOIN with GROUP BY | Very High |
| ON vs WHERE | Very High |
| SEMI and ANTI JOIN | Very High |
| Duplicate prevention | Very High |
| SELF JOIN | High |
| FULL OUTER JOIN | High |
| CROSS JOIN | High |
| LATERAL JOIN | High |
| RIGHT JOIN | Medium |
| NATURAL JOIN | Low |

**My recommendation:** JOINs are among the most important SQL topics for interviews and real-world engineering. Before moving forward, make sure you can solve at least 20 of these 25 problems independently, especially the billing and double-counting problems.