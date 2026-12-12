# 14. CASE WHEN and Conditional Expressions

**Module 02 — Intermediate SQL**

## 1. What is CASE WHEN?

`CASE WHEN` allows conditional logic inside SQL queries, similar to Python's `if-elif-else` statements.

**AI use cases:**

- Classifying model performance
- Categorizing API latency
- Assigning prediction confidence levels
- Calculating dynamic pricing
- Creating conditional analytics reports
- Handling missing values

### Important Conditional Expressions

| Expression | Purpose |
|---|---|
| `CASE WHEN` | Execute conditional logic |
| `COALESCE()` | Return first non-NULL value |
| `NULLIF()` | Return NULL when values match |
| `GREATEST()` | Return largest value among expressions |
| `LEAST()` | Return smallest value among expressions |

**Practice dataset:** Continue using `practice.models` from Topic 07.

---

# 2. Types of CASE Expressions

PostgreSQL supports two types of CASE expressions.

- Simple CASE
- Searched CASE

## 2.1 Simple CASE

Compares one expression against multiple values using equality.

### Syntax

```sql
CASE expression
    WHEN value1 THEN result1
    WHEN value2 THEN result2
    ELSE default_result
END
```

### Example

```sql
SELECT
    model_name,
    provider,

    CASE provider
        WHEN 'OpenAI' THEN 'Provider A'
        WHEN 'Google' THEN 'Provider B'
        WHEN 'Meta' THEN 'Provider C'
        ELSE 'Other Provider'
    END AS provider_category

FROM practice.models;
```

---

## 2.2 Searched CASE

Evaluates multiple Boolean conditions.

### Syntax

```sql
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ELSE default_result
END
```

### Example: Model Performance Classification

```sql
SELECT
    model_name,
    accuracy,

    CASE
        WHEN accuracy IS NULL THEN 'Not Evaluated'
        WHEN accuracy >= 95 THEN 'Excellent'
        WHEN accuracy >= 90 THEN 'Good'
        WHEN accuracy >= 85 THEN 'Average'
        ELSE 'Poor'
    END AS performance

FROM practice.models
ORDER BY model_id;
```

### Expected Output

| Model | Accuracy | Performance |
|---|---:|---|
| Model_A | 95.50 | Excellent |
| Model_B | 89.00 | Average |
| Model_C | 92.50 | Good |
| Model_D | 85.00 | Average |
| Model_E | 97.00 | Excellent |
| Model_F | 88.50 | Average |
| Model_G | 94.00 | Good |
| Model_H | 91.00 | Good |
| Model_I | 97.00 | Excellent |
| Model_J | NULL | Not Evaluated |

### Simple CASE vs Searched CASE

| Simple CASE | Searched CASE |
|---|---|
| Equality comparison | Boolean conditions |
| Single expression | Multiple expressions |
| Fixed values | Ranges and complex logic |
| `CASE provider` | `CASE WHEN accuracy >= 90` |

---

# 3. CASE Execution Order

CASE evaluates conditions in sequence and returns the result of the first matching condition.

### Incorrect

```sql
CASE
    WHEN accuracy >= 80 THEN 'Average'
    WHEN accuracy >= 90 THEN 'Good'
    WHEN accuracy >= 95 THEN 'Excellent'
END
```

An accuracy of 98 would incorrectly return `Average`.

### Correct

```sql
CASE
    WHEN accuracy >= 95 THEN 'Excellent'
    WHEN accuracy >= 90 THEN 'Good'
    WHEN accuracy >= 80 THEN 'Average'
    ELSE 'Poor'
END
```

**Important rules:**

- The first matching condition wins.
- `ELSE` is optional.
- If no condition matches and ELSE is omitted, the result is NULL.
- Result expressions must have compatible data types.
- Every CASE expression ends with `END`.

---

# 4. CASE with Multiple Conditions

## Model Deployment Eligibility

### Requirements

- Accuracy ≥ 90%.
- Latency ≤ 150 ms.
- Cost ≤ $0.005.
- Model must be active.

```sql
SELECT
    model_name,
    accuracy,
    latency_ms,
    cost,

    CASE
        WHEN accuracy IS NULL
            THEN 'Evaluation Pending'

        WHEN is_active = FALSE
            THEN 'Inactive'

        WHEN accuracy >= 90
         AND latency_ms <= 150
         AND cost <= 0.005
            THEN 'Deploy'

        ELSE 'Needs Improvement'
    END AS deployment_status

FROM practice.models
ORDER BY model_id;
```

### Expected Output

| Model | Deployment Status |
|---|---|
| Model_A | Deploy |
| Model_B | Needs Improvement |
| Model_C | Deploy |
| Model_D | Inactive |
| Model_E | Needs Improvement |
| Model_F | Inactive |
| Model_G | Deploy |
| Model_H | Needs Improvement |
| Model_I | Deploy |
| Model_J | Evaluation Pending |

---

# 5. CASE with Aggregate Functions

Also known as **conditional aggregation**.

## 5.1 SUM with CASE

Count active and inactive models.

```sql
SELECT
    SUM(
        CASE WHEN is_active THEN 1 ELSE 0 END
    ) AS active_models,

    SUM(
        CASE WHEN NOT is_active THEN 1 ELSE 0 END
    ) AS inactive_models

FROM practice.models;
```

| active_models | inactive_models |
|---:|---:|
| 8 | 2 |

## 5.2 COUNT with CASE

```sql
SELECT
    COUNT(
        CASE WHEN accuracy >= 95 THEN 1 END
    ) AS excellent_models

FROM practice.models;
```

```text
3
```

### Common Interview Mistake

```sql
-- Incorrect
COUNT(CASE WHEN accuracy >= 95 THEN 1 ELSE 0 END)
```

This counts every row because both 1 and 0 are non-NULL.

```sql
-- Correct
COUNT(CASE WHEN accuracy >= 95 THEN 1 END)
```

Alternatively:

```sql
SUM(CASE WHEN accuracy >= 95 THEN 1 ELSE 0 END)
```

## 5.3 AVG with CASE

Calculate average accuracy for active models only.

```sql
SELECT
    ROUND(
        AVG(
            CASE WHEN is_active THEN accuracy END
        ), 2
    ) AS active_avg_accuracy

FROM practice.models;
```

```text
93.71
```

---

# 6. CASE vs FILTER

Both can perform conditional aggregation.

### Using CASE

```sql
SELECT
    COUNT(
        CASE WHEN accuracy >= 90 THEN 1 END
    ) AS good_models
FROM practice.models;
```

### Using FILTER

```sql
SELECT
    COUNT(*) FILTER (
        WHERE accuracy >= 90
    ) AS good_models
FROM practice.models;
```

| CASE | FILTER |
|---|---|
| General conditional logic | Conditional aggregation |
| Works inside many expressions | Used with aggregate functions |
| More flexible | Often more readable for counting |
| Widely supported | Supported by PostgreSQL |

---

# 7. CASE with GROUP BY

## Group Models by Performance Category

```sql
SELECT
    CASE
        WHEN accuracy IS NULL THEN 'Not Evaluated'
        WHEN accuracy >= 95 THEN 'Excellent'
        WHEN accuracy >= 90 THEN 'Good'
        ELSE 'Below Target'
    END AS performance,

    COUNT(*) AS total_models

FROM practice.models

GROUP BY performance
ORDER BY total_models DESC, performance;
```

### Expected Output

| Performance | Total Models |
|---|---:|
| Below Target | 3 |
| Excellent | 3 |
| Good | 3 |
| Not Evaluated | 1 |

This technique is commonly called **data bucketing** or **binning**.

---

# 8. CASE with ORDER BY

Used to implement custom sorting priorities.

```sql
SELECT
    model_name,
    provider,
    accuracy

FROM practice.models

ORDER BY
    CASE provider
        WHEN 'OpenAI' THEN 1
        WHEN 'Google' THEN 2
        WHEN 'Anthropic' THEN 3
        WHEN 'Meta' THEN 4
        ELSE 5
    END,

    accuracy DESC NULLS LAST,
    model_id;
```

### AI Use Cases

- Prioritize preferred LLM providers.
- Display failed requests first.
- Sort high-priority inference jobs.
- Prioritize premium users.

---

# 9. CASE with UPDATE

Apply different updates to different records using a single query.

### Dynamic API Pricing

| Provider | Change |
|---|---:|
| OpenAI | Increase 10% |
| Google | Decrease 5% |
| Meta | Decrease 20% |
| Others | No change |

```sql
BEGIN;

UPDATE practice.models

SET cost = CASE
    WHEN provider = 'OpenAI' THEN cost * 1.10
    WHEN provider = 'Google' THEN cost * 0.95
    WHEN provider = 'Meta' THEN cost * 0.80
    ELSE cost
END

RETURNING model_name, provider, cost;

ROLLBACK;
```

The rollback preserves your original practice dataset.

---

# 10. COALESCE()

Returns the first non-NULL value.

```sql
SELECT COALESCE(NULL, NULL, 100, 200);
```

```text
100
```

### AI Example

```sql
SELECT
    model_name,

    COALESCE(
        accuracy::TEXT,
        'Evaluation Pending'
    ) AS accuracy_status

FROM practice.models;
```

### Equivalent CASE Expression

```sql
CASE
    WHEN accuracy IS NOT NULL
        THEN accuracy::TEXT
    ELSE 'Evaluation Pending'
END
```

---

# 11. NULLIF()

Returns NULL when both expressions are equal.

```sql
SELECT NULLIF(10, 10);
```

```text
NULL
```

### Prevent Division by Zero

```sql
SELECT
    model_name,

    ROUND(
        accuracy / NULLIF(cost, 0), 2
    ) AS efficiency_score

FROM practice.models;
```

### Convert Blank Strings into NULL

```sql
SELECT NULLIF(BTRIM('   '), '');
```

Useful for cleaning text datasets.

---

# 12. GREATEST() and LEAST()

## 12.1 GREATEST

Returns the largest value among multiple expressions.

```sql
SELECT GREATEST(85, 92, 97);
```

```text
97
```

## 12.2 LEAST

Returns the smallest value among multiple expressions.

```sql
SELECT LEAST(150, 120, 180);
```

```text
120
```

### AI Example: Limit Token Allocation

```sql
SELECT LEAST(5000, 4096)
    AS allowed_tokens;
```

```text
4096
```

### Prevent Negative Displayed Balance

```sql
SELECT GREATEST(1000 - 1500, 0)
    AS displayed_balance;
```

```text
0
```

For actual billing, validate the available balance before deducting credits.

### GREATEST vs MAX

| GREATEST | MAX |
|---|---|
| Compares multiple expressions within a row | Aggregates values across rows |
| `GREATEST(a, b, c)` | `MAX(column)` |

PostgreSQL generally ignores NULL arguments in `GREATEST()` and `LEAST()` and returns NULL when all arguments are NULL.

---

# 13. Nested CASE

A CASE expression can contain another CASE expression.

```sql
SELECT
    model_name,

    CASE
        WHEN NOT is_active THEN 'Inactive'

        WHEN is_active THEN
            CASE
                WHEN accuracy IS NULL THEN 'Pending'
                WHEN accuracy >= 95 THEN 'Premium'
                WHEN accuracy >= 90 THEN 'Standard'
                ELSE 'Basic'
            END

        ELSE 'Unknown'
    END AS model_category

FROM practice.models;
```

Avoid excessive nesting because it makes business rules difficult to maintain.

---

# 14. Production Practical: AI Prediction Monitoring

## Step 1. Create Dataset

```sql
CREATE TEMP TABLE prediction_logs (

    prediction_id INT PRIMARY KEY,

    actual_label TEXT,

    predicted_label TEXT,

    confidence NUMERIC(5,4),

    latency_ms INT
);
```

```sql
INSERT INTO prediction_logs
VALUES
    (1, 'Positive', 'Positive', 0.98, 120),
    (2, 'Negative', 'Positive', 0.65, 250),
    (3, 'Positive', 'Positive', 0.92, 150),
    (4, 'Negative', 'Negative', 0.88, 180),
    (5, 'Positive', NULL,       NULL, 500),
    (6, 'Negative', 'Negative', 0.95, 100);
```

## Step 2. Classify Predictions

```sql
SELECT
    prediction_id,
    confidence,

    CASE
        WHEN predicted_label IS NULL THEN 'Failed'
        WHEN actual_label IS NULL THEN 'Unverified'
        WHEN actual_label = predicted_label THEN 'Correct'
        ELSE 'Incorrect'
    END AS prediction_status,

    CASE
        WHEN confidence IS NULL THEN 'Unknown'
        WHEN confidence >= 0.90 THEN 'High'
        WHEN confidence >= 0.70 THEN 'Medium'
        ELSE 'Low'
    END AS confidence_level,

    CASE
        WHEN latency_ms IS NULL THEN 'Unknown'
        WHEN latency_ms <= 150 THEN 'Fast'
        WHEN latency_ms <= 300 THEN 'Normal'
        ELSE 'Slow'
    END AS latency_status

FROM prediction_logs

ORDER BY prediction_id;
```

### Expected Output

| ID | Prediction | Confidence | Latency |
|---:|---|---|---|
| 1 | Correct | High | Fast |
| 2 | Incorrect | Low | Normal |
| 3 | Correct | High | Fast |
| 4 | Correct | Medium | Normal |
| 5 | Failed | Unknown | Slow |
| 6 | Correct | High | Fast |

## Step 3. Generate Evaluation Report

```sql
SELECT
    COUNT(*) AS total_requests,

    COUNT(
        CASE
            WHEN actual_label = predicted_label
            THEN 1
        END
    ) AS correct_predictions,

    COUNT(
        CASE
            WHEN actual_label <> predicted_label
            THEN 1
        END
    ) AS incorrect_predictions,

    COUNT(
        CASE
            WHEN predicted_label IS NULL
            THEN 1
        END
    ) AS failed_predictions,

    ROUND(
        100.0 * COUNT(
            CASE
                WHEN actual_label = predicted_label
                THEN 1
            END
        )
        / NULLIF(
            COUNT(*) FILTER (
                WHERE actual_label IS NOT NULL
                  AND predicted_label IS NOT NULL
            ), 0
        ), 2
    ) AS accuracy_percentage

FROM prediction_logs;
```

### Expected Report

| Metric | Value |
|---|---:|
| Total requests | 6 |
| Correct predictions | 4 |
| Incorrect predictions | 1 |
| Failed predictions | 1 |
| Accuracy on evaluated predictions | 80% |
| Successful prediction coverage | 83.33% |

**Important AI engineering concept:** Report prediction accuracy and prediction coverage separately. A model can have high accuracy while failing to produce many predictions.

---

# 15. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| Incorrect condition ordering | Put more restrictive thresholds first |
| Forgetting END | Close every CASE expression |
| Forgetting ELSE | Handle unmatched conditions explicitly when needed |
| `WHEN column = NULL` | Use `IS NULL` |
| Mixing incompatible return types | Use explicit type casting |
| `COUNT(CASE ... ELSE 0 END)` | Use SUM or omit ELSE |
| Replacing every NULL with zero | Consider the meaning of missing data |
| Excessive nested CASE expressions | Simplify using CTEs or lookup tables |

---

# 16. Practice Problems

## 🟢 Beginner

Using `practice.models`:

1. Classify models as Active or Inactive.
2. Classify accuracy as Pass or Fail using a 90% threshold.
3. Classify latency as Fast, Normal or Slow.
4. Replace missing accuracy with `Not Evaluated`.
5. Categorize providers using Simple CASE.
6. Count active models using CASE.
7. Count models having accuracy above 95%.
8. Calculate average accuracy of active models using CASE.
9. Prevent division by zero using NULLIF.
10. Limit a hypothetical token allocation using LEAST.

## 🟡 Intermediate

### Problem 11. API Cost Classification

| Cost per request | Category |
|---|---|
| Below 0.003 | Low |
| 0.003–0.005 inclusive | Medium |
| Above 0.005 | High |
| NULL | Unknown |

Return the model name, cost and cost category.

### Problem 12. Model Deployment Status

Classify models using the following priority order:

- Inactive model → Disabled
- Missing accuracy → Pending
- Accuracy ≥ 95 and latency ≤ 150 → Production Ready
- Accuracy ≥ 90 → Review Required
- Remaining models → Rejected

### Problem 13. Provider Analytics

Generate one report per provider containing:

- Total models
- Active models
- Inactive models
- High-accuracy models
- Low-latency models
- Missing accuracy count
- Deployment-ready percentage

### Problem 14. Custom Sorting

Display models in the following order:

1. Production Ready
2. Review Required
3. Pending
4. Rejected
5. Disabled

Within each category, sort by highest accuracy.

---

## 🔴 Advanced

### Problem 15. AI Subscription Billing

Create a table containing:

```sql
CREATE TEMP TABLE subscriptions (
    user_id INT,
    plan_name TEXT,
    tokens_used INT
);
```

Insert sample records and implement the following hypothetical pricing rules.

| Plan | Included Tokens | Additional Cost per 1,000 Tokens |
|---|---:|---:|
| Free | 10,000 | $0.010 |
| Pro | 100,000 | $0.005 |
| Enterprise | 1,000,000 | $0.002 |

Calculate using CASE and GREATEST:

- Included tokens
- Remaining tokens
- Additional tokens consumed
- Additional cost using proportional billing
- Usage percentage
- Warning when usage exceeds 80% of the included allowance

### Problem 16. AI Confusion Matrix

Using `prediction_logs`, calculate:

- True Positive (TP)
- True Negative (TN)
- False Positive (FP)
- False Negative (FN)
- Failed predictions

Use conditional aggregation to calculate:

\[
Accuracy=\frac{TP+TN}{TP+TN+FP+FN}
\]

\[
Precision=\frac{TP}{TP+FP}
\]

\[
Recall=\frac{TP}{TP+FN}
\]

\[
F1=\frac{2TP}{2TP+FP+FN}
\]

Prevent division-by-zero errors using `NULLIF()`.

### Problem 17. Automatic Request Routing

Create a SQL query that recommends an AI model based on request characteristics.

| Condition | Recommended Route |
|---|---|
| Invalid prompt | Reject |
| Sensitive data | Private model |
| Complex reasoning | Advanced model |
| Input tokens above 8,000 | Long-context model |
| Simple question | Small model |
| Missing information | Manual review |

Define explicit priority when multiple conditions match.

---

# 17. Interview Questions

1. What is a CASE expression in SQL?
2. What is the difference between Simple CASE and Searched CASE?
3. What happens when ELSE is omitted?
4. What happens when multiple WHEN conditions are true?
5. Can CASE be used inside GROUP BY?
6. Can CASE be used inside ORDER BY?
7. What is conditional aggregation?
8. What is the difference between CASE and FILTER?
9. Why does `COUNT(CASE WHEN ... THEN 1 ELSE 0 END)` produce incorrect conditional counts?
10. What is the difference between COALESCE and NULLIF?
11. What is the difference between GREATEST and MAX?
12. How would you calculate prediction accuracy using SQL?
13. How would you implement dynamic pricing using CASE?
14. How would you categorize model inference latency?

---

**Notes:** `14-case-when-conditional-expressions.md`

**Practice:** `14-conditional-expressions-practice.sql`

## Study Priority

| Topic | Priority |
|---|---|
| Searched CASE | Very High |
| Conditional aggregation | Very High |
| CASE with multiple conditions | Very High |
| CASE with GROUP BY | Very High |
| COALESCE and NULLIF | Very High |
| CASE with ORDER BY | High |
| CASE with UPDATE | High |
| GREATEST and LEAST | High |
| Nested CASE | Medium |

**Key takeaway:** Master conditional aggregation. It is particularly useful for calculating AI evaluation metrics, failure rates, confidence distributions, subscription billing and production monitoring directly inside PostgreSQL.
