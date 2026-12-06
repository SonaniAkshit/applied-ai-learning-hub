# 08. Operators and NULL Handling in PostgreSQL

## 1. What are Operators?

Operators are symbols or keywords used to perform calculations, comparisons and logical operations on data.

### Types of Operators

| Category | Operators |
|---|---|
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `^` |
| Comparison | `=`, `!=`, `<>`, `>`, `<`, `>=`, `<=` |
| Logical | `AND`, `OR`, `NOT` |
| Range | `BETWEEN`, `NOT BETWEEN` |
| Membership | `IN`, `NOT IN` |
| Pattern Matching | `LIKE`, `ILIKE`, `NOT LIKE` |
| NULL | `IS NULL`, `IS NOT NULL` |
| Concatenation | `\|\|` |
| Array | `ANY`, `ALL`, `@>`, `&&` |
| JSON | `->`, `->>`, `@>` |

**Practice dataset:** Continue using the `practice.models` table from Topic 07.

---

# 2. Arithmetic Operators

Used to perform mathematical calculations.

| Operator | Operation | Example | Output |
|---|---|---|---|
| `+` | Addition | `10 + 3` | 13 |
| `-` | Subtraction | `10 - 3` | 7 |
| `*` | Multiplication | `10 * 3` | 30 |
| `/` | Division | `10 / 3` | 3 |
| `%` | Modulus | `10 % 3` | 1 |
| `^` | Exponentiation | `10 ^ 3` | 1000 |

```sql
SELECT
    10 + 3 AS addition,
    10 - 3 AS subtraction,
    10 * 3 AS multiplication,
    10 / 3 AS division,
    10 % 3 AS remainder,
    10 ^ 3 AS power;
```

### Integer vs Decimal Division

```sql
SELECT 10 / 3;
```

```text
3
```

```sql
SELECT ROUND(10.0 / 3, 2);
```

```text
3.33
```

### AI Example: API Cost Calculation

```sql
SELECT
    model_name,
    cost,
    cost * 1000 AS cost_per_1000,
    cost * 1000000 AS cost_per_million
FROM practice.models;
```

**Important:** Python uses `**` for exponentiation, while PostgreSQL uses `^`.

---

# 3. Comparison Operators

Comparison operators return `TRUE`, `FALSE` or `NULL` (unknown).

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `!=` | Not equal |
| `<>` | Not equal, SQL standard |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

```sql
SELECT model_name, accuracy
FROM practice.models
WHERE accuracy >= 95;
```

### Comparison Inside SELECT

```sql
SELECT
    model_name,
    accuracy,
    accuracy >= 90 AS meets_threshold
FROM practice.models
ORDER BY model_id;
```

### Sample Output

| model_name | accuracy | meets_threshold |
|---|---:|---|
| Model_A | 95.50 | TRUE |
| Model_B | 89.00 | FALSE |
| Model_J | NULL | NULL |

---

# 4. Logical Operators

## 4.1 AND

All conditions must be true.

```sql
SELECT *
FROM practice.models
WHERE accuracy >= 90
  AND latency_ms <= 150;
```

## 4.2 OR

At least one condition must be true.

```sql
SELECT *
FROM practice.models
WHERE accuracy >= 95
   OR cost <= 0.002;
```

## 4.3 NOT

Reverses a Boolean condition.

```sql
SELECT *
FROM practice.models
WHERE NOT is_active;
```

## 4.4 Operator Precedence

Simplified order from highest to lowest:

| Priority | Operators |
|---|---|
| 1 | Parentheses `()` |
| 2 | Exponentiation `^` |
| 3 | `*`, `/`, `%` |
| 4 | `+`, `-` |
| 5 | Comparison and related predicates |
| 6 | `NOT` |
| 7 | `AND` |
| 8 | `OR` |

```sql
SELECT *
FROM practice.models
WHERE (provider = 'OpenAI' OR provider = 'Google')
  AND accuracy >= 90;
```

Use parentheses whenever combining `AND` and `OR`.

---

# 5. Range and Membership Operators

## 5.1 BETWEEN

Includes both boundary values.

```sql
SELECT *
FROM practice.models
WHERE accuracy BETWEEN 90 AND 95;
```

## 5.2 NOT BETWEEN

```sql
SELECT *
FROM practice.models
WHERE latency_ms NOT BETWEEN 100 AND 200;
```

## 5.3 IN

```sql
SELECT *
FROM practice.models
WHERE provider IN ('OpenAI', 'Google', 'Meta');
```

## 5.4 NOT IN

```sql
SELECT *
FROM practice.models
WHERE provider NOT IN ('OpenAI', 'Meta');
```

---

# 6. Pattern Matching Operators

| Pattern | Meaning |
|---|---|
| `'A%'` | Starts with A |
| `'%A'` | Ends with A |
| `'%AI%'` | Contains AI |
| `'_a%'` | Second character is a |
| `'___'` | Exactly three characters |
| `'Model__'` | Model followed by exactly two characters |

## LIKE

Case-sensitive pattern matching.

```sql
SELECT *
FROM practice.models
WHERE provider LIKE 'Open%';
```

## ILIKE

Case-insensitive pattern matching.

```sql
SELECT *
FROM practice.models
WHERE provider ILIKE '%openai%';
```

## NOT LIKE

```sql
SELECT *
FROM practice.models
WHERE provider NOT LIKE 'G%';
```

---

# 7. String Concatenation Operator

The `||` operator combines strings.

```sql
SELECT
    model_name || ' - ' || provider AS model_details
FROM practice.models;
```

### Sample Output

```text
Model_A - OpenAI
Model_B - Google
Model_C - Meta
```

### CONCAT Function

```sql
SELECT CONCAT(
    model_name,
    ' | Accuracy: ',
    accuracy,
    '%'
) AS details
FROM practice.models;
```

### CONCAT vs `||` with NULL

```sql
SELECT 'Hello' || NULL;
```

```text
NULL
```

```sql
SELECT CONCAT('Hello', NULL);
```

```text
Hello
```

`CONCAT()` ignores NULL arguments.

---

# 8. PostgreSQL-Specific Operators

## 8.1 ANY

Returns true if the comparison succeeds for at least one array element.

```sql
SELECT *
FROM practice.models
WHERE provider = ANY(
    ARRAY['OpenAI', 'Google']
);
```

## 8.2 ALL

Returns true if the comparison succeeds for every array element.

```sql
SELECT *
FROM practice.models
WHERE accuracy > ALL(
    ARRAY[85, 90, 92]
);
```

Equivalent here to:

```sql
WHERE accuracy > 92
```

## 8.3 Array Operators

```sql
SELECT ARRAY[1, 2, 3] @> ARRAY[1, 2];
```

```text
TRUE
```

```sql
SELECT ARRAY[1, 2, 3] && ARRAY[3, 4];
```

```text
TRUE
```

| Operator | Meaning |
|---|---|
| `@>` | Contains |
| `<@` | Is contained by |
| `&&` | Has overlapping elements |

## 8.4 JSONB Operators

```sql
SELECT '{"model":"Llama"}'::JSONB ->> 'model';
```

```text
Llama
```

| Operator | Purpose |
|---|---|
| `->` | Extract JSON value |
| `->>` | Extract value as text |
| `@>` | Check JSONB containment |
| `?` | Check top-level key or string element |

Useful for filtering AI model configurations and document metadata.

---

# 9. NULL Handling

## What is NULL?

NULL represents missing, unknown or unavailable information.

| Value | Meaning |
|---|---|
| `NULL` | Unknown or missing |
| `0` | Known numerical zero |
| `''` | Empty string |
| `FALSE` | Known Boolean false |
| `'NULL'` | Literal text |

### AI Example

| Model | Accuracy | Meaning |
|---|---:|---|
| Model_A | 95.50 | Evaluated successfully |
| Model_B | 0.00 | Evaluated with zero accuracy |
| Model_C | NULL | Accuracy unavailable |

Missing accuracy and zero accuracy have different meanings.

---

# 10. Three-Valued Logic

SQL uses three logical states:

- TRUE
- FALSE
- UNKNOWN (NULL)

## 10.1 Comparison with NULL

```sql
SELECT
    NULL = NULL,
    NULL <> NULL,
    10 > NULL,
    100 + NULL;
```

All four expressions return NULL.

## 10.2 Logical Truth Table

| A | B | A AND B | A OR B |
|---|---|---|---|
| TRUE | TRUE | TRUE | TRUE |
| TRUE | FALSE | FALSE | TRUE |
| FALSE | FALSE | FALSE | FALSE |
| TRUE | NULL | NULL | TRUE |
| FALSE | NULL | FALSE | NULL |
| NULL | NULL | NULL | NULL |

```sql
SELECT NOT NULL::BOOLEAN;
```

```text
NULL
```

**Important:** The `WHERE` clause returns only rows where the condition evaluates to TRUE. Both FALSE and NULL are excluded.

---

# 11. IS NULL and IS NOT NULL

## Find Missing Values

```sql
SELECT model_name, accuracy
FROM practice.models
WHERE accuracy IS NULL;
```

| model_name | accuracy |
|---|---|
| Model_J | NULL |

## Find Available Values

```sql
SELECT model_name, accuracy
FROM practice.models
WHERE accuracy IS NOT NULL;
```

### Incorrect vs Correct

```sql
-- Incorrect
WHERE accuracy = NULL

-- Correct
WHERE accuracy IS NULL
```

```sql
-- Incorrect
WHERE accuracy != NULL

-- Correct
WHERE accuracy IS NOT NULL
```

---

# 12. COALESCE()

Returns the first non-NULL value from a list of expressions.

### Syntax

```sql
COALESCE(value1, value2, default_value)
```

### Example

```sql
SELECT COALESCE(NULL, NULL, 100, 200);
```

```text
100
```

### Replace Missing Values for Display

```sql
SELECT
    model_name,
    COALESCE(accuracy::TEXT, 'Not Evaluated')
        AS accuracy_status
FROM practice.models;
```

| model_name | accuracy_status |
|---|---|
| Model_A | 95.50 |
| Model_B | 89.00 |
| Model_J | Not Evaluated |

### AI Example: Default Token Usage

```sql
SELECT
    COALESCE(NULL::INT, 0) AS output_tokens;
```

**Production tip:** Replace NULL with zero only when zero is a valid business assumption. Missing evaluation scores should generally remain unknown.

---

# 13. NULLIF()

Returns NULL when two expressions are equal. Otherwise, it returns the first expression.

### Syntax

```sql
NULLIF(value1, value2)
```

```sql
SELECT NULLIF(10, 10);
```

```text
NULL
```

```sql
SELECT NULLIF(10, 5);
```

```text
10
```

## 13.1 Prevent Division by Zero

### Incorrect

```sql
SELECT 100 / 0;
```

```text
ERROR: division by zero
```

### Correct

```sql
SELECT 100 / NULLIF(0, 0);
```

```text
NULL
```

## 13.2 AI Accuracy Calculation

```sql
SELECT
    85 * 100.0 / NULLIF(100, 0)
    AS accuracy_percentage;
```

```text
85.00
```

## 13.3 Convert Empty Strings into NULL

```sql
SELECT NULLIF('', '');
```

```text
NULL
```

Useful for cleaning datasets before inserting records into a database.

---

# 14. COALESCE vs NULLIF

| Feature | COALESCE | NULLIF |
|---|---|---|
| Purpose | Provide fallback value | Convert matching value to NULL |
| Arguments | One or more | Two |
| Common use | Missing data handling | Division-by-zero prevention |
| Example | `COALESCE(NULL, 0)` | `NULLIF(0, 0)` |
| Output | 0 | NULL |

### Combined Example

```sql
SELECT COALESCE(
    100.0 / NULLIF(0, 0),
    0
) AS result;
```

```text
0
```

Use this combination only when returning zero for an undefined calculation is appropriate.

---

# 15. IS DISTINCT FROM

Provides NULL-safe comparison.

| Expression | Result |
|---|---|
| `10 IS DISTINCT FROM 20` | TRUE |
| `10 IS DISTINCT FROM 10` | FALSE |
| `NULL IS DISTINCT FROM NULL` | FALSE |
| `10 IS DISTINCT FROM NULL` | TRUE |
| `NULL IS NOT DISTINCT FROM NULL` | TRUE |

```sql
SELECT *
FROM practice.models
WHERE accuracy IS DISTINCT FROM 97;
```

Unlike `accuracy <> 97`, this query also includes rows with NULL accuracy.

**AI use case:** Detecting changes between previous and current prediction values, including missing values.

---

# 16. NULL with Aggregate Functions

Most common aggregate functions ignore NULL input values.

```sql
SELECT
    COUNT(*) AS total_models,
    COUNT(accuracy) AS evaluated_models,
    COUNT(*) - COUNT(accuracy) AS missing_scores,
    ROUND(AVG(accuracy), 2) AS average_accuracy
FROM practice.models;
```

### Expected Output

| total_models | evaluated_models | missing_scores | average_accuracy |
|---:|---:|---:|---:|
| 10 | 9 | 1 | 92.17 |

### COUNT(*) vs COUNT(column)

| Function | Behaviour |
|---|---|
| `COUNT(*)` | Counts all rows |
| `COUNT(column)` | Counts non-NULL values |
| `COUNT(DISTINCT column)` | Counts distinct non-NULL values |
| `AVG(column)` | Averages non-NULL values |
| `SUM(column)` | Sums non-NULL values |

### Important Difference

```sql
SELECT AVG(accuracy)
FROM practice.models;
```

```sql
SELECT AVG(COALESCE(accuracy, 0))
FROM practice.models;
```

The second query treats missing scores as zero and changes the calculated average.

---

# 17. NOT IN and NULL Trap

**Important interview concept.**

```sql
SELECT *
FROM practice.models
WHERE provider NOT IN ('Meta', NULL);
```

This returns zero records from the practice dataset.

### Why?

The condition behaves like:

```sql
WHERE provider <> 'Meta'
  AND provider <> NULL
```

The comparison with NULL produces UNKNOWN, preventing any row from satisfying the entire condition.

### Correct Approach

```sql
SELECT *
FROM practice.models
WHERE provider NOT IN ('Meta');
```

When working with nullable subquery results, consider `NOT EXISTS`, which we'll cover in the subquery module.

---

# 18. Practical AI Implementation

## Example 1. AI Model Efficiency Score

Calculate cost-adjusted model performance.

```sql
SELECT
    model_name,
    accuracy,
    cost,
    ROUND(
        accuracy / NULLIF(cost, 0),
        2
    ) AS efficiency_score
FROM practice.models
WHERE is_active = TRUE
  AND accuracy IS NOT NULL
ORDER BY efficiency_score DESC NULLS LAST;
```

This is a simplified practice metric. Actual model selection should also consider latency, quality, reliability and application requirements.

## Example 2. Model Evaluation Completeness

```sql
SELECT
    COUNT(*) AS total_models,

    COUNT(accuracy) AS evaluated,

    COUNT(*) - COUNT(accuracy) AS pending,

    ROUND(
        COUNT(accuracy) * 100.0
        / NULLIF(COUNT(*), 0),
        2
    ) AS completion_percentage

FROM practice.models;
```

| total_models | evaluated | pending | completion_percentage |
|---:|---:|---:|---:|
| 10 | 9 | 1 | 90.00 |

## Example 3. Deployment Eligibility

```sql
SELECT
    model_name,
    accuracy,
    latency_ms,
    cost,

    COALESCE(
        accuracy >= 90
        AND latency_ms <= 150
        AND cost <= 0.005
        AND is_active,
        FALSE
    ) AS deployment_ready

FROM practice.models
ORDER BY model_id;
```

Missing required information prevents a model from being marked deployment-ready.

---

# 19. Common Mistakes

| Mistake | Correct Approach |
|---|---|
| `= NULL` | `IS NULL` |
| `!= NULL` | `IS NOT NULL` |
| `5 / 2` expecting 2.5 | `5.0 / 2` |
| Using `==` | Use `=` |
| Division by zero | Use `NULLIF()` |
| Treating NULL as zero everywhere | Apply business rules |
| `NOT IN` containing NULL | Filter NULLs or use NOT EXISTS |
| Ignoring logical precedence | Use parentheses |
| Assuming COUNT(column) counts all rows | Use COUNT(*) |
| Using LIKE for case-insensitive search | Use ILIKE |

---

# 20. Practice Problems

## 🟢 Beginner

1. Calculate the cost of 10,000 requests for each model.
2. Convert latency from milliseconds into seconds.
3. Retrieve models with accuracy above 90%.
4. Find models with accuracy between 85 and 95.
5. Retrieve models belonging to Google or Meta using IN.
6. Find models whose names end with A or B.
7. Retrieve models with missing accuracy.
8. Replace NULL accuracy with `Not Evaluated` for display.
9. Combine model name and provider into a single column.
10. Calculate the number of evaluated and unevaluated models.

## 🟡 Intermediate

11. Calculate the percentage of missing accuracy values.
12. Find active models with accuracy above 90% and cost below $0.005.
13. Calculate accuracy divided by latency without division-by-zero errors.
14. Compare average accuracy with and without replacing NULL values with zero.
15. Retrieve all models whose accuracy differs from 97, including NULL values.
16. Convert empty and space-only strings into NULL.
17. Retrieve models using `ANY` instead of `IN`.
18. Calculate each model's estimated cost after a 15% discount.

## 🔴 Advanced

### Problem 19. AI Prediction Quality Report

Create a practice table.

```sql
CREATE TEMP TABLE predictions (
    prediction_id INT,
    actual_label TEXT,
    predicted_label TEXT,
    confidence NUMERIC(5,4)
);
```

```sql
INSERT INTO predictions
VALUES
    (1, 'positive', 'positive', 0.95),
    (2, 'negative', 'positive', 0.70),
    (3, 'positive', NULL, NULL),
    (4, 'negative', 'negative', 0.89),
    (5, NULL, 'positive', 0.92),
    (6, 'positive', 'positive', NULL);
```

Calculate:

- Total predictions
- Missing predictions
- Missing confidence scores
- Correct predictions
- Incorrect predictions
- Average available confidence
- Accuracy using only records with both labels available

### Problem 20. Token Usage Analysis

```sql
CREATE TEMP TABLE api_usage (
    request_id INT,
    input_tokens INT,
    output_tokens INT,
    latency_ms INT,
    cost NUMERIC(10,6)
);
```

```sql
INSERT INTO api_usage
VALUES
    (1, 100, 50, 200, 0.003),
    (2, 200, NULL, 350, 0.005),
    (3, 150, 100, 0, 0.004),
    (4, NULL, 80, 120, NULL),
    (5, 0, 0, 500, 0.000);
```

Calculate:

- Total known token usage
- Missing token records
- Cost per 1,000 tokens for complete records
- Output tokens per second
- Average available request cost
- Requests requiring data-quality investigation

Prevent division-by-zero errors and preserve unknown values where appropriate.

---

# 21. Predict the Output

Solve these without executing them first.

```sql
-- Q1
SELECT NULL = NULL;
```

```sql
-- Q2
SELECT NULL IS NULL;
```

```sql
-- Q3
SELECT COALESCE(NULL, NULL, 0, 100);
```

```sql
-- Q4
SELECT NULLIF(20, 20);
```

```sql
-- Q5
SELECT 100 + NULL;
```

```sql
-- Q6
SELECT TRUE OR NULL;
```

```sql
-- Q7
SELECT FALSE AND NULL;
```

```sql
-- Q8
SELECT 10 NOT IN (1, 2, NULL);
```

```sql
-- Q9
SELECT NULL IS DISTINCT FROM NULL;
```

```sql
-- Q10
SELECT 15 / 4, 15.0 / 4;
```

---

# 22. Interview Questions

1. What is the difference between NULL, zero and an empty string?
2. Why does `NULL = NULL` return NULL?
3. Explain SQL three-valued logic.
4. What is the difference between COALESCE and NULLIF?
5. How do you prevent division-by-zero errors?
6. What is the difference between COUNT(*) and COUNT(column)?
7. Why can NOT IN produce unexpected results with NULL?
8. What is IS DISTINCT FROM?
9. What is the difference between ANY and ALL?
10. How does NULL affect aggregate functions?
11. How would you handle missing model evaluation scores?
12. How would you calculate accuracy when predictions are missing?


**Notes:** `08-operators-and-null-handling.md`

**Practice:** `08-operators-and-null-handling-practice.sql`

## Study Priority

| Topic | Priority |
|---|---|
| Arithmetic and comparison operators | Very High |
| Logical operators | Very High |
| NULL handling | Very High |
| COALESCE | Very High |
| NULLIF | Very High |
| Three-valued logic | Very High |
| NOT IN and NULL trap | Very High |
| IS DISTINCT FROM | High |
| ANY and ALL | Medium |
| Array and JSONB operators | Medium for now |

---

# Module 01 — SQL Fundamentals Completed

| Topic | Status |
|---|---|
| 01. DBMS, RDBMS and PostgreSQL | ✅ Covered |
| 02. PostgreSQL installation and pgAdmin | ✅ Covered |
| 03. Databases, schemas, tables and data types | ✅ Covered |
| 04. DDL, DML, DQL, DCL and TCL | ✅ Covered |
| 05. CRUD operations | ✅ Covered |
| 06. Constraints and keys | ✅ Covered |
| 07. Filtering, sorting and limiting | ✅ Covered |
| 08. Operators and NULL handling | ✅ Covered |

**My recommendation:** Make sure you can solve the prediction quality and token usage exercises independently. Incorrect NULL handling can silently produce misleading AI evaluation metrics, even when your SQL query executes successfully.
