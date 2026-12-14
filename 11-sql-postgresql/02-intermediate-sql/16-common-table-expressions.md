# 16. Common Table Expressions (CTEs)

**Module 02 — Intermediate SQL**

## 1. What is a CTE?

A Common Table Expression (CTE) is a named query result defined using the `WITH` keyword and available within a single SQL statement.

CTEs help break complex queries into smaller, readable and reusable logical steps.

**AI use cases:**

- Multi-stage data preprocessing
- Model performance evaluation
- Token usage analytics
- Customer billing reports
- RAG document processing
- Data quality validation

---

# 2. Basic Syntax

```sql
WITH cte_name AS (
    SELECT columns
    FROM table_name
    WHERE condition
)

SELECT *
FROM cte_name;
```

### Execution Logic

```text
Original Table
      ↓
CTE — Filter or transform data
      ↓
Main Query — Analyze results
      ↓
Final Output
```

**Practice datasets:**

- `practice.models` — Topic 07
- `practice.join_users` — Topic 11
- `practice.join_requests` — Topic 11

---

# 3. Single CTE

## Example: Retrieve High-Accuracy Models

```sql
WITH high_accuracy_models AS (

    SELECT
        model_name,
        provider,
        accuracy

    FROM practice.models

    WHERE accuracy >= 95
)

SELECT *
FROM high_accuracy_models
ORDER BY accuracy DESC, model_name;
```

### Expected Output

| model_name | provider | accuracy |
|---|---|---:|
| Model_E | Google | 97.00 |
| Model_I | Google | 97.00 |
| Model_A | OpenAI | 95.50 |

The CTE exists only during the execution of this statement.

---

# 4. CTE with Aggregate Functions

Calculate provider-wise model performance and select providers with average accuracy above 92%.

```sql
WITH provider_stats AS (

    SELECT
        provider,
        COUNT(*) AS total_models,
        AVG(accuracy) AS avg_accuracy,
        AVG(latency_ms) AS avg_latency

    FROM practice.models

    GROUP BY provider
)

SELECT
    provider,
    total_models,
    ROUND(avg_accuracy, 2) AS avg_accuracy,
    ROUND(avg_latency, 2) AS avg_latency

FROM provider_stats

WHERE avg_accuracy > 92

ORDER BY avg_accuracy DESC;
```

### Expected Output

| Provider | Models | Avg Accuracy | Avg Latency |
|---|---:|---:|---:|
| Google | 3 | 94.33 | 130.00 |
| Anthropic | 1 | 94.00 | 130.00 |

---

# 5. Multiple CTEs

Multiple CTEs can be defined using a single `WITH` keyword and separated by commas.

### Syntax

```sql
WITH first_cte AS (
    SELECT ...
),

second_cte AS (
    SELECT ...
    FROM first_cte
),

third_cte AS (
    SELECT ...
    FROM second_cte
)

SELECT *
FROM third_cte;
```

## Example: AI Model Deployment Pipeline

### Requirements

- Active models only.
- Accuracy ≥ 90%.
- Latency ≤ 150 ms.
- Cost ≤ $0.005.

```sql
WITH active_models AS (

    SELECT *
    FROM practice.models
    WHERE is_active = TRUE

),

accurate_models AS (

    SELECT *
    FROM active_models
    WHERE accuracy >= 90

),

deployable_models AS (

    SELECT *
    FROM accurate_models
    WHERE latency_ms <= 150
      AND cost <= 0.005
)

SELECT
    model_name,
    accuracy,
    latency_ms,
    cost

FROM deployable_models

ORDER BY accuracy DESC;
```

### Expected Output

| Model | Accuracy | Latency | Cost |
|---|---:|---:|---:|
| Model_I | 97.00 | 110 | 0.005 |
| Model_A | 95.50 | 120 | 0.005 |
| Model_G | 94.00 | 130 | 0.004 |
| Model_C | 92.50 | 150 | 0.002 |

### Logical Flow

```text
All Models (10)
      ↓
Active Models (8)
      ↓
Accurate Models (7)
      ↓
Deployable Models (4)
```

For this simple filtering example, a single WHERE clause would be shorter. Multiple CTEs become especially useful when each stage performs a different transformation.

---

# 6. CTE with JOIN

## User-Wise Token Usage

```sql
WITH usage_summary AS (

    SELECT
        user_id,
        COUNT(*) AS total_requests,
        SUM(tokens) AS total_tokens,
        SUM(cost) AS total_cost

    FROM practice.join_requests

    GROUP BY user_id
)

SELECT
    u.user_id,
    u.username,
    COALESCE(s.total_requests, 0) AS total_requests,
    COALESCE(s.total_tokens, 0) AS total_tokens,
    COALESCE(s.total_cost, 0) AS total_cost

FROM practice.join_users AS u

LEFT JOIN usage_summary AS s
    ON u.user_id = s.user_id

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

Pre-aggregating data before joining can prevent duplicate calculations when working with multiple one-to-many relationships.

---

# 7. CTE with Subquery

Find models performing above the overall average accuracy.

```sql
WITH average_score AS (

    SELECT AVG(accuracy) AS avg_accuracy
    FROM practice.models
)

SELECT
    model_name,
    accuracy

FROM practice.models

WHERE accuracy > (
    SELECT avg_accuracy
    FROM average_score
)

ORDER BY accuracy DESC, model_name;
```

### Alternative Using CROSS JOIN

```sql
WITH average_score AS (

    SELECT AVG(accuracy) AS avg_accuracy
    FROM practice.models
)

SELECT
    m.model_name,
    m.accuracy,
    ROUND(a.avg_accuracy, 2) AS overall_average

FROM practice.models AS m

CROSS JOIN average_score AS a

WHERE m.accuracy > a.avg_accuracy;
```

The CROSS JOIN works here because the aggregate CTE returns exactly one row.

---

# 8. CTE with CASE WHEN

Classify models and calculate the number of models in each category.

```sql
WITH categorized_models AS (

    SELECT
        model_name,

        CASE
            WHEN accuracy IS NULL THEN 'Pending'
            WHEN accuracy >= 95 THEN 'Excellent'
            WHEN accuracy >= 90 THEN 'Good'
            ELSE 'Below Target'
        END AS performance

    FROM practice.models
)

SELECT
    performance,
    COUNT(*) AS total_models

FROM categorized_models

GROUP BY performance

ORDER BY total_models DESC, performance;
```

| Performance | Total Models |
|---|---:|
| Below Target | 3 |
| Excellent | 3 |
| Good | 3 |
| Pending | 1 |

---

# 9. CTE vs Subquery vs Temporary Table vs View

**Important interview topic.**

| Feature | CTE | Subquery | Temporary Table | View |
|---|---|---|---|---|
| Syntax | WITH | Nested SELECT | CREATE TEMP TABLE | CREATE VIEW |
| Scope | Single statement | Containing query | Session by default | Until dropped |
| Reusable | Within statement | Limited | Multiple statements | Multiple statements |
| Stores result physically | Depends on execution plan | Depends on execution plan | Yes | No, for regular views |
| Supports indexes directly | No | No | Yes | No, for regular views |
| Best use | Multi-stage queries | Simple nested logic | Repeated intermediate processing | Reusable query definitions |

**Remember:**

- CTE — organize complex query logic.
- Subquery — retrieve intermediate results.
- Temporary table — reuse intermediate data across statements.
- View — save a reusable query definition.

---

# 10. Recursive CTE — Introduction

A recursive CTE references itself to process hierarchical or repetitive data.

### Components

- **Anchor query:** Initial result.
- **Recursive query:** Generates subsequent results.
- **Termination condition:** Stops recursion.

```sql
WITH RECURSIVE numbers AS (

    SELECT 1 AS n

    UNION ALL

    SELECT n + 1
    FROM numbers
    WHERE n < 5
)

SELECT *
FROM numbers;
```

### Output

| n |
|---:|
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |

### AI Applications

- Document hierarchy traversal
- Organizational structures
- Knowledge graph traversal
- Parent-child conversation threads
- Agent task dependency trees

We'll study recursive CTEs in detail in Topic 20.

---

# 11. Data-Modifying CTEs

PostgreSQL supports data-modifying statements such as INSERT, UPDATE and DELETE inside a CTE.

## 11.1 UPDATE with CTE

```sql
BEGIN;

WITH updated_models AS (

    UPDATE practice.models

    SET is_active = FALSE

    WHERE accuracy < 90
      AND is_active = TRUE

    RETURNING model_name, accuracy
)

SELECT COUNT(*) AS deactivated_models
FROM updated_models;

ROLLBACK;
```

The `RETURNING` clause provides modified records to the subsequent query.

## 11.2 DELETE with CTE

```sql
BEGIN;

WITH removed_models AS (

    DELETE FROM practice.models

    WHERE is_active = FALSE

    RETURNING model_name, provider
)

SELECT *
FROM removed_models;

ROLLBACK;
```

**Important:** The data-modifying statement executes even when the outer query does not consume every returned row.

---

# 12. MATERIALIZED and NOT MATERIALIZED

PostgreSQL can either materialize eligible CTE results or integrate their query logic into the surrounding query.

## MATERIALIZED

```sql
WITH model_data AS MATERIALIZED (

    SELECT *
    FROM practice.models
)

SELECT *
FROM model_data
WHERE accuracy >= 95;
```

Creates a separate intermediate result for the CTE.

## NOT MATERIALIZED

```sql
WITH model_data AS NOT MATERIALIZED (

    SELECT *
    FROM practice.models
)

SELECT *
FROM model_data
WHERE accuracy >= 95;
```

Allows eligible CTE logic to be integrated into the main query, potentially enabling additional optimization.

| MATERIALIZED | NOT MATERIALIZED |
|---|---|
| Separate intermediate result | Allows query folding |
| Can avoid repeated computation | Can allow filter pushdown |
| May require additional storage | May repeat calculations |
| Useful for expensive reused results | Useful for selective filtering |

**Production tip:** A CTE does not automatically improve performance. Use `EXPLAIN ANALYZE` to compare execution plans.

---

# 13. Production Practical — AI User Billing Pipeline

Build a multi-stage analytical query that calculates user spending, identifies high-usage customers and generates a billing report.

### Business Requirements

- Include all registered users.
- Calculate total requests.
- Calculate total token consumption.
- Calculate total spending.
- Calculate average registered-user spending.
- Classify users by usage level.
- Identify above-average spenders.

```sql
WITH request_summary AS (

    SELECT
        user_id,
        COUNT(*) AS total_requests,
        SUM(tokens) AS total_tokens,
        SUM(cost) AS total_cost

    FROM practice.join_requests

    GROUP BY user_id

),

user_summary AS (

    SELECT
        u.user_id,
        u.username,

        COALESCE(r.total_requests, 0)
            AS total_requests,

        COALESCE(r.total_tokens, 0)
            AS total_tokens,

        COALESCE(r.total_cost, 0)
            AS total_cost

    FROM practice.join_users AS u

    LEFT JOIN request_summary AS r
        ON u.user_id = r.user_id

),

average_spending AS (

    SELECT AVG(total_cost) AS avg_cost
    FROM user_summary

),

classified_users AS (

    SELECT
        *,

        CASE
            WHEN total_tokens = 0 THEN 'Inactive'
            WHEN total_tokens >= 1000 THEN 'High Usage'
            WHEN total_tokens >= 500 THEN 'Medium Usage'
            ELSE 'Low Usage'
        END AS usage_category

    FROM user_summary
)

SELECT
    u.username,
    u.total_requests,
    u.total_tokens,
    u.total_cost,
    u.usage_category,

    CASE
        WHEN u.total_cost > a.avg_cost
            THEN 'Above Average'
        ELSE 'At or Below Average'
    END AS spending_status

FROM classified_users AS u

CROSS JOIN average_spending AS a

ORDER BY u.total_cost DESC, u.user_id;
```

### Expected Output

| Username | Requests | Tokens | Cost | Usage Category | Spending |
|---|---:|---:|---:|---|---|
| Akshit | 2 | 1200 | 0.012 | High Usage | Above Average |
| Priya | 1 | 400 | 0.004 | Low Usage | Above Average |
| Rahul | 1 | 300 | 0.003 | Low Usage | At or Below Average |
| Neha | 0 | 0 | 0 | Inactive | At or Below Average |
| Aman | 0 | 0 | 0 | Inactive | At or Below Average |

Average registered-user spending is `$0.0038`.

### Concepts Applied

- Multiple CTEs
- Aggregate functions
- LEFT JOIN
- CROSS JOIN
- COALESCE
- CASE WHEN
- GROUP BY
- ORDER BY

---

# 14. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| Using multiple WITH keywords at the same level | Separate CTEs using commas |
| Referencing a CTE in a later statement | Define it again or use a temporary table |
| Assuming CTEs always improve performance | Inspect execution plans |
| Using unnecessary CTEs for simple filtering | Keep simple queries direct |
| Missing recursive termination conditions | Define a safe stopping condition |
| Forgetting RETURNING in a data-modifying CTE | Use RETURNING when consuming modified rows |
| Selecting unnecessary columns | Select required columns |
| Joining multiple unaggregated child tables | Pre-aggregate where appropriate |

---

# 15. Practice Problems

## 🟢 Beginner

Using `practice.models`:

1. Create a CTE containing active models.
2. Retrieve models with accuracy above 90% using a CTE.
3. Calculate average accuracy using a CTE.
4. Retrieve the three fastest models using a CTE.
5. Find models with above-average accuracy.
6. Find models with below-average cost.
7. Calculate provider-wise total models.
8. Find providers with more than two models.
9. Retrieve models with missing accuracy.
10. Calculate estimated costs for 10,000 requests per model.

## 🟡 Intermediate

11. Use multiple CTEs to identify deployment-ready models.
12. Calculate average accuracy per provider and retrieve models exceeding their provider's average.
13. Find the cheapest model from each provider.
14. Calculate user-wise token consumption using CTE and JOIN.
15. Retrieve users with zero API requests.
16. Identify users spending above the registered-user average.
17. Categorize models into Excellent, Good, Average and Poor.
18. Calculate the percentage of models belonging to each category.
19. Find the second-highest distinct accuracy using CTEs.
20. Detect orphan API requests using CTEs.

---

## 🔴 Advanced

### Problem 21. AI Provider Performance Dashboard

Create multiple CTEs to calculate:

- Total models per provider
- Active model count
- Average accuracy
- Average latency
- Minimum cost
- Evaluation completion percentage
- Deployment-ready percentage

Return only providers with at least two evaluated models.

### Problem 22. AI Cost Optimization

Calculate:

- Average cost across evaluated active models.
- Average accuracy across evaluated active models.
- Models performing above average accuracy.
- Models costing below average.
- Models satisfying both conditions.

Rank them using the following simplified metric:

\[
\text{Efficiency}=\frac{\text{Accuracy}}{\text{Cost}}
\]

Handle zero and missing costs.

### Problem 23. RAG Document Processing Pipeline

Create three tables:

```text
documents
document_chunks
embeddings
```

Use multiple CTEs to identify:

- Documents without chunks.
- Chunks without embeddings.
- Fully processed documents.
- Partially processed documents.
- Embedding completion percentage per document.

### Problem 24. AI Billing Reconciliation

Assume three tables:

```text
users
api_requests
payments
```

Build separate CTEs for:

1. Total user API consumption.
2. Total payments received.
3. Remaining account balance.
4. Users with insufficient balance.
5. Users without any transactions.

Prevent double counting when joining requests and payments.

### Problem 25. Recursive Number Generation

Using `WITH RECURSIVE`:

- Generate numbers from 1 to 100.
- Return only even numbers.
- Calculate the sum of generated numbers.
- Generate a sequence of 12 monthly reporting dates.

---

# 16. Interview Questions

1. What is a Common Table Expression?
2. What is the difference between a CTE and a subquery?
3. Can one CTE reference another CTE?
4. Can a CTE be reused multiple times?
5. How long does a CTE exist?
6. What is the difference between CTEs and temporary tables?
7. What is the difference between CTEs and views?
8. Do CTEs always improve query performance?
9. What is a recursive CTE?
10. What are anchor and recursive queries?
11. Can INSERT, UPDATE and DELETE be used inside CTEs?
12. What is the difference between MATERIALIZED and NOT MATERIALIZED?
13. How can CTEs prevent double counting?
14. How would you calculate provider-specific above-average model accuracy?
15. How would you design a multi-stage AI billing report using CTEs?

**Notes:** `16-common-table-expressions.md`

**Practice:** `16-cte-practice.sql`

**Mini-project:** `16-ai-billing-analytics.sql`

## Study Priority

| Topic | Priority |
|---|---|
| Basic CTE | Very High |
| Multiple CTEs | Very High |
| CTE with JOIN | Very High |
| CTE with aggregation | Very High |
| CTE with CASE | Very High |
| CTE vs subquery | Very High |
| Data-modifying CTEs | High |
| Recursive CTEs | High |
| Materialization | Medium for now |

---

# Module 02 — Intermediate SQL Completed

| No. | Topic | Status |
|---|---|---|
| 09 | Aggregate Functions | ✅ Covered |
| 10 | GROUP BY and HAVING | ✅ Covered |
| 11 | All Types of JOINs | ✅ Covered |
| 12 | Subqueries and Correlated Subqueries | ✅ Covered |
| 13 | UNION, INTERSECT and EXCEPT | ✅ Covered |
| 14 | CASE WHEN and Conditional Expressions | ✅ Covered |
| 15 | String, Date and Mathematical Functions | ✅ Covered |
| 16 | Common Table Expressions | ✅ Covered |

**My recommendation:** Before moving forward, independently solve at least one query combining JOINs, CTEs, conditional aggregation, NULL handling and business metrics. These are the foundations of real-world analytical SQL.
