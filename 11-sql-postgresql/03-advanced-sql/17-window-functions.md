# 17. Window Functions in PostgreSQL

**Module 03 — Advanced SQL**

## 1. What are Window Functions?

Window functions perform calculations across related rows while preserving individual records.

**AI use cases:**

- Ranking AI models by performance.
- Calculating cumulative API costs.
- Monitoring rolling inference latency.
- Comparing individual predictions with average performance.
- Tracking daily token consumption.
- Detecting performance degradation.

---

# 2. GROUP BY vs Window Functions

| Feature | GROUP BY | Window Functions |
|---|---|---|
| Individual records | Collapses rows into groups | Preserves rows |
| Aggregation | One result per group | One result per row |
| Ranking | Requires additional logic | Supported |
| Running totals | Requires additional logic | Supported |
| Moving averages | Requires additional logic | Supported |
| Main keyword | `GROUP BY` | `OVER()` |

**Practice dataset:** Use `practice.models` from Topic 07.

## GROUP BY Example

```sql
SELECT
    provider,
    ROUND(AVG(accuracy), 2) AS avg_accuracy
FROM practice.models
GROUP BY provider;
```

| provider | avg_accuracy |
|---|---:|
| Google | 94.33 |
| OpenAI | 90.50 |
| Meta | 90.50 |
| Anthropic | 94.00 |

## Window Function Example

```sql
SELECT
    model_name,
    provider,
    accuracy,

    ROUND(
        AVG(accuracy) OVER(PARTITION BY provider),
        2
    ) AS provider_average

FROM practice.models
ORDER BY provider, model_id;
```

### Expected Output

| Model | Provider | Accuracy | Provider Average |
|---|---|---:|---:|
| Model_G | Anthropic | 94.00 | 94.00 |
| Model_B | Google | 89.00 | 94.33 |
| Model_E | Google | 97.00 | 94.33 |
| Model_I | Google | 97.00 | 94.33 |
| Model_C | Meta | 92.50 | 90.50 |
| Model_F | Meta | 88.50 | 90.50 |
| Model_J | Meta | NULL | 90.50 |
| Model_A | OpenAI | 95.50 | 90.50 |
| Model_D | OpenAI | 85.00 | 90.50 |
| Model_H | OpenAI | 91.00 | 90.50 |

GROUP BY returns four rows. The window function preserves all ten rows.

---

# 3. Window Function Syntax

```sql
function_name(expression) OVER (
    PARTITION BY column_name
    ORDER BY column_name
    ROWS BETWEEN ... AND ...
)
```

### Components

| Component | Purpose |
|---|---|
| `OVER()` | Defines the window |
| `PARTITION BY` | Divides records into independent groups |
| `ORDER BY` | Determines calculation order |
| Window frame | Determines which rows participate in the calculation |

---

# 4. Types of Window Functions

| Category | Functions |
|---|---|
| Aggregate | SUM, AVG, COUNT, MIN, MAX |
| Ranking | ROW_NUMBER, RANK, DENSE_RANK |
| Navigation | LEAD, LAG |
| Value | FIRST_VALUE, LAST_VALUE, NTH_VALUE |
| Distribution | NTILE, PERCENT_RANK, CUME_DIST |

Ranking and navigation functions will be covered in detail in Topics 18 and 19.

---

# 5. OVER() Clause

An empty `OVER()` treats all available rows as a single partition.

## 5.1 Overall Average Accuracy

```sql
SELECT
    model_name,
    accuracy,

    ROUND(
        AVG(accuracy) OVER(),
        2
    ) AS overall_average

FROM practice.models
ORDER BY model_id;
```

### Sample Output

| Model | Accuracy | Overall Average |
|---|---:|---:|
| Model_A | 95.50 | 92.17 |
| Model_B | 89.00 | 92.17 |
| Model_C | 92.50 | 92.17 |
| Model_D | 85.00 | 92.17 |

## 5.2 Multiple Window Functions

```sql
SELECT
    model_name,
    accuracy,

    COUNT(*) OVER() AS total_models,

    MAX(accuracy) OVER() AS best_accuracy,

    MIN(accuracy) OVER() AS lowest_accuracy,

    ROUND(AVG(accuracy) OVER(), 2) AS avg_accuracy

FROM practice.models;
```

Each record contains individual and overall performance information.

---

# 6. PARTITION BY

Divides rows into independent groups for window calculations.

## 6.1 Count Models per Provider

```sql
SELECT
    provider,
    model_name,

    COUNT(*) OVER(
        PARTITION BY provider
    ) AS provider_model_count

FROM practice.models

ORDER BY provider, model_id;
```

### Sample Output

| Provider | Model | Model Count |
|---|---|---:|
| Google | Model_B | 3 |
| Google | Model_E | 3 |
| Google | Model_I | 3 |
| Meta | Model_C | 3 |
| Meta | Model_F | 3 |
| Meta | Model_J | 3 |

## 6.2 Maximum Accuracy per Provider

```sql
SELECT
    provider,
    model_name,
    accuracy,

    MAX(accuracy) OVER(
        PARTITION BY provider
    ) AS highest_accuracy

FROM practice.models;
```

## 6.3 Multiple Partition Columns

```sql
SELECT
    provider,
    is_active,
    model_name,

    COUNT(*) OVER(
        PARTITION BY provider, is_active
    ) AS total_models

FROM practice.models;
```

Each unique combination of provider and active status creates a separate partition.

---

# 7. ORDER BY Inside OVER()

Determines the order in which window calculations are performed.

## Running Total Example

```sql
SELECT
    model_id,
    model_name,
    cost,

    SUM(cost) OVER(
        ORDER BY model_id
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS running_cost

FROM practice.models
ORDER BY model_id;
```

### Expected Output

| Model | Cost | Running Cost |
|---|---:|---:|
| Model_A | 0.005 | 0.005 |
| Model_B | 0.003 | 0.008 |
| Model_C | 0.002 | 0.010 |
| Model_D | 0.008 | 0.018 |
| Model_E | 0.006 | 0.024 |
| Model_F | 0.001 | 0.025 |
| Model_G | 0.004 | 0.029 |
| Model_H | 0.007 | 0.036 |
| Model_I | 0.005 | 0.041 |
| Model_J | 0.002 | 0.043 |

### Inside vs Outside ORDER BY

| Location | Purpose |
|---|---|
| `ORDER BY` inside `OVER()` | Controls window calculation order |
| `ORDER BY` outside `OVER()` | Controls final output order |

---

# 8. Window Frames

A window frame defines the subset of partition rows used for the current calculation.

### Frame Boundaries

| Keyword | Meaning |
|---|---|
| `UNBOUNDED PRECEDING` | Beginning of partition |
| `1 PRECEDING` | One preceding row in ROWS mode |
| `CURRENT ROW` | Current row in ROWS mode |
| `1 FOLLOWING` | One following row in ROWS mode |
| `UNBOUNDED FOLLOWING` | End of partition |

## 8.1 Cumulative Sum

```sql
SUM(cost) OVER(
    ORDER BY model_id
    ROWS BETWEEN UNBOUNDED PRECEDING
    AND CURRENT ROW
)
```

Includes all previous rows and the current row.

## 8.2 Three-Row Moving Average

```sql
AVG(latency_ms) OVER(
    ORDER BY model_id
    ROWS BETWEEN 2 PRECEDING
    AND CURRENT ROW
)
```

Includes the current row and up to two preceding rows.

## 8.3 Centered Moving Average

```sql
AVG(latency_ms) OVER(
    ORDER BY model_id
    ROWS BETWEEN 1 PRECEDING
    AND 1 FOLLOWING
)
```

Includes the preceding, current and following rows when available.

## 8.4 Entire Partition

```sql
SUM(cost) OVER(
    PARTITION BY provider
    ORDER BY model_id
    ROWS BETWEEN UNBOUNDED PRECEDING
    AND UNBOUNDED FOLLOWING
)
```

Includes every row in the current partition.

---

# 9. ROWS vs RANGE vs GROUPS

| Frame | Calculation Based On |
|---|---|
| `ROWS` | Individual rows in window order |
| `RANGE` | Ordering values and their ranges |
| `GROUPS` | Groups of rows with equal ordering values |

Consider this dataset:

| ID | Accuracy |
|---:|---:|
| 1 | 89 |
| 2 | 97 |
| 3 | 97 |

## Compare ROWS and RANGE

```sql
WITH scores(id, accuracy) AS (
    VALUES
        (1, 89),
        (2, 97),
        (3, 97)
)

SELECT
    id,
    accuracy,

    SUM(accuracy) OVER(
        ORDER BY accuracy, id
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS rows_total,

    SUM(accuracy) OVER(
        ORDER BY accuracy
        RANGE BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS range_total

FROM scores
ORDER BY id;
```

### Output

| ID | Accuracy | ROWS Total | RANGE Total |
|---:|---:|---:|---:|
| 1 | 89 | 89 | 89 |
| 2 | 97 | 186 | 283 |
| 3 | 97 | 283 | 283 |

`RANGE` includes tied ordering values together. `ROWS` processes individual rows according to their defined order.

### Default Window Frame

When `ORDER BY` is present, PostgreSQL's default frame extends from the start of the partition through the current row's last peer.

Without window ordering, the default frame includes the entire partition. [postgresql.org](https://www.postgresql.org/docs/current/tutorial-window.html?utm_source=chatgpt.com)

**Production tip:** Explicitly define `ROWS` and a unique ordering key when calculating deterministic running totals.

---

# 10. Moving Average

Moving averages help monitor performance trends and reduce short-term fluctuations.

## Three-Record Moving Average

```sql
SELECT
    model_id,
    model_name,
    latency_ms,

    ROUND(
        AVG(latency_ms) OVER(
            ORDER BY model_id
            ROWS BETWEEN 2 PRECEDING
            AND CURRENT ROW
        ), 2
    ) AS moving_average

FROM practice.models

ORDER BY model_id;
```

### Sample Output

| Model | Latency | Moving Average |
|---|---:|---:|
| Model_A | 120 | 120.00 |
| Model_B | 180 | 150.00 |
| Model_C | 150 | 150.00 |
| Model_D | 300 | 210.00 |
| Model_E | 100 | 183.33 |
| Model_F | 250 | 216.67 |

### Calculation

```text
Row 1 → 120 / 1 = 120

Row 2 → (120 + 180) / 2 = 150

Row 3 → (120 + 180 + 150) / 3 = 150

Row 4 → (180 + 150 + 300) / 3 = 210
```

For actual latency monitoring, order requests by timestamp rather than model ID.

---

# 11. Percentage Contribution

Calculate each model's percentage contribution to the combined cost.

```sql
SELECT
    model_name,
    cost,

    ROUND(
        cost * 100.0
        / NULLIF(SUM(cost) OVER(), 0),
        2
    ) AS cost_percentage

FROM practice.models

ORDER BY cost_percentage DESC;
```

### Sample Output

| Model | Cost | Contribution |
|---|---:|---:|
| Model_D | 0.008 | 18.60% |
| Model_H | 0.007 | 16.28% |
| Model_E | 0.006 | 13.95% |
| Model_A | 0.005 | 11.63% |

**AI use cases:** Token consumption percentage, provider spending distribution and user billing analysis.

---

# 12. Named Windows

The `WINDOW` clause defines reusable window specifications.

```sql
SELECT
    provider,
    model_name,
    accuracy,

    AVG(accuracy) OVER w AS avg_accuracy,

    MAX(accuracy) OVER w AS max_accuracy,

    MIN(accuracy) OVER w AS min_accuracy,

    COUNT(*) OVER w AS total_models

FROM practice.models

WINDOW w AS (
    PARTITION BY provider
)

ORDER BY provider, model_id;
```

Useful when multiple window functions share identical partitioning and ordering logic.

---

# 13. Window Functions with CTEs

Window functions cannot be used directly inside `WHERE`, `GROUP BY` or `HAVING` at the same query level.

### Incorrect

```sql
SELECT *
FROM practice.models
WHERE accuracy > AVG(accuracy) OVER();
```

### Correct

```sql
WITH model_analysis AS (

    SELECT
        model_name,
        provider,
        accuracy,

        AVG(accuracy) OVER(
            PARTITION BY provider
        ) AS provider_average

    FROM practice.models
)

SELECT *
FROM model_analysis

WHERE accuracy > provider_average;
```

This retrieves models performing above their respective provider averages.

---

# 14. SQL Logical Execution Order

```text
FROM / JOIN
     ↓
WHERE
     ↓
GROUP BY
     ↓
HAVING
     ↓
Window Functions
     ↓
SELECT output
     ↓
DISTINCT
     ↓
ORDER BY
     ↓
LIMIT / OFFSET
```

This explains why filtering calculated window results requires an outer query or CTE.

---

# 15. Production Practical — AI API Monitoring

## Step 1. Create Practice Dataset

```sql
CREATE TEMP TABLE ai_api_logs (

    request_id INT PRIMARY KEY,

    model_name TEXT,

    tokens INT,

    cost NUMERIC(10,6),

    latency_ms INT,

    request_time TIMESTAMPTZ
);
```

```sql
INSERT INTO ai_api_logs
VALUES
    (1, 'GPT',   500, 0.005, 120, '2026-12-01 10:00+00'),
    (2, 'Llama', 300, 0.003, 180, '2026-12-01 10:05+00'),
    (3, 'GPT',   700, 0.007, 150, '2026-12-01 10:10+00'),
    (4, 'GPT',   400, 0.004, 300, '2026-12-01 10:15+00'),
    (5, 'Llama', 600, 0.006, 100, '2026-12-01 10:20+00'),
    (6, 'GPT',   800, 0.008, 250, '2026-12-01 10:25+00');
```

## Step 2. Calculate Model-Wise Cumulative Usage

```sql
SELECT
    request_id,
    model_name,
    tokens,
    cost,

    SUM(tokens) OVER (
        PARTITION BY model_name
        ORDER BY request_time, request_id
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS cumulative_tokens,

    SUM(cost) OVER (
        PARTITION BY model_name
        ORDER BY request_time, request_id
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS cumulative_cost

FROM ai_api_logs

ORDER BY request_id;
```

### Expected Output

| ID | Model | Tokens | Cumulative Tokens | Cumulative Cost |
|---:|---|---:|---:|---:|
| 1 | GPT | 500 | 500 | 0.005 |
| 2 | Llama | 300 | 300 | 0.003 |
| 3 | GPT | 700 | 1200 | 0.012 |
| 4 | GPT | 400 | 1600 | 0.016 |
| 5 | Llama | 600 | 900 | 0.009 |
| 6 | GPT | 800 | 2400 | 0.024 |

## Step 3. Monitor Rolling Latency

```sql
SELECT
    request_id,
    model_name,
    latency_ms,

    ROUND(
        AVG(latency_ms) OVER (
            PARTITION BY model_name
            ORDER BY request_time, request_id
            ROWS BETWEEN 2 PRECEDING
            AND CURRENT ROW
        ), 2
    ) AS rolling_latency

FROM ai_api_logs

ORDER BY request_id;
```

## Step 4. Detect Latency Spikes

Flag requests exceeding 150% of their model's previous average latency.

```sql
WITH latency_analysis AS (

    SELECT
        request_id,
        model_name,
        latency_ms,

        AVG(latency_ms) OVER (
            PARTITION BY model_name
            ORDER BY request_time, request_id
            ROWS BETWEEN UNBOUNDED PRECEDING
            AND 1 PRECEDING
        ) AS previous_avg

    FROM ai_api_logs
)

SELECT
    request_id,
    model_name,
    latency_ms,
    ROUND(previous_avg, 2) AS previous_avg,

    CASE
        WHEN previous_avg IS NULL
            THEN 'Insufficient History'

        WHEN latency_ms > previous_avg * 1.5
            THEN 'Latency Spike'

        ELSE 'Normal'
    END AS status

FROM latency_analysis

ORDER BY request_id;
```

### Expected Output

| ID | Model | Latency | Previous Avg | Status |
|---:|---|---:|---:|---|
| 1 | GPT | 120 | NULL | Insufficient History |
| 2 | Llama | 180 | NULL | Insufficient History |
| 3 | GPT | 150 | 120 | Normal |
| 4 | GPT | 300 | 135 | Latency Spike |
| 5 | Llama | 100 | 180 | Normal |
| 6 | GPT | 250 | 190 | Normal |

This demonstrates a basic anomaly detection rule. Production monitoring requires sufficient historical observations and appropriate thresholds.

---

# 16. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| Confusing GROUP BY with PARTITION BY | Understand row preservation |
| Forgetting OVER() | Define the window |
| Using window functions directly in WHERE | Use CTE or subquery |
| Ignoring tied ordering values | Add a unique tie-breaker |
| Assuming default frame always includes all rows | Specify the required frame |
| Confusing ROWS and RANGE | Understand row-based vs value-based windows |
| Assuming three rows means three days | Use time-based RANGE for time windows |
| Including current observations in historical baselines | End the frame at 1 PRECEDING |
| Using future observations for historical predictions | Prevent data leakage |

---

# 17. Practice Problems

## 🟢 Beginner

Using `practice.models`:

1. Display every model alongside the overall average accuracy.
2. Display the total number of models beside each model.
3. Calculate the overall maximum and minimum accuracy.
4. Calculate average accuracy per provider using PARTITION BY.
5. Count models belonging to each provider without collapsing rows.
6. Calculate maximum latency per provider.
7. Calculate the difference between individual accuracy and overall accuracy.
8. Calculate each model's contribution to total cost.
9. Calculate cumulative cost ordered by model ID.
10. Calculate a three-row moving average of latency.

## 🟡 Intermediate

11. Find models performing above their provider's average accuracy.
12. Calculate the difference between each model's cost and its provider's average cost.
13. Calculate the cumulative cost separately for each provider.
14. Calculate a five-row moving average of accuracy.
15. Calculate the sum of the current row and two previous rows.
16. Calculate the average latency of all previous rows, excluding the current row.
17. Calculate provider-specific minimum, maximum and average accuracy using a named window.
18. Find models contributing more than 15% of the total cost.
19. Compare ROWS and RANGE using duplicate accuracy values.
20. Retrieve models with above-average accuracy and below-average latency within their providers.

---

## 🔴 Advanced

Using `ai_api_logs`:

### Problem 21. Token Budget Monitoring

Assume each model has a token budget of 2,000 tokens.

Calculate:

- Cumulative token consumption.
- Remaining token budget.
- Percentage of budget consumed.
- First request exceeding the budget.
- Warning status when consumption reaches 80%.

### Problem 22. Rolling Performance Monitoring

Calculate separately for each model:

- Three-request moving average latency.
- Five-request moving average latency.
- Historical average excluding the current request.
- Difference from historical average.
- Percentage increase in latency.

### Problem 23. Time-Based Rolling Window

Calculate total token consumption during the previous 15 minutes, including the current timestamp.

Use:

```sql
RANGE BETWEEN INTERVAL '15 minutes' PRECEDING
AND CURRENT ROW
```

Compare the results with a three-row window.

### Problem 24. AI Cost Analytics

Generate a report containing:

- Individual request cost.
- Cumulative platform cost.
- Cumulative model-specific cost.
- Percentage contribution to total platform cost.
- Percentage contribution to model-specific cost.
- Average historical request cost.

### Problem 25. Performance Anomaly Detection

Flag requests when:

- Latency exceeds twice the previous three-request average.
- Token consumption exceeds 150% of the previous average.
- Cost exceeds a predefined threshold.

Require at least three previous observations before generating history-based warnings. Add more sample records if needed.

---

# 18. Interview Questions

1. What is a window function?
2. What is the difference between GROUP BY and PARTITION BY?
3. What is the purpose of OVER()?
4. What happens when OVER() is empty?
5. What is a window frame?
6. Explain ROWS vs RANGE vs GROUPS.
7. What is the purpose of UNBOUNDED PRECEDING?
8. How do you calculate a running total?
9. How do you calculate a moving average?
10. Why can't window functions be used directly in WHERE?
11. What is a named window?
12. How does PostgreSQL handle tied values in the default window frame?
13. How would you calculate each user's percentage contribution to total API cost?
14. How would you detect inference latency spikes?
15. How can window functions introduce data leakage in machine learning?

**Notes:** `17-window-functions.md`

**Practice:** `17-window-functions-practice.sql`

**Mini-project:** `17-ai-performance-monitoring.sql`

## Study Priority

| Topic | Priority |
|---|---|
| OVER() | Very High |
| PARTITION BY | Very High |
| Window ORDER BY | Very High |
| Running totals | Very High |
| Moving averages | Very High |
| Window functions with CTEs | Very High |
| ROWS vs RANGE | Very High |
| Historical performance monitoring | High |
| Named windows | High |
| GROUPS frames | Medium |

**My recommendation:** Window functions deserve serious practice. They are particularly valuable for advanced SQL interviews, AI observability, feature engineering and time-series analytics. Understand window frames before memorizing individual functions.
