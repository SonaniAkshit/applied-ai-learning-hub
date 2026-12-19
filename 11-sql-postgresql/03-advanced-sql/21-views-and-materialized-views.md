# 21. Views and Materialized Views

**Module 03 — Advanced SQL**

## 1. What is a View?

A View is a virtual table created using a saved SQL query. It stores the query definition and retrieves data from underlying tables when accessed.

**AI use cases:**

- Model performance dashboards
- User billing reports
- AI prediction analytics
- Document retrieval pipelines
- Simplifying complex queries
- Restricting access to sensitive columns

### How a View Works

```text
Original Database Tables
          ↓
      Saved Query
          ↓
         View
          ↓
   Application / API
```

**Practice datasets:** `practice.models` and `practice.ai_performance` from previous topics.

---

# 2. Creating a View

### Syntax

```sql
CREATE VIEW view_name AS
SELECT columns
FROM table_name
WHERE condition;
```

## 2.1 View for Active AI Models

```sql
CREATE VIEW practice.active_models AS

SELECT
    model_id,
    model_name,
    provider,
    accuracy,
    latency_ms,
    cost

FROM practice.models

WHERE is_active = TRUE;
```

### Access the View

```sql
SELECT *
FROM practice.active_models;
```

### Filter View Records

```sql
SELECT model_name, accuracy
FROM practice.active_models
WHERE accuracy >= 95
ORDER BY accuracy DESC;
```

| Model | Accuracy |
|---|---:|
| Model_E | 97.00 |
| Model_I | 97.00 |
| Model_A | 95.50 |

Changes to the underlying data are reflected when the view is queried again, subject to transaction visibility.

---

# 3. View with Aggregation

Create a reusable provider performance report.

```sql
CREATE VIEW practice.provider_performance AS

SELECT
    provider,

    COUNT(*) AS total_models,

    ROUND(AVG(accuracy), 2) AS avg_accuracy,

    ROUND(AVG(latency_ms), 2) AS avg_latency,

    ROUND(AVG(cost), 6) AS avg_cost

FROM practice.models

GROUP BY provider;
```

```sql
SELECT *
FROM practice.provider_performance
ORDER BY avg_accuracy DESC;
```

### Expected Output

| Provider | Models | Avg Accuracy | Avg Latency |
|---|---:|---:|---:|
| Google | 3 | 94.33 | 130.00 |
| Anthropic | 1 | 94.00 | 130.00 |
| Meta | 3 | 90.50 | 186.67 |
| OpenAI | 3 | 90.50 | 206.67 |

---

# 4. View with JOIN

Create a reusable user billing report.

```sql
CREATE VIEW practice.user_billing AS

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

### Retrieve Billing Information

```sql
SELECT *
FROM practice.user_billing
ORDER BY total_cost DESC, user_id;
```

| Username | Requests | Tokens | Cost |
|---|---:|---:|---:|
| Akshit | 2 | 1200 | 0.012 |
| Priya | 1 | 400 | 0.004 |
| Rahul | 1 | 300 | 0.003 |
| Neha | 0 | 0 | 0 |
| Aman | 0 | 0 | 0 |

The application can now reuse this query through a single view.

```sql
SELECT *
FROM practice.user_billing
WHERE user_id = 101;
```

---

# 5. Modifying and Deleting Views

## 5.1 CREATE OR REPLACE VIEW

Updates an existing view's query definition.

```sql
CREATE OR REPLACE VIEW practice.active_models AS

SELECT
    model_id,
    model_name,
    provider,
    accuracy,
    latency_ms,
    cost

FROM practice.models

WHERE is_active = TRUE
  AND accuracy >= 90;
```

Existing output columns must retain compatible names, order and data types. Additional columns can be appended. [postgresql.org](https://www.postgresql.org/docs/current/sql-createview.html?utm_source=chatgpt.com)

## 5.2 Rename View

```sql
ALTER VIEW practice.active_models
RENAME TO qualified_models;
```

## 5.3 Delete View

```sql
DROP VIEW IF EXISTS practice.qualified_models;
```

Dropping a regular view preserves its underlying table data.

## 5.4 List Existing Views

```sql
SELECT
    table_schema,
    table_name

FROM information_schema.views

WHERE table_schema = 'practice';
```

## 5.5 View Definition

```sql
SELECT pg_get_viewdef(
    'practice.user_billing'::regclass,
    TRUE
);
```

---

# 6. Updatable Views

PostgreSQL can automatically update certain simple views.

```sql
CREATE VIEW practice.low_latency_models AS

SELECT
    model_id,
    model_name,
    latency_ms

FROM practice.models

WHERE latency_ms <= 150;
```

### Update Through View

```sql
BEGIN;

UPDATE practice.low_latency_models

SET latency_ms = 110

WHERE model_id = 1

RETURNING *;

ROLLBACK;
```

The update affects the underlying table.

### Automatically Updatable Views

Generally require:

- A single underlying table or updatable view.
- No GROUP BY or HAVING.
- No aggregate or window functions.
- No DISTINCT.
- No LIMIT or OFFSET.
- No set operations.

Complex views containing JOINs and aggregations are generally read-only unless additional mechanisms are implemented.

---

# 7. WITH CHECK OPTION

Prevents inserts or updates through a view from creating records that violate its filtering condition.

```sql
CREATE VIEW practice.valid_models AS

SELECT
    model_id,
    model_name,
    accuracy

FROM practice.models

WHERE accuracy >= 90

WITH CHECK OPTION;
```

### Valid Update

```sql
UPDATE practice.valid_models
SET accuracy = 96
WHERE model_id = 1;
```

### Invalid Update

```sql
UPDATE practice.valid_models
SET accuracy = 50
WHERE model_id = 1;
```

The second update fails because the modified row would no longer satisfy the view condition.

---

# 8. Materialized Views

A Materialized View stores the actual result of a query physically in the database.

It is useful when a query is computationally expensive and its results are accessed repeatedly.

### How It Works

```text
Original Database Tables
          ↓
     Execute Query
          ↓
 Store Calculated Results
          ↓
    Materialized View
          ↓
    Fast Read Access

REFRESH → Recalculate Results
```

**AI use cases:**

- Monthly token consumption reports
- Daily model performance summaries
- Large-scale cost dashboards
- Historical evaluation analytics
- Precomputed document statistics

---

# 9. Creating a Materialized View

### Syntax

```sql
CREATE MATERIALIZED VIEW view_name AS
SELECT columns
FROM table_name;
```

## AI Model Performance Summary

```sql
CREATE MATERIALIZED VIEW practice.model_summary AS

SELECT
    model_name,

    COUNT(*) AS total_requests,

    SUM(tokens) AS total_tokens,

    SUM(cost) AS total_cost,

    ROUND(AVG(latency_ms), 2) AS avg_latency,

    MAX(latency_ms) AS max_latency

FROM practice.ai_performance

GROUP BY model_name;
```

### Retrieve Results

```sql
SELECT *
FROM practice.model_summary
ORDER BY model_name;
```

### Expected Output

| Model | Requests | Tokens | Cost | Avg Latency | Max Latency |
|---|---:|---:|---:|---:|---:|
| GPT | 5 | 3000 | 0.030 | 180.00 | 250 |
| Llama | 3 | 1700 | 0.017 | 133.33 | 160 |

---

# 10. Refreshing Materialized Views

Materialized views do not automatically reflect changes in their underlying tables.

```sql
REFRESH MATERIALIZED VIEW practice.model_summary;
```

### Practical Experiment

```sql
BEGIN;

UPDATE practice.ai_performance
SET tokens = tokens + 100
WHERE request_id = 1;
```

### Check Materialized View

```sql
SELECT model_name, total_tokens
FROM practice.model_summary
WHERE model_name = 'GPT';
```

```text
GPT | 3000
```

### Refresh

```sql
REFRESH MATERIALIZED VIEW practice.model_summary;
```

```sql
SELECT model_name, total_tokens
FROM practice.model_summary
WHERE model_name = 'GPT';
```

```text
GPT | 3100
```

### Restore Original Dataset

```sql
ROLLBACK;
```

This demonstrates how materialized views can contain stale data until refreshed.

---

# 11. WITH DATA vs WITH NO DATA

## WITH DATA

Executes the query and stores its result immediately.

```sql
CREATE MATERIALIZED VIEW practice.model_costs AS

SELECT model_name, SUM(cost) AS total_cost
FROM practice.ai_performance
GROUP BY model_name

WITH DATA;
```

This is the default behaviour.

## WITH NO DATA

Creates the materialized view without initially populating it.

```sql
CREATE MATERIALIZED VIEW practice.token_report AS

SELECT model_name, SUM(tokens) AS total_tokens
FROM practice.ai_performance
GROUP BY model_name

WITH NO DATA;
```

Populate it before querying:

```sql
REFRESH MATERIALIZED VIEW practice.token_report;
```

A materialized view created with `WITH NO DATA` cannot be queried until populated. [postgresql.org](https://www.postgresql.org/docs/current/sql-creatematerializedview.html?utm_source=chatgpt.com)

---

# 12. Indexing Materialized Views

Materialized views support indexes because they store physical query results.

```sql
CREATE UNIQUE INDEX idx_model_summary_name

ON practice.model_summary(model_name);
```

### Query Using Indexed Column

```sql
SELECT *
FROM practice.model_summary
WHERE model_name = 'GPT';
```

An index may improve lookup performance for sufficiently large datasets.

---

# 13. Concurrent Refresh

A normal refresh can block other sessions from reading the materialized view during refresh.

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY
    practice.model_summary;
```

### Requirements

- The materialized view must already be populated.
- A qualifying UNIQUE index must exist.
- The index must cover all rows and use ordinary columns.
- Only one refresh can run at a time on the same materialized view. [postgresql.org](https://www.postgresql.org/docs/current/sql-refreshmaterializedview.html?utm_source=chatgpt.com)

| Normal Refresh | Concurrent Refresh |
|---|---|
| Blocks concurrent reads during refresh | Allows concurrent reads |
| No unique index requirement | Requires qualifying unique index |
| Often requires fewer resources | Can require additional processing |
| Suitable for maintenance windows | Useful for live dashboards |

---

# 14. View vs Materialized View

**Important interview topic.**

| Feature | View | Materialized View |
|---|---|---|
| Stores query definition | Yes | Yes |
| Stores query results | No | Yes |
| Data freshness | Current transaction-visible data | As of last refresh |
| Query execution | When accessed | When created or refreshed |
| Additional storage | Minimal | Required for results |
| Direct indexing | No | Yes |
| Manual refresh | No | Yes |
| Direct data modification | Possible for simple views | Not supported |
| Expensive analytics | Recalculates results | Can serve precomputed results |
| AI use case | Current account information | Historical performance dashboard |

**Key takeaway:** A regular view simplifies access to current data. A materialized view trades storage and data freshness for potentially faster reads.

---

# 15. CTE vs View vs Materialized View

| Feature | CTE | View | Materialized View |
|---|---|---|---|
| Keyword | WITH | CREATE VIEW | CREATE MATERIALIZED VIEW |
| Lifetime | Single statement | Until dropped | Until dropped |
| Reusable across queries | No | Yes | Yes |
| Persistent query results | No | No | Yes |
| Index support | No | No | Yes |
| Refresh required | No | No | Yes |
| Best use | Query organization | Reusable query logic | Expensive repeated analytics |

---

# 16. Production AI Example — Monitoring Dashboard

Create a materialized view for daily model analytics.

```sql
CREATE MATERIALIZED VIEW practice.daily_ai_dashboard AS

SELECT
    request_date,
    model_name,

    COUNT(*) AS total_requests,

    SUM(tokens) AS total_tokens,

    SUM(cost) AS total_cost,

    ROUND(AVG(latency_ms), 2) AS avg_latency,

    ROUND(
        (
            PERCENTILE_CONT(0.95)
            WITHIN GROUP (ORDER BY latency_ms)
        )::NUMERIC,
        2
    ) AS p95_latency,

    ROUND(
        SUM(cost) * 1000
        / NULLIF(SUM(tokens), 0),
        6
    ) AS cost_per_1000_tokens

FROM practice.ai_performance

GROUP BY request_date, model_name;
```

### Create Unique Index

```sql
CREATE UNIQUE INDEX idx_daily_ai_dashboard

ON practice.daily_ai_dashboard(
    request_date,
    model_name
);
```

### Retrieve Dashboard Data

```sql
SELECT *
FROM practice.daily_ai_dashboard
ORDER BY request_date DESC, model_name;
```

### Refresh Dashboard

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY
    practice.daily_ai_dashboard;
```

### Suggested Refresh Strategy

| Application Feature | Approach |
|---|---|
| Current user credit balance | Base table or regular view |
| Live conversation history | Base table or regular view |
| Model leaderboard | Periodically refreshed materialized view |
| Daily token analytics | Materialized view |
| Historical API costs | Materialized view |
| Monthly performance report | Materialized view |

Refresh frequency should depend on acceptable data staleness and query cost. Small tables may gain little from materialization.

---

# 17. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| Assuming views store query results | Understand virtual views |
| Expecting automatic materialized view updates | Implement a refresh strategy |
| Creating indexes directly on regular views | Index underlying tables |
| Using stale data for billing decisions | Query current transactional data |
| Using concurrent refresh without a unique index | Create a qualifying index |
| Assuming every view is updatable | Check view complexity |
| Assuming views guarantee result ordering | Use explicit ORDER BY |
| Dropping views using CASCADE carelessly | Check dependent objects |

---

# 18. Practice Problems

## 🟢 Beginner

1. Create a view containing active AI models.
2. Create a view containing models with accuracy above 95%.
3. Create a view containing models with latency below 150 ms.
4. Retrieve records from an existing view.
5. Modify a view using CREATE OR REPLACE VIEW.
6. Rename a practice view.
7. List all views in the `practice` schema.
8. Create a materialized view containing total requests per model.
9. Refresh a materialized view.
10. Display the SQL definition of a view.

## 🟡 Intermediate

11. Create a provider-wise performance summary view.
12. Create a user billing view using LEFT JOIN and GROUP BY.
13. Create a view showing users without API requests.
14. Create a view containing models performing above average.
15. Create an updatable view with CHECK OPTION.
16. Create a materialized view with NO DATA and populate it.
17. Create a unique index on a materialized view.
18. Perform a concurrent refresh.
19. Compare regular and materialized view results after updating source data.
20. Create a view showing the top three models per provider using ROW_NUMBER.

---

## 🔴 Advanced

### Problem 21. AI Cost Analytics

Create a materialized view containing:

- Model name
- Total requests
- Total tokens
- Total cost
- Average cost per request
- Cost per 1,000 tokens
- Average latency
- P95 latency

Create a qualifying unique index and test concurrent refresh.

### Problem 22. Data Freshness Experiment

Create a regular view and a materialized view using identical SQL queries.

Perform:

- INSERT into the base table.
- UPDATE an existing record.
- DELETE a record.
- Compare both views after each operation.
- Refresh the materialized view.
- Verify that results match.

Use a transaction and rollback to preserve your dataset.

### Problem 23. AI Model Leaderboard

Create a reusable view containing:

- Provider
- Model name
- Accuracy
- Latency
- Cost
- Accuracy rank
- Cost rank
- Provider-specific rank
- Deployment eligibility

Use window functions and CASE expressions.

### Problem 24. Performance Benchmarking

Generate 100,000 simulated API request records using `generate_series()`.

Compare execution plans for:

- Original aggregate query
- Regular view
- Materialized view
- Indexed materialized view

Use `EXPLAIN ANALYZE` and compare execution time, planning time and rows scanned.

---

# 19. Interview Questions

1. What is a SQL view?
2. Does a regular view store physical data?
3. What is a materialized view?
4. What is the difference between a view and a materialized view?
5. Can we perform INSERT, UPDATE and DELETE through views?
6. What is WITH CHECK OPTION?
7. Can we create an index on a regular view?
8. Why can materialized views improve performance?
9. What happens when underlying table data changes?
10. What is concurrent refresh?
11. Why does concurrent refresh require a unique index?
12. What is the difference between a CTE and a view?
13. When should you avoid materialized views?
14. How would you design a daily AI performance dashboard?
15. Would you use a materialized view to check a user's current token balance? Why?

**Notes:** `21-views-and-materialized-views.md`

**Practice:** `21-views-practice.sql`

**Mini-project:** `21-ai-monitoring-dashboard.sql`

## Study Priority

| Topic | Priority |
|---|---|
| CREATE VIEW | Very High |
| Views with JOIN and aggregation | Very High |
| Materialized views | Very High |
| View vs materialized view | Very High |
| Refresh mechanisms | High |
| Concurrent refresh | High |
| Indexing materialized views | High |
| CTE vs View | High |
| Updatable views | Medium |
| WITH CHECK OPTION | Medium |

**Key takeaway:** Use regular views for reusable database queries and materialized views for expensive, frequently accessed analytics where some data staleness is acceptable.