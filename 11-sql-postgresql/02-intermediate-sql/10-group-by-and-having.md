# 10. GROUP BY and HAVING in PostgreSQL

**Module 02 — Intermediate SQL**

## 1. Quick Overview

| Clause | Purpose |
|---|---|
| `WHERE` | Filter individual rows before aggregation |
| `GROUP BY` | Group rows containing matching values |
| `HAVING` | Filter groups after aggregation |
| `ORDER BY` | Sort final results |

**AI use cases:**

- Model-wise performance analysis
- User-wise token consumption
- Daily API cost monitoring
- Provider-wise accuracy comparison
- Identifying high-latency models
- Detecting users exceeding usage limits

---

# 2. Practice Dataset

Use the existing `practice.models` table from Topic 07.

```sql
SELECT *
FROM practice.models
ORDER BY model_id;
```

| Model | Provider | Accuracy | Latency | Cost | Active |
|---|---|---:|---:|---:|---|
| Model_A | OpenAI | 95.50 | 120 | 0.005 | TRUE |
| Model_B | Google | 89.00 | 180 | 0.003 | TRUE |
| Model_C | Meta | 92.50 | 150 | 0.002 | TRUE |
| Model_D | OpenAI | 85.00 | 300 | 0.008 | FALSE |
| Model_E | Google | 97.00 | 100 | 0.006 | TRUE |
| Model_F | Meta | 88.50 | 250 | 0.001 | FALSE |
| Model_G | Anthropic | 94.00 | 130 | 0.004 | TRUE |
| Model_H | OpenAI | 91.00 | 200 | 0.007 | TRUE |
| Model_I | Google | 97.00 | 110 | 0.005 | TRUE |
| Model_J | Meta | NULL | 160 | 0.002 | TRUE |

All metrics are fictional practice data.

---

# 3. GROUP BY

The `GROUP BY` clause combines rows containing matching values into groups, allowing aggregate calculations for each group.

### Syntax

```sql
SELECT column_name, aggregate_function(column_name)
FROM table_name
GROUP BY column_name;
```

### How GROUP BY Works

```text
10 Model Records
        ↓
GROUP BY provider
        ↓
OpenAI    → 3 models
Google    → 3 models
Meta      → 3 models
Anthropic → 1 model
        ↓
Aggregate each group
```

## 3.1 Count Models per Provider

```sql
SELECT
    provider,
    COUNT(*) AS total_models
FROM practice.models
GROUP BY provider
ORDER BY provider;
```

| provider | total_models |
|---|---:|
| Anthropic | 1 |
| Google | 3 |
| Meta | 3 |
| OpenAI | 3 |

## 3.2 Average Accuracy per Provider

```sql
SELECT
    provider,
    ROUND(AVG(accuracy), 2) AS avg_accuracy
FROM practice.models
GROUP BY provider
ORDER BY avg_accuracy DESC;
```

| provider | avg_accuracy |
|---|---:|
| Google | 94.33 |
| Anthropic | 94.00 |
| Meta | 90.50 |
| OpenAI | 90.50 |

## 3.3 Total Cost per Provider

```sql
SELECT
    provider,
    SUM(cost) AS total_cost
FROM practice.models
GROUP BY provider
ORDER BY total_cost DESC;
```

| provider | total_cost |
|---|---:|
| OpenAI | 0.0200 |
| Google | 0.0140 |
| Meta | 0.0050 |
| Anthropic | 0.0040 |

## 3.4 Maximum and Minimum Accuracy

```sql
SELECT
    provider,
    MAX(accuracy) AS highest_accuracy,
    MIN(accuracy) AS lowest_accuracy
FROM practice.models
GROUP BY provider
ORDER BY provider;
```

| provider | highest_accuracy | lowest_accuracy |
|---|---:|---:|
| Anthropic | 94.00 | 94.00 |
| Google | 97.00 | 89.00 |
| Meta | 92.50 | 88.50 |
| OpenAI | 95.50 | 85.00 |

---

# 4. GROUP BY with Multiple Aggregate Functions

Generate a complete provider performance report.

```sql
SELECT
    provider,

    COUNT(*) AS total_models,

    COUNT(accuracy) AS evaluated_models,

    ROUND(AVG(accuracy), 2) AS avg_accuracy,

    ROUND(AVG(latency_ms), 2) AS avg_latency,

    MIN(cost) AS lowest_cost,

    MAX(cost) AS highest_cost

FROM practice.models

GROUP BY provider
ORDER BY avg_accuracy DESC, provider;
```

### Expected Output

| Provider | Models | Evaluated | Avg Accuracy | Avg Latency |
|---|---:|---:|---:|---:|
| Google | 3 | 3 | 94.33 | 130.00 |
| Anthropic | 1 | 1 | 94.00 | 130.00 |
| Meta | 3 | 2 | 90.50 | 186.67 |
| OpenAI | 3 | 3 | 90.50 | 206.67 |

Notice that Meta has three models but only two evaluated accuracy scores.

---

# 5. GROUP BY Multiple Columns

Multiple-column grouping creates a separate group for each unique combination of values.

```sql
SELECT
    provider,
    is_active,
    COUNT(*) AS total_models
FROM practice.models
GROUP BY provider, is_active
ORDER BY provider, is_active DESC;
```

| provider | is_active | total_models |
|---|---|---:|
| Anthropic | TRUE | 1 |
| Google | TRUE | 3 |
| Meta | TRUE | 2 |
| Meta | FALSE | 1 |
| OpenAI | TRUE | 2 |
| OpenAI | FALSE | 1 |

### AI Applications

```sql
GROUP BY user_id, model_name
```

Calculates model usage for each user.

```sql
GROUP BY model_name, request_date
```

Calculates daily model usage.

```sql
GROUP BY provider, model_version
```

Calculates provider and version-specific performance.

---

# 6. GROUP BY with WHERE

`WHERE` filters individual records before grouping.

### Example: Average Accuracy of Active Models

```sql
SELECT
    provider,
    COUNT(*) AS active_models,
    ROUND(AVG(accuracy), 2) AS avg_accuracy
FROM practice.models
WHERE is_active = TRUE
GROUP BY provider
ORDER BY provider;
```

| provider | active_models | avg_accuracy |
|---|---:|---:|
| Anthropic | 1 | 94.00 |
| Google | 3 | 94.33 |
| Meta | 2 | 92.50 |
| OpenAI | 2 | 93.25 |

---

# 7. HAVING

The `HAVING` clause filters aggregated groups based on specified conditions.

### Syntax

```sql
SELECT column_name, aggregate_function(column_name)
FROM table_name
GROUP BY column_name
HAVING aggregate_function(column_name) condition;
```

## 7.1 Providers Having More Than Two Models

```sql
SELECT
    provider,
    COUNT(*) AS total_models
FROM practice.models
GROUP BY provider
HAVING COUNT(*) > 2
ORDER BY provider;
```

| provider | total_models |
|---|---:|
| Google | 3 |
| Meta | 3 |
| OpenAI | 3 |

## 7.2 Providers with Average Accuracy Above 92%

```sql
SELECT
    provider,
    ROUND(AVG(accuracy), 2) AS avg_accuracy
FROM practice.models
GROUP BY provider
HAVING AVG(accuracy) > 92
ORDER BY avg_accuracy DESC;
```

| provider | avg_accuracy |
|---|---:|
| Google | 94.33 |
| Anthropic | 94.00 |

## 7.3 HAVING with Multiple Conditions

```sql
SELECT
    provider,
    COUNT(*) AS total_models,
    ROUND(AVG(accuracy), 2) AS avg_accuracy,
    ROUND(AVG(latency_ms), 2) AS avg_latency

FROM practice.models

GROUP BY provider

HAVING COUNT(*) >= 2
   AND AVG(accuracy) >= 90
   AND AVG(latency_ms) < 200

ORDER BY avg_accuracy DESC;
```

| provider | total_models | avg_accuracy | avg_latency |
|---|---:|---:|---:|
| Google | 3 | 94.33 | 130.00 |
| Meta | 3 | 90.50 | 186.67 |

---

# 8. WHERE vs HAVING

**Very important interview question.**

| Feature | WHERE | HAVING |
|---|---|---|
| Filters | Individual rows | Groups |
| Execution | Before grouping | After grouping |
| Direct aggregate conditions | No | Yes |
| Requires GROUP BY | No | No |
| Example | `accuracy > 90` | `AVG(accuracy) > 90` |

### WHERE Example

```sql
SELECT *
FROM practice.models
WHERE accuracy > 90;
```

Retrieves individual models with accuracy above 90%.

### HAVING Example

```sql
SELECT
    provider,
    AVG(accuracy)
FROM practice.models
GROUP BY provider
HAVING AVG(accuracy) > 90;
```

Retrieves providers whose average accuracy exceeds 90%.

### HAVING Without GROUP BY

```sql
SELECT COUNT(*) AS total_models
FROM practice.models
HAVING COUNT(*) > 5;
```

The entire input is treated as one group.

---

# 9. Combining WHERE, GROUP BY and HAVING

### Business Requirements

- Consider active models only.
- Group models by provider.
- Require at least two active models.
- Require average accuracy above 92%.
- Sort by average accuracy.

```sql
SELECT
    provider,
    COUNT(*) AS active_models,
    ROUND(AVG(accuracy), 2) AS avg_accuracy

FROM practice.models

WHERE is_active = TRUE

GROUP BY provider

HAVING COUNT(*) >= 2
   AND AVG(accuracy) > 92

ORDER BY avg_accuracy DESC;
```

### Expected Output

| provider | active_models | avg_accuracy |
|---|---:|---:|
| Google | 3 | 94.33 |
| OpenAI | 2 | 93.25 |
| Meta | 2 | 92.50 |

### Logical Execution Order

```text
FROM
  ↓
WHERE
  ↓
GROUP BY
  ↓
HAVING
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

---

# 10. GROUP BY with FILTER

Calculate multiple conditional metrics for each group.

```sql
SELECT
    provider,

    COUNT(*) AS total_models,

    COUNT(*) FILTER (
        WHERE is_active
    ) AS active_models,

    COUNT(*) FILTER (
        WHERE NOT is_active
    ) AS inactive_models,

    COUNT(*) FILTER (
        WHERE accuracy >= 95
    ) AS high_accuracy_models

FROM practice.models

GROUP BY provider
ORDER BY provider;
```

| Provider | Total | Active | Inactive | Accuracy ≥ 95 |
|---|---:|---:|---:|---:|
| Anthropic | 1 | 1 | 0 | 0 |
| Google | 3 | 3 | 0 | 2 |
| Meta | 3 | 2 | 1 | 0 |
| OpenAI | 3 | 2 | 1 | 1 |

### WHERE vs HAVING vs FILTER

| Clause | Responsibility |
|---|---|
| WHERE | Filter input rows |
| GROUP BY | Create groups |
| HAVING | Filter groups |
| FILTER | Filter inputs to an individual aggregate |

---

# 11. GROUP BY with NULL

PostgreSQL places NULL grouping values into the same group.

```sql
SELECT
    accuracy,
    COUNT(*) AS total_models
FROM practice.models
GROUP BY accuracy
ORDER BY accuracy DESC NULLS LAST;
```

### Identify Groups with Missing Values

```sql
SELECT
    provider,
    COUNT(*) AS total_models,
    COUNT(accuracy) AS evaluated_models,
    COUNT(*) - COUNT(accuracy) AS missing_scores

FROM practice.models

GROUP BY provider

HAVING COUNT(*) > COUNT(accuracy);
```

| provider | total_models | evaluated_models | missing_scores |
|---|---:|---:|---:|
| Meta | 3 | 2 | 1 |

**AI use case:** Detect providers with incomplete evaluation results.

---

# 12. GROUP BY with Date and Time

Time-based grouping is important for production monitoring.

### Daily Analytics

```sql
SELECT
    created_at::DATE AS request_date,
    COUNT(*) AS total_requests
FROM analytics.llm_requests
GROUP BY created_at::DATE
ORDER BY request_date;
```

### Monthly Analytics

```sql
SELECT
    DATE_TRUNC('month', created_at) AS month,
    SUM(cost_usd) AS monthly_cost
FROM analytics.llm_requests
GROUP BY DATE_TRUNC('month', created_at)
ORDER BY month;
```

### Hourly Analytics

```sql
SELECT
    DATE_TRUNC('hour', created_at) AS hour,
    COUNT(*) AS request_count
FROM analytics.llm_requests
GROUP BY DATE_TRUNC('hour', created_at)
ORDER BY hour;
```

For `TIMESTAMPTZ` columns, select the correct reporting timezone before calculating daily or monthly metrics.

---

# 13. Finding Duplicate Records

One of the most common SQL interview problems.

### Find Duplicate Accuracy Scores

```sql
SELECT
    accuracy,
    COUNT(*) AS occurrences

FROM practice.models

WHERE accuracy IS NOT NULL

GROUP BY accuracy

HAVING COUNT(*) > 1;
```

| accuracy | occurrences |
|---:|---:|
| 97.00 | 2 |

### Find Duplicate Emails

Assuming a `users` table:

```sql
SELECT
    email,
    COUNT(*) AS occurrences
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

### Find Duplicate Combinations

```sql
SELECT
    provider,
    model_name,
    COUNT(*) AS occurrences
FROM practice.models
GROUP BY provider, model_name
HAVING COUNT(*) > 1;
```

Useful for dataset cleaning, duplicate document detection and ingestion validation.

---

# 14. Production Practical: AI API Usage Analytics

## Step 1. Create Dataset

```sql
CREATE TEMP TABLE api_requests (
    request_id INT PRIMARY KEY,
    user_id INT,
    model_name TEXT,
    input_tokens INT,
    output_tokens INT,
    cost_usd NUMERIC(10,6),
    latency_ms INT,
    success BOOLEAN,
    request_date DATE
);
```

```sql
INSERT INTO api_requests
VALUES
(1, 101, 'GPT',   100, 50,  0.003, 200, TRUE,  '2026-12-01'),
(2, 102, 'Llama', 200, 100, 0.005, 350, TRUE,  '2026-12-01'),
(3, 101, 'GPT',   150, 75,  0.004, 250, TRUE,  '2026-12-02'),
(4, 103, 'Llama', 120, 0,   0.001, 500, FALSE, '2026-12-02'),
(5, 101, 'GPT',   300, 150, 0.008, 180, TRUE,  '2026-12-03');
```

## Step 2. Model-Wise Performance Report

```sql
SELECT
    model_name,

    COUNT(*) AS total_requests,

    SUM(input_tokens + output_tokens)
        AS total_tokens,

    SUM(cost_usd) AS total_cost,

    ROUND(AVG(latency_ms), 2)
        AS avg_latency,

    ROUND(
        COUNT(*) FILTER (WHERE success)
        * 100.0 / COUNT(*),
        2
    ) AS success_rate

FROM api_requests

GROUP BY model_name

ORDER BY total_cost DESC;
```

### Expected Output

| Model | Requests | Tokens | Cost | Avg Latency | Success Rate |
|---|---:|---:|---:|---:|---:|
| GPT | 3 | 825 | 0.015 | 210 | 100% |
| Llama | 2 | 420 | 0.006 | 425 | 50% |

## Step 3. Identify High-Usage Users

```sql
SELECT
    user_id,
    COUNT(*) AS total_requests,
    SUM(input_tokens + output_tokens) AS total_tokens

FROM api_requests

GROUP BY user_id

HAVING SUM(input_tokens + output_tokens) > 500

ORDER BY total_tokens DESC;
```

| user_id | total_requests | total_tokens |
|---:|---:|---:|
| 101 | 3 | 825 |

## Step 4. Daily API Cost Report

```sql
SELECT
    request_date,
    COUNT(*) AS total_requests,
    SUM(cost_usd) AS daily_cost

FROM api_requests

GROUP BY request_date

ORDER BY request_date;
```

| request_date | total_requests | daily_cost |
|---|---:|---:|
| 2026-12-01 | 2 | 0.008 |
| 2026-12-02 | 2 | 0.005 |
| 2026-12-03 | 1 | 0.008 |

## Step 5. Detect Unreliable Models

```sql
SELECT
    model_name,

    ROUND(
        COUNT(*) FILTER (WHERE success)
        * 100.0 / COUNT(*),
        2
    ) AS success_rate

FROM api_requests

GROUP BY model_name

HAVING
    COUNT(*) FILTER (WHERE success)
    * 100.0 / COUNT(*) < 95;
```

| model_name | success_rate |
|---|---:|
| Llama | 50.00 |

In production, use a sufficiently large sample before concluding that a model is unreliable.

---

# 15. Common Mistakes

## Mistake 1. Missing GROUP BY

```sql
-- Incorrect
SELECT provider, AVG(accuracy)
FROM practice.models;
```

```sql
-- Correct
SELECT provider, AVG(accuracy)
FROM practice.models
GROUP BY provider;
```

## Mistake 2. Using Aggregate Functions in WHERE

```sql
-- Incorrect
SELECT provider, COUNT(*)
FROM practice.models
WHERE COUNT(*) > 2
GROUP BY provider;
```

```sql
-- Correct
SELECT provider, COUNT(*)
FROM practice.models
GROUP BY provider
HAVING COUNT(*) > 2;
```

## Mistake 3. Using SELECT Alias in HAVING

```sql
-- Incorrect in PostgreSQL
SELECT provider, COUNT(*) AS total
FROM practice.models
GROUP BY provider
HAVING total > 2;
```

```sql
-- Correct
SELECT provider, COUNT(*) AS total
FROM practice.models
GROUP BY provider
HAVING COUNT(*) > 2;
```

### Other Common Mistakes

| Mistake | Better Approach |
|---|---|
| Assuming GROUP BY sorts results | Use ORDER BY |
| Ignoring NULL values | Compare COUNT(*) and COUNT(column) |
| Grouping by unnecessary columns | Group by required dimensions |
| Filtering raw records using HAVING | Prefer WHERE |
| Averaging already aggregated averages | Consider weighted averages |
| Ranking groups with very few records | Set a minimum sample size |

---

# 16. Practice Problems

## 🟢 Beginner

Using `practice.models`:

1. Count models belonging to each provider.
2. Calculate average accuracy per provider.
3. Find maximum accuracy per provider.
4. Find minimum latency per provider.
5. Calculate total cost per provider.
6. Count active and inactive models separately.
7. Count models for each unique accuracy score.
8. Find providers having more than two models.
9. Find providers having average accuracy above 90%.
10. Display providers ordered by average latency.

## 🟡 Intermediate

11. Calculate average accuracy of active models per provider.
12. Find providers having at least two active models.
13. Find providers containing missing accuracy values.
14. Calculate the difference between maximum and minimum accuracy per provider.
15. Find providers with average latency below 200 ms.
16. Count high-accuracy and low-accuracy models per provider using FILTER.
17. Calculate the percentage of active models per provider.
18. Find duplicate latency, accuracy and cost values independently.
19. Generate a comma-separated list of model names per provider.
20. Generate a JSONB array of models for each provider.

## 🔴 Advanced

Using the `api_requests` dataset:

### Problem 21. User Billing Report

Calculate for every user:

- Total requests
- Total input tokens
- Total output tokens
- Total API cost
- Average request cost
- Successful requests
- Failed requests

Sort users by total spending.

### Problem 22. Model Reliability Analysis

Find models satisfying all requirements:

- At least two requests.
- Success rate ≥ 90%.
- Average latency below 300 ms.
- Average cost below $0.006.

### Problem 23. Daily AI Monitoring Dashboard

Generate a daily report containing:

- Total requests
- Unique users
- Total token consumption
- Daily cost
- Average latency
- P95 latency
- Success percentage
- Failure percentage

### Problem 24. High-Usage Detection

Identify users having at least one of these conditions:

- Total tokens exceeding 500.
- Total API cost exceeding $0.01.
- More than two requests.

Return the user ID and all aggregated metrics.

### Problem 25. Multi-Dimensional Analytics

Group records using:

```sql
GROUP BY request_date, user_id, model_name
```

Calculate:

- Request count
- Token consumption
- Total cost
- Average latency
- Successful requests

This is a simplified version of a production AI usage analytics report.

---

# 17. Interview Questions

1. What is the purpose of GROUP BY?
2. What is the difference between WHERE and HAVING?
3. Can HAVING be used without GROUP BY?
4. Can GROUP BY be used without aggregate functions?
5. What happens when grouping by multiple columns?
6. How does GROUP BY handle NULL values?
7. What is the difference between DISTINCT and GROUP BY?
8. Why can't aggregate functions be used directly in WHERE?
9. Can SELECT aliases be used in HAVING in PostgreSQL?
10. How would you find duplicate records?
11. How would you find providers with above-average model performance?
12. What is the difference between FILTER and HAVING?
13. How would you calculate monthly API costs per user?
14. How would you identify models with high failure rates?
15. Explain the logical execution order of a grouped SQL query.

---

**Notes:** `10-group-by-and-having.md`

**Practice:** `10-group-by-and-having-practice.sql`


## Study Priority

| Topic | Priority |
|---|---|
| GROUP BY | Very High |
| HAVING | Very High |
| WHERE vs HAVING | Very High |
| Multiple-column grouping | Very High |
| Conditional aggregation | Very High |
| Duplicate detection | Very High |
| Time-based grouping | Very High |
| NULL handling | High |
| JSON aggregation | High |
| Logical execution order | High |

**My recommendation:** Master GROUP BY and HAVING before moving to advanced analytics. You should be able to independently calculate user-wise billing, model-wise performance, daily token consumption and failure rates.