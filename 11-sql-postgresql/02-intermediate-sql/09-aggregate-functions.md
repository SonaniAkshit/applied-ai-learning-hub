# 09. Aggregate Functions in PostgreSQL

**Module 02 — Intermediate SQL**

## 1. What are Aggregate Functions?

Aggregate functions perform calculations on multiple rows and return a single result per group.

**AI use cases:**

- Average model accuracy
- Total token consumption
- API cost analysis
- Maximum inference latency
- Success and failure rates
- Model performance monitoring

### Common Aggregate Functions

| Function | Purpose |
|---|---|
| `COUNT()` | Count records |
| `SUM()` | Calculate total |
| `AVG()` | Calculate average |
| `MIN()` | Find minimum value |
| `MAX()` | Find maximum value |
| `STRING_AGG()` | Combine strings |
| `ARRAY_AGG()` | Collect values into an array |
| `JSONB_AGG()` | Collect values into a JSONB array |
| `BOOL_AND()` | Check whether all non-NULL values are true |
| `BOOL_OR()` | Check whether any non-NULL value is true |

---

# 2. Practice Dataset

Continue using the `practice.models` table from Topic 07.

```sql
SELECT *
FROM practice.models
ORDER BY model_id;
```

| ID | Model | Provider | Accuracy | Latency | Cost | Active |
|---:|---|---|---:|---:|---:|---|
| 1 | Model_A | OpenAI | 95.50 | 120 | 0.005 | TRUE |
| 2 | Model_B | Google | 89.00 | 180 | 0.003 | TRUE |
| 3 | Model_C | Meta | 92.50 | 150 | 0.002 | TRUE |
| 4 | Model_D | OpenAI | 85.00 | 300 | 0.008 | FALSE |
| 5 | Model_E | Google | 97.00 | 100 | 0.006 | TRUE |
| 6 | Model_F | Meta | 88.50 | 250 | 0.001 | FALSE |
| 7 | Model_G | Anthropic | 94.00 | 130 | 0.004 | TRUE |
| 8 | Model_H | OpenAI | 91.00 | 200 | 0.007 | TRUE |
| 9 | Model_I | Google | 97.00 | 110 | 0.005 | TRUE |
| 10 | Model_J | Meta | NULL | 160 | 0.002 | TRUE |

All performance metrics are fictional practice data. The expected outputs below assume this original dataset.

---

# 3. COUNT()

Returns the number of records or non-NULL values.

## 3.1 Count All Records

```sql
SELECT COUNT(*) AS total_models
FROM practice.models;
```

| total_models |
|---:|
| 10 |

## 3.2 Count Non-NULL Values

```sql
SELECT COUNT(accuracy) AS evaluated_models
FROM practice.models;
```

| evaluated_models |
|---:|
| 9 |

## 3.3 Count Unique Values

```sql
SELECT COUNT(DISTINCT provider) AS total_providers
FROM practice.models;
```

| total_providers |
|---:|
| 4 |

## 3.4 Count Missing Values

```sql
SELECT
    COUNT(*) - COUNT(accuracy) AS missing_accuracy
FROM practice.models;
```

| missing_accuracy |
|---:|
| 1 |

## 3.5 Count with WHERE

```sql
SELECT COUNT(*) AS active_models
FROM practice.models
WHERE is_active = TRUE;
```

| active_models |
|---:|
| 8 |

### COUNT Comparison

| Expression | Behaviour |
|---|---|
| `COUNT(*)` | Counts all rows |
| `COUNT(1)` | Counts all rows |
| `COUNT(column)` | Counts non-NULL values |
| `COUNT(DISTINCT column)` | Counts unique non-NULL values |

---

# 4. SUM()

Calculates the total of numeric values.

### Syntax

```sql
SELECT SUM(column_name)
FROM table_name;
```

## 4.1 Total Latency

```sql
SELECT SUM(latency_ms) AS total_latency
FROM practice.models;
```

| total_latency |
|---:|
| 1700 |

## 4.2 Total API Cost

Calculate the cost of making one request to every model.

```sql
SELECT SUM(cost) AS total_cost
FROM practice.models;
```

| total_cost |
|---:|
| 0.0430 |

## 4.3 Calculations Inside SUM

Calculate the estimated cost of making 1,000 requests to each model.

```sql
SELECT
    SUM(cost * 1000) AS estimated_cost
FROM practice.models;
```

| estimated_cost |
|---:|
| 43.0000 |

## 4.4 SUM with WHERE

```sql
SELECT SUM(cost) AS active_model_cost
FROM practice.models
WHERE is_active = TRUE;
```

| active_model_cost |
|---:|
| 0.0340 |

---

# 5. AVG()

Calculates the arithmetic mean of non-NULL values.

### Formula

\[
\text{Average} = \frac{\text{Sum of values}}{\text{Number of non-NULL values}}
\]

## 5.1 Average Model Accuracy

```sql
SELECT
    ROUND(AVG(accuracy), 2) AS average_accuracy
FROM practice.models;
```

| average_accuracy |
|---:|
| 92.17 |

## 5.2 Average Latency

```sql
SELECT
    ROUND(AVG(latency_ms), 2) AS average_latency
FROM practice.models;
```

| average_latency |
|---:|
| 170.00 |

## 5.3 Average Accuracy of Active Models

```sql
SELECT
    ROUND(AVG(accuracy), 2) AS avg_active_accuracy
FROM practice.models
WHERE is_active = TRUE;
```

| avg_active_accuracy |
|---:|
| 93.71 |

## 5.4 AVG with NULL Handling

```sql
SELECT
    ROUND(AVG(accuracy), 2) AS actual_average,

    ROUND(
        AVG(COALESCE(accuracy, 0)), 2
    ) AS zero_filled_average

FROM practice.models;
```

| actual_average | zero_filled_average |
|---:|---:|
| 92.17 | 82.95 |

**Important:** Replacing missing evaluation scores with zero changes the calculated performance significantly.

---

# 6. MIN() and MAX()

- `MIN()` returns the smallest non-NULL value.
- `MAX()` returns the largest non-NULL value.

## 6.1 Minimum and Maximum Accuracy

```sql
SELECT
    MIN(accuracy) AS lowest_accuracy,
    MAX(accuracy) AS highest_accuracy
FROM practice.models;
```

| lowest_accuracy | highest_accuracy |
|---:|---:|
| 85.00 | 97.00 |

## 6.2 Fastest and Slowest Latency

```sql
SELECT
    MIN(latency_ms) AS fastest_latency,
    MAX(latency_ms) AS slowest_latency
FROM practice.models;
```

| fastest_latency | slowest_latency |
|---:|---:|
| 100 | 300 |

## 6.3 Performance Range

```sql
SELECT
    MAX(accuracy) - MIN(accuracy)
        AS accuracy_range
FROM practice.models;
```

| accuracy_range |
|---:|
| 12.00 |

## 6.4 Retrieve Models with Highest Accuracy

Use a subquery to retrieve the corresponding records.

```sql
SELECT model_name, accuracy
FROM practice.models
WHERE accuracy = (
    SELECT MAX(accuracy)
    FROM practice.models
)
ORDER BY model_name;
```

| model_name | accuracy |
|---|---:|
| Model_E | 97.00 |
| Model_I | 97.00 |

`MAX()` returns the maximum value. The subquery helps retrieve all records matching that value.

---

# 7. Multiple Aggregate Functions

Generate a complete model performance summary using one query.

```sql
SELECT
    COUNT(*) AS total_models,

    COUNT(DISTINCT provider) AS providers,

    COUNT(accuracy) AS evaluated_models,

    ROUND(AVG(accuracy), 2) AS avg_accuracy,

    MAX(accuracy) AS best_accuracy,

    MIN(accuracy) AS lowest_accuracy,

    ROUND(AVG(latency_ms), 2) AS avg_latency,

    MIN(cost) AS minimum_cost,

    MAX(cost) AS maximum_cost

FROM practice.models;
```

### Expected Results

| Metric | Value |
|---|---:|
| Total models | 10 |
| Providers | 4 |
| Evaluated models | 9 |
| Average accuracy | 92.17 |
| Best accuracy | 97.00 |
| Lowest accuracy | 85.00 |
| Average latency | 170.00 |
| Minimum cost | 0.0010 |
| Maximum cost | 0.0080 |

---

# 8. DISTINCT with Aggregate Functions

`DISTINCT` removes duplicate input values before aggregation.

```sql
SELECT
    COUNT(accuracy) AS total_scores,
    COUNT(DISTINCT accuracy) AS unique_scores
FROM practice.models;
```

| total_scores | unique_scores |
|---:|---:|
| 9 | 8 |

### SUM DISTINCT

```sql
SELECT
    SUM(cost) AS total_cost,
    SUM(DISTINCT cost) AS unique_cost_sum
FROM practice.models;
```

### AVG DISTINCT

```sql
SELECT AVG(DISTINCT accuracy)
FROM practice.models;
```

**Important:** Avoid `SUM(DISTINCT cost)` for actual billing. Two legitimate API requests can have identical costs, and both must be counted.

---

# 9. Conditional Aggregation — FILTER

PostgreSQL's `FILTER` clause applies a condition to an individual aggregate function.

### Syntax

```sql
AGGREGATE_FUNCTION(column)
FILTER (WHERE condition)
```

## 9.1 Count Active and Inactive Models

```sql
SELECT
    COUNT(*) AS total_models,

    COUNT(*) FILTER (
        WHERE is_active
    ) AS active_models,

    COUNT(*) FILTER (
        WHERE NOT is_active
    ) AS inactive_models

FROM practice.models;
```

| total_models | active_models | inactive_models |
|---:|---:|---:|
| 10 | 8 | 2 |

## 9.2 Model Quality Classification

```sql
SELECT
    COUNT(*) FILTER (
        WHERE accuracy >= 95
    ) AS excellent,

    COUNT(*) FILTER (
        WHERE accuracy >= 90
          AND accuracy < 95
    ) AS good,

    COUNT(*) FILTER (
        WHERE accuracy < 90
    ) AS low_accuracy,

    COUNT(*) FILTER (
        WHERE accuracy IS NULL
    ) AS not_evaluated

FROM practice.models;
```

| excellent | good | low_accuracy | not_evaluated |
|---:|---:|---:|---:|
| 3 | 3 | 3 | 1 |

### WHERE vs FILTER

| WHERE | FILTER |
|---|---|
| Filters rows for the entire query | Filters inputs to one aggregate |
| Applies before aggregation | Applies within aggregation |
| Common filtering condition | Useful for multiple conditional metrics |

---

# 10. Advanced PostgreSQL Aggregate Functions

## 10.1 STRING_AGG()

Combines multiple text values into a single string.

```sql
SELECT
    STRING_AGG(
        DISTINCT provider,
        ', ' ORDER BY provider
    ) AS providers
FROM practice.models;
```

```text
Anthropic, Google, Meta, OpenAI
```

## 10.2 ARRAY_AGG()

Combines values into a PostgreSQL array.

```sql
SELECT
    ARRAY_AGG(model_name ORDER BY model_name)
        AS top_models
FROM practice.models
WHERE accuracy >= 95;
```

```text
{Model_A,Model_E,Model_I}
```

## 10.3 JSONB_AGG()

Combines records into a JSONB array.

```sql
SELECT JSONB_AGG(
    JSONB_BUILD_OBJECT(
        'model', model_name,
        'accuracy', accuracy
    )
    ORDER BY accuracy DESC, model_id
) AS models
FROM practice.models
WHERE accuracy >= 95;
```

**Expected output**

```json
[
    {"model": "Model_E", "accuracy": 97.00},
    {"model": "Model_I", "accuracy": 97.00},
    {"model": "Model_A", "accuracy": 95.50}
]
```

**AI use case:** Preparing structured JSON responses for FastAPI applications.

## 10.4 BOOL_AND() and BOOL_OR()

```sql
SELECT
    BOOL_AND(is_active) AS all_active,
    BOOL_OR(is_active) AS any_active
FROM practice.models;
```

| all_active | any_active |
|---|---|
| FALSE | TRUE |

---

# 11. Aggregate Functions and NULL

| Function | NULL Behaviour |
|---|---|
| `COUNT(*)` | Counts all rows |
| `COUNT(column)` | Ignores NULL |
| `SUM()` | Ignores NULL |
| `AVG()` | Ignores NULL |
| `MIN()` | Ignores NULL |
| `MAX()` | Ignores NULL |
| `STRING_AGG()` | Ignores NULL inputs |
| `ARRAY_AGG()` | Includes NULL inputs |
| `JSONB_AGG()` | Includes NULL inputs |

### Aggregation on Empty Results

```sql
SELECT
    COUNT(*) AS total,
    SUM(cost) AS total_cost,
    AVG(accuracy) AS avg_accuracy
FROM practice.models
WHERE model_id = 999;
```

| total | total_cost | avg_accuracy |
|---:|---|---|
| 0 | NULL | NULL |

### Handle Empty Results

```sql
SELECT COALESCE(SUM(cost), 0) AS total_cost
FROM practice.models
WHERE model_id = 999;
```

```text
0
```

---

# 12. Statistical Aggregate Functions

Useful for AI evaluation and performance monitoring.

| Function | Purpose |
|---|---|
| `STDDEV()` | Sample standard deviation |
| `STDDEV_POP()` | Population standard deviation |
| `VARIANCE()` | Sample variance |
| `VAR_POP()` | Population variance |
| `PERCENTILE_CONT()` | Continuous percentile |
| `PERCENTILE_DISC()` | Discrete percentile |
| `CORR()` | Correlation coefficient |

## 12.1 Standard Deviation

```sql
SELECT
    ROUND(STDDEV(accuracy), 2)
        AS accuracy_stddev
FROM practice.models;
```

A higher standard deviation indicates greater variation in model accuracy.

## 12.2 Median and P95 Latency

```sql
SELECT
    PERCENTILE_CONT(0.50)
        WITHIN GROUP (ORDER BY latency_ms)
        AS median_latency,

    PERCENTILE_CONT(0.95)
        WITHIN GROUP (ORDER BY latency_ms)
        AS p95_latency

FROM practice.models;
```

| median_latency | p95_latency |
|---:|---:|
| 155 | 277.5 |

### Why P95 Matters

- **P50:** Median response time.
- **P95:** Estimated latency threshold covering 95% of observations.
- **P99:** Estimated latency threshold covering 99% of observations.

Average latency can hide unusually slow requests. Production AI monitoring commonly examines these percentiles.

---

# 13. Practical AI Implementation

## API Usage Analytics

### Create Practice Dataset

```sql
CREATE TEMP TABLE llm_usage (
    request_id INT PRIMARY KEY,
    model_name TEXT,
    input_tokens INT,
    output_tokens INT,
    cost_usd NUMERIC(10,6),
    latency_ms INT,
    success BOOLEAN
);
```

```sql
INSERT INTO llm_usage
VALUES
    (1, 'GPT',   100, 50,  0.003, 200, TRUE),
    (2, 'Llama', 200, 100, 0.005, 350, TRUE),
    (3, 'GPT',   150, 75,  0.004, 250, TRUE),
    (4, 'Llama', 120, 0,   0.001, 500, FALSE),
    (5, 'GPT',   300, 150, 0.008, 180, TRUE);
```

## Generate Performance Report

```sql
SELECT
    COUNT(*) AS total_requests,

    COUNT(*) FILTER (
        WHERE success
    ) AS successful_requests,

    COUNT(*) FILTER (
        WHERE NOT success
    ) AS failed_requests,

    SUM(input_tokens) AS total_input_tokens,

    SUM(output_tokens) AS total_output_tokens,

    SUM(input_tokens + output_tokens)
        AS total_tokens,

    SUM(cost_usd) AS total_cost,

    ROUND(AVG(latency_ms), 2)
        AS average_latency,

    MAX(latency_ms) AS maximum_latency,

    ROUND(
        COUNT(*) FILTER (WHERE success)
        * 100.0 / NULLIF(COUNT(*), 0),
        2
    ) AS success_rate

FROM llm_usage;
```

### Expected Report

| Metric | Value |
|---|---:|
| Total requests | 5 |
| Successful requests | 4 |
| Failed requests | 1 |
| Total input tokens | 870 |
| Total output tokens | 375 |
| Total tokens | 1,245 |
| Total cost | $0.021 |
| Average latency | 296 ms |
| Maximum latency | 500 ms |
| Success rate | 80% |

This is a basic example of an AI application monitoring dashboard powered by SQL.

---

# 14. Common Mistakes

## Mistake 1. Using Aggregate Functions in WHERE

```sql
-- Incorrect
SELECT *
FROM practice.models
WHERE accuracy > AVG(accuracy);
```

### Correct

```sql
SELECT *
FROM practice.models
WHERE accuracy > (
    SELECT AVG(accuracy)
    FROM practice.models
);
```

## Mistake 2. Selecting Unaggregated Columns

```sql
-- Incorrect
SELECT provider, AVG(accuracy)
FROM practice.models;
```

### Correct

```sql
SELECT provider, AVG(accuracy)
FROM practice.models
GROUP BY provider;
```

We'll cover GROUP BY in the next topic.

## Mistake 3. Integer Division

```sql
-- Incorrect for percentage calculations
SELECT 4 / 5 * 100;
```

```text
0
```

```sql
-- Correct
SELECT 4 * 100.0 / 5;
```

```text
80
```

## Mistake 4. Averaging Model Accuracy Incorrectly

Suppose two models have different evaluation dataset sizes.

| Model | Correct | Total | Accuracy |
|---|---:|---:|---:|
| Model A | 90 | 100 | 90% |
| Model B | 500 | 1,000 | 50% |

Simple average accuracy:

\[
\frac{90+50}{2}=70\%
\]

Combined prediction accuracy:

\[
\frac{90+500}{100+1000}\times100=53.64\%
\]

```sql
SELECT
    SUM(correct_predictions) * 100.0
    / NULLIF(SUM(total_predictions), 0)
    AS combined_accuracy
FROM model_results;
```

**Important:** Choose the aggregation method according to the metric you want to measure.

---

# 15. Practice Problems

## 🟢 Beginner

Using `practice.models`:

1. Count all available models.
2. Count all active models.
3. Count models with missing accuracy.
4. Calculate average model accuracy.
5. Find the highest and lowest accuracy.
6. Calculate total latency.
7. Find the cheapest model cost.
8. Count unique providers.
9. Calculate average cost per request.
10. Find the difference between maximum and minimum latency.

## 🟡 Intermediate

11. Calculate average accuracy for active models only.
12. Find the total cost of 10,000 requests per active model.
13. Count models with accuracy above 90%.
14. Calculate the percentage of active models.
15. Calculate the percentage of missing evaluation scores.
16. Retrieve all models with above-average accuracy.
17. Retrieve all models with below-average latency.
18. Generate a comma-separated list of active model names.
19. Generate a JSON array of models costing less than $0.005.
20. Calculate the median, P95 and P99 latency.

## 🔴 Advanced

### Problem 21. Conditional Model Analytics

Generate a single SQL query returning:

- Total models
- Active models
- Inactive models
- Evaluated models
- Unevaluated models
- Models with accuracy ≥ 95%.
- Models with latency below 150 ms.
- Deployment-ready models

Deployment requirements:

```text
Accuracy >= 90%
Latency <= 180 ms
Cost <= $0.005
Active = TRUE
```

### Problem 22. LLM Cost Analytics

Using `llm_usage`, calculate:

- Total API cost.
- Average cost per request.
- Total cost of failed requests.
- Total cost of successful requests.
- Cost per 1,000 tokens.
- Estimated cost for one million requests.

### Problem 23. Latency Monitoring

Calculate:

- Average latency
- Minimum latency
- Maximum latency
- Median latency
- P95 latency
- P99 latency
- Standard deviation
- Percentage of requests exceeding 300 ms

### Problem 24. AI Reliability Dashboard

Generate one JSONB object containing the following metrics.

```json
{
    "total_requests": 5,
    "successful_requests": 4,
    "failed_requests": 1,
    "success_rate": 80.00,
    "total_tokens": 1245,
    "total_cost": 0.021,
    "average_latency": 296
}
```

Use `JSONB_BUILD_OBJECT()`, aggregate functions, `FILTER` and `NULLIF()`.

---

# 16. Interview Questions

1. What is an aggregate function?
2. What is the difference between COUNT(*) and COUNT(column)?
3. What is the difference between COUNT(*) and COUNT(1)?
4. How do aggregate functions handle NULL values?
5. What happens when SUM operates on an empty dataset?
6. Can we use aggregate functions directly inside WHERE?
7. What is the difference between WHERE and FILTER?
8. How does COUNT(DISTINCT column) work?
9. How do you retrieve all records containing the maximum value?
10. What is the difference between AVG and weighted average?
11. Why is P95 latency useful for AI applications?
12. How would you calculate an API success rate?
13. What is the difference between ARRAY_AGG and STRING_AGG?
14. How would you generate aggregated JSON responses using PostgreSQL?

**Notes:** `09-aggregate-functions.md`

**Practice:** `09-aggregate-functions-practice.sql`

## Study Priority

| Topic | Priority |
|---|---|
| COUNT, SUM, AVG | Very High |
| MIN and MAX | Very High |
| Aggregate NULL handling | Very High |
| Conditional aggregation | Very High |
| Percentage calculations | Very High |
| Weighted averages | High |
| P95 and P99 latency | High |
| JSONB_AGG | High |
| STRING_AGG and ARRAY_AGG | Medium |
| Statistical aggregates | Medium |

**Key takeaway:** Focus on calculating accurate business and AI performance metrics. Token consumption, inference cost, success rate, evaluation accuracy and latency percentiles are directly relevant to production AI engineering.