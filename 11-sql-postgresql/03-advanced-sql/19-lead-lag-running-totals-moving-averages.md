# 19. LEAD(), LAG(), Running Totals and Moving Averages

**Module 03 — Advanced SQL**

## 1. Quick Overview

| Function | Purpose | AI Engineering Use Case |
|---|---|---|
| `LAG()` | Access previous row | Compare previous model accuracy |
| `LEAD()` | Access next row | Analyze subsequent requests |
| `SUM() OVER()` | Calculate running totals | Monitor cumulative token usage |
| `AVG() OVER()` | Calculate moving averages | Monitor inference latency |
| `FIRST_VALUE()` | Retrieve first window-frame value | Compare initial model performance |
| `LAST_VALUE()` | Retrieve last window-frame value | Compare latest model performance |

---

# 2. Practice Dataset

```sql
CREATE TABLE practice.ai_performance (
    request_id INT PRIMARY KEY,
    model_name VARCHAR(50),
    request_date DATE,
    tokens INT,
    latency_ms INT,
    cost NUMERIC(10,4)
);
```

```sql
INSERT INTO practice.ai_performance
VALUES
    (1, 'GPT',   '2026-12-01', 500, 120, 0.005),
    (2, 'GPT',   '2026-12-02', 700, 150, 0.007),
    (3, 'GPT',   '2026-12-03', 400, 180, 0.004),
    (4, 'GPT',   '2026-12-04', 800, 200, 0.008),
    (5, 'GPT',   '2026-12-05', 600, 250, 0.006),
    (6, 'Llama', '2026-12-01', 300, 100, 0.003),
    (7, 'Llama', '2026-12-02', 500, 140, 0.005),
    (8, 'Llama', '2026-12-03', 900, 160, 0.009);
```

All metrics are fictional practice data.

---

# 3. LAG()

`LAG()` retrieves a value from a previous row within the same partition.

### Syntax

```sql
LAG(column_name, offset, default_value)
OVER (
    PARTITION BY column_name
    ORDER BY column_name
)
```

| Parameter | Meaning |
|---|---|
| column_name | Value to retrieve |
| offset | Number of rows backward, default 1 |
| default_value | Value when the requested row does not exist, default NULL |

## 3.1 Previous Token Consumption

```sql
SELECT
    request_date,
    tokens,

    LAG(tokens) OVER (
        ORDER BY request_date, request_id
    ) AS previous_tokens

FROM practice.ai_performance

WHERE model_name = 'GPT'

ORDER BY request_date;
```

### Output

| Date | Tokens | Previous Tokens |
|---|---:|---:|
| Dec 1 | 500 | NULL |
| Dec 2 | 700 | 500 |
| Dec 3 | 400 | 700 |
| Dec 4 | 800 | 400 |
| Dec 5 | 600 | 800 |

## 3.2 LAG with Default Value

```sql
LAG(tokens, 1, 0) OVER (
    ORDER BY request_date, request_id
)
```

The first row returns zero because no previous row exists.

## 3.3 Previous Two Records

```sql
LAG(tokens, 2) OVER (
    ORDER BY request_date, request_id
)
```

Retrieves the value from two rows earlier.

---

# 4. LEAD()

`LEAD()` retrieves a value from a following row within the same partition.

### Syntax

```sql
LEAD(column_name, offset, default_value)
OVER (
    PARTITION BY column_name
    ORDER BY column_name
)
```

### Example

```sql
SELECT
    request_date,
    tokens,

    LEAD(tokens) OVER (
        ORDER BY request_date, request_id
    ) AS next_tokens

FROM practice.ai_performance

WHERE model_name = 'GPT'

ORDER BY request_date;
```

### Output

| Date | Tokens | Next Tokens |
|---|---:|---:|
| Dec 1 | 500 | 700 |
| Dec 2 | 700 | 400 |
| Dec 3 | 400 | 800 |
| Dec 4 | 800 | 600 |
| Dec 5 | 600 | NULL |

---

# 5. LAG vs LEAD

```sql
SELECT
    request_date,

    LAG(tokens) OVER w AS previous_tokens,

    tokens AS current_tokens,

    LEAD(tokens) OVER w AS next_tokens

FROM practice.ai_performance

WHERE model_name = 'GPT'

WINDOW w AS (
    ORDER BY request_date, request_id
)

ORDER BY request_date;
```

| Date | LAG | Current | LEAD |
|---|---:|---:|---:|
| Dec 1 | NULL | 500 | 700 |
| Dec 2 | 500 | 700 | 400 |
| Dec 3 | 700 | 400 | 800 |
| Dec 4 | 400 | 800 | 600 |
| Dec 5 | 800 | 600 | NULL |

```text
Previous Row → LAG()
Current Row  → Current Value
Next Row     → LEAD()
```

**Important:** LAG and LEAD access previous or following records. They do not automatically mean the previous or following calendar day.

---

# 6. Daily Growth Calculation

## 6.1 Absolute Growth

\[
Growth = Current - Previous
\]

```sql
SELECT
    request_date,
    tokens,

    tokens - LAG(tokens) OVER (
        ORDER BY request_date, request_id
    ) AS token_growth

FROM practice.ai_performance

WHERE model_name = 'GPT'

ORDER BY request_date;
```

| Date | Tokens | Growth |
|---|---:|---:|
| Dec 1 | 500 | NULL |
| Dec 2 | 700 | 200 |
| Dec 3 | 400 | -300 |
| Dec 4 | 800 | 400 |
| Dec 5 | 600 | -200 |

## 6.2 Percentage Growth

\[
Growth\% = \frac{Current-Previous}{Previous}\times100
\]

```sql
WITH token_history AS (

    SELECT
        request_date,
        tokens,

        LAG(tokens) OVER (
            ORDER BY request_date, request_id
        ) AS previous_tokens

    FROM practice.ai_performance

    WHERE model_name = 'GPT'
)

SELECT
    request_date,
    tokens,
    previous_tokens,

    ROUND(
        (tokens - previous_tokens) * 100.0
        / NULLIF(previous_tokens, 0),
        2
    ) AS growth_percentage

FROM token_history

ORDER BY request_date;
```

### Output

| Date | Tokens | Previous | Growth % |
|---|---:|---:|---:|
| Dec 1 | 500 | NULL | NULL |
| Dec 2 | 700 | 500 | 40.00 |
| Dec 3 | 400 | 700 | -42.86 |
| Dec 4 | 800 | 400 | 100.00 |
| Dec 5 | 600 | 800 | -25.00 |

`NULLIF()` prevents division-by-zero errors.

---

# 7. LAG with PARTITION BY

Compare each model's latency with its own previous request.

```sql
SELECT
    model_name,
    request_date,
    latency_ms,

    LAG(latency_ms) OVER (
        PARTITION BY model_name
        ORDER BY request_date, request_id
    ) AS previous_latency

FROM practice.ai_performance

ORDER BY model_name, request_date;
```

| Model | Date | Latency | Previous Latency |
|---|---|---:|---:|
| GPT | Dec 1 | 120 | NULL |
| GPT | Dec 2 | 150 | 120 |
| GPT | Dec 3 | 180 | 150 |
| GPT | Dec 4 | 200 | 180 |
| GPT | Dec 5 | 250 | 200 |
| Llama | Dec 1 | 100 | NULL |
| Llama | Dec 2 | 140 | 100 |
| Llama | Dec 3 | 160 | 140 |

`PARTITION BY` prevents comparisons between unrelated models.

---

# 8. Running Totals

A running total is the cumulative sum of values up to the current row.

### Formula

\[
RunningTotal_n = \sum_{i=1}^{n}x_i
\]

## 8.1 Cumulative Token Consumption

```sql
SELECT
    request_date,
    tokens,

    SUM(tokens) OVER (
        ORDER BY request_date, request_id
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS cumulative_tokens

FROM practice.ai_performance

WHERE model_name = 'GPT'

ORDER BY request_date;
```

### Output

| Date | Tokens | Running Total |
|---|---:|---:|
| Dec 1 | 500 | 500 |
| Dec 2 | 700 | 1200 |
| Dec 3 | 400 | 1600 |
| Dec 4 | 800 | 2400 |
| Dec 5 | 600 | 3000 |

## 8.2 Cumulative Cost per Model

```sql
SELECT
    model_name,
    request_date,
    cost,

    SUM(cost) OVER (
        PARTITION BY model_name
        ORDER BY request_date, request_id
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS cumulative_cost

FROM practice.ai_performance

ORDER BY model_name, request_date;
```

## 8.3 Running Request Count

```sql
SELECT
    model_name,
    request_date,

    COUNT(*) OVER (
        PARTITION BY model_name
        ORDER BY request_date, request_id
        ROWS UNBOUNDED PRECEDING
    ) AS request_count

FROM practice.ai_performance;
```

---

# 9. Moving Averages

A moving average calculates the average of a sliding window of records.

Useful for identifying trends and reducing short-term fluctuations.

## 9.1 Three-Request Moving Average

```sql
SELECT
    request_date,
    latency_ms,

    ROUND(
        AVG(latency_ms) OVER (
            ORDER BY request_date, request_id
            ROWS BETWEEN 2 PRECEDING
            AND CURRENT ROW
        ), 2
    ) AS moving_average

FROM practice.ai_performance

WHERE model_name = 'GPT'

ORDER BY request_date;
```

### Output

| Date | Latency | Moving Average |
|---|---:|---:|
| Dec 1 | 120 | 120.00 |
| Dec 2 | 150 | 135.00 |
| Dec 3 | 180 | 150.00 |
| Dec 4 | 200 | 176.67 |
| Dec 5 | 250 | 210.00 |

### Calculation

```text
Day 1 → 120 / 1 = 120

Day 2 → (120 + 150) / 2 = 135

Day 3 → (120 + 150 + 180) / 3 = 150

Day 4 → (150 + 180 + 200) / 3 = 176.67

Day 5 → (180 + 200 + 250) / 3 = 210
```

## 9.2 Seven-Record Moving Average

```sql
AVG(latency_ms) OVER (
    PARTITION BY model_name
    ORDER BY request_date, request_id
    ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
)
```

## 9.3 Seven-Calendar-Day Moving Average

```sql
AVG(latency_ms) OVER (
    PARTITION BY model_name
    ORDER BY request_date
    RANGE BETWEEN INTERVAL '6 days' PRECEDING
    AND CURRENT ROW
)
```

| ROWS | RANGE |
|---|---|
| Counts individual records | Uses ordering-value boundaries |
| Previous six records plus current | Current date and previous six calendar dates |
| Independent of date gaps | Accounts for date boundaries |

A time-based window averages available records. Missing days are not automatically filled with zero.

---

# 10. Running Total vs Moving Average

| Feature | Running Total | Moving Average |
|---|---|---|
| Function | SUM() | AVG() |
| Window | Expanding | Sliding |
| Purpose | Cumulative consumption | Trend monitoring |
| AI example | Monthly API spending | Recent inference latency |

### Calculate Both Together

```sql
SELECT
    model_name,
    request_date,
    tokens,
    latency_ms,

    SUM(tokens) OVER (
        PARTITION BY model_name
        ORDER BY request_date, request_id
        ROWS UNBOUNDED PRECEDING
    ) AS running_tokens,

    ROUND(
        AVG(latency_ms) OVER (
            PARTITION BY model_name
            ORDER BY request_date, request_id
            ROWS BETWEEN 2 PRECEDING
            AND CURRENT ROW
        ), 2
    ) AS rolling_latency

FROM practice.ai_performance

ORDER BY model_name, request_date;
```

---

# 11. FIRST_VALUE() and LAST_VALUE()

## FIRST_VALUE()

Returns the first value within the current window frame.

```sql
SELECT
    model_name,
    request_date,
    latency_ms,

    FIRST_VALUE(latency_ms) OVER (
        PARTITION BY model_name
        ORDER BY request_date, request_id
    ) AS initial_latency

FROM practice.ai_performance;
```

## LAST_VALUE()

Returns the last value within the current window frame.

```sql
SELECT
    model_name,
    request_date,
    latency_ms,

    LAST_VALUE(latency_ms) OVER (
        PARTITION BY model_name
        ORDER BY request_date, request_id
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND UNBOUNDED FOLLOWING
    ) AS latest_latency

FROM practice.ai_performance;
```

### Important Interview Trap

Without `UNBOUNDED FOLLOWING`, the default ordered window frame typically ends at the current row's last peer. `LAST_VALUE()` may therefore return the current value instead of the final partition value.

---

# 12. Production AI Example — Latency Degradation Detection

Identify requests where latency increases by more than 20% compared with the previous request.

```sql
WITH latency_history AS (

    SELECT
        model_name,
        request_date,
        latency_ms,

        LAG(latency_ms) OVER (
            PARTITION BY model_name
            ORDER BY request_date, request_id
        ) AS previous_latency

    FROM practice.ai_performance
),

performance_analysis AS (

    SELECT
        *,

        ROUND(
            (latency_ms - previous_latency) * 100.0
            / NULLIF(previous_latency, 0),
            2
        ) AS latency_change

    FROM latency_history
)

SELECT
    model_name,
    request_date,
    latency_ms,
    previous_latency,
    latency_change,

    CASE
        WHEN latency_change IS NULL
            THEN 'No Comparison'

        WHEN latency_change > 20
            THEN 'Performance Degradation'

        WHEN latency_change < 0
            THEN 'Improved'

        ELSE 'Normal'
    END AS status

FROM performance_analysis

ORDER BY model_name, request_date;
```

### Expected Output

| Model | Latency | Previous | Change % | Status |
|---|---:|---:|---:|---|
| GPT | 120 | NULL | NULL | No Comparison |
| GPT | 150 | 120 | 25.00 | Performance Degradation |
| GPT | 180 | 150 | 20.00 | Normal |
| GPT | 200 | 180 | 11.11 | Normal |
| GPT | 250 | 200 | 25.00 | Performance Degradation |
| Llama | 100 | NULL | NULL | No Comparison |
| Llama | 140 | 100 | 40.00 | Performance Degradation |
| Llama | 160 | 140 | 14.29 | Normal |

The 20% threshold is a practice assumption. Production alerts should account for historical variability and sufficient request volume.

---

# 13. Important AI Concept — Preventing Data Leakage

When creating historical features for machine learning, future observations must remain unavailable.

### Incorrect Historical Feature

```sql
AVG(tokens) OVER (
    ORDER BY request_date, request_id
    ROWS BETWEEN 2 PRECEDING
    AND 1 FOLLOWING
)
```

This includes future information.

### Correct Historical Feature

```sql
SELECT
    model_name,
    request_date,
    tokens,

    LAG(tokens, 1) OVER w AS previous_tokens,

    LAG(tokens, 2) OVER w AS two_requests_ago,

    AVG(tokens) OVER (
        PARTITION BY model_name
        ORDER BY request_date, request_id
        ROWS BETWEEN 3 PRECEDING
        AND 1 PRECEDING
    ) AS historical_avg

FROM practice.ai_performance

WINDOW w AS (
    PARTITION BY model_name
    ORDER BY request_date, request_id
);
```

### Sample Generated Features

| Tokens | Previous | Two Requests Ago | Historical Average |
|---:|---:|---:|---:|
| 500 | NULL | NULL | NULL |
| 700 | 500 | NULL | 500.00 |
| 400 | 700 | 500 | 600.00 |
| 800 | 400 | 700 | 533.33 |
| 600 | 800 | 400 | 633.33 |

These features can be useful for forecasting future token demand.

---

# 14. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| LAG without meaningful ordering | Specify chronological ordering |
| Forgetting PARTITION BY | Separate independent entities |
| Assuming LAG means yesterday | Check actual date differences |
| Division by previous zero value | Use NULLIF |
| Confusing moving and cumulative averages | Define the correct window frame |
| Using future data in ML features | Use historical rows only |
| Incorrect LAST_VALUE results | Specify UNBOUNDED FOLLOWING |
| Assuming LAG skips NULL values | Handle missing values explicitly |
| Calculating daily growth on raw requests | Aggregate by day first |

---

# 15. Practice Problems

## 🟢 Beginner

1. Retrieve previous token consumption using LAG.
2. Retrieve the next request's latency using LEAD.
3. Retrieve token consumption from two requests earlier.
4. Calculate the difference between consecutive token values.
5. Calculate cumulative token consumption.
6. Calculate cumulative API cost.
7. Calculate a three-request moving average of latency.
8. Retrieve the first recorded latency for each model.
9. Retrieve the latest recorded latency for each model.
10. Calculate the running request count per model.

## 🟡 Intermediate

11. Calculate percentage growth in token consumption.
12. Calculate percentage change in API cost.
13. Identify requests where latency increased.
14. Identify requests where token consumption decreased by more than 30%.
15. Calculate separate running totals for each model.
16. Calculate a five-request moving average.
17. Calculate the difference between current and initial latency.
18. Calculate the number of days between consecutive requests.
19. Identify the first and last request of each model.
20. Calculate the historical average excluding the current request.

---

## 🔴 Advanced

### Problem 21. Token Budget Monitoring

Assume every model has a token budget of 2,500 tokens.

Calculate:

- Cumulative token consumption.
- Remaining token balance.
- Percentage of budget consumed.
- First request exceeding the budget.
- Warning when usage reaches 80%.
- Excess token consumption.

### Problem 22. Daily Revenue Growth

Using API costs as hypothetical revenue:

- Calculate daily revenue.
- Retrieve previous day's revenue.
- Calculate absolute revenue growth.
- Calculate percentage growth.
- Calculate cumulative revenue.
- Calculate three-day moving average revenue.

### Problem 23. Consecutive Performance Degradation

Identify models experiencing latency increases for three consecutive requests.

Use:

- LAG()
- Multiple CTEs
- CASE WHEN
- PARTITION BY

### Problem 24. Time-Series Feature Engineering

Generate the following features for every model:

```text
current_tokens
lag_1_tokens
lag_2_tokens
lag_3_tokens
previous_3_avg
previous_3_max
previous_3_min
token_growth_percentage
```

Ensure historical features exclude future information.

### Problem 25. AI Observability Dashboard

Generate a single report containing:

- Model name
- Request date
- Current latency
- Previous latency
- Latency change percentage
- Rolling average latency
- Cumulative API cost
- Cumulative tokens
- Performance status
- Budget warning status

---

# 16. Interview Questions

1. What is the difference between LEAD and LAG?
2. What is the default offset of LAG?
3. What happens when the previous row does not exist?
4. How do you retrieve the value from three rows earlier?
5. What is the difference between cumulative sum and moving average?
6. How do you calculate daily percentage growth?
7. How do you calculate month-over-month revenue growth?
8. What is the difference between ROWS and RANGE?
9. Why does LAST_VALUE sometimes return the current value?
10. How do you detect consecutive increases using SQL?
11. How would you identify API latency spikes?
12. How do you calculate historical features without data leakage?
13. How would you calculate a rolling seven-day average?
14. How do you identify the first request exceeding a token budget?

**Notes:** `19-lead-lag-running-totals-moving-averages.md`

**Practice:** `19-time-series-window-functions-practice.sql`

**Mini-project:** `19-ai-latency-monitoring.sql`

## Study Priority

| Topic | Priority |
|---|---|
| LAG() | Very High |
| LEAD() | Very High |
| Running totals | Very High |
| Moving averages | Very High |
| Percentage growth | Very High |
| Time-series feature engineering | Very High |
| Data leakage prevention | Very High |
| FIRST_VALUE and LAST_VALUE | High |
| Time-based windows | High |

**Key takeaway:** These functions directly support AI observability, cost monitoring, forecasting, anomaly detection and historical feature engineering. Practice them using timestamps and realistic datasets.
