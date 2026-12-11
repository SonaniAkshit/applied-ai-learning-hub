# 13. UNION, UNION ALL, INTERSECT and EXCEPT

**Module 02 — Intermediate SQL**

## 1. What are Set Operators?

Set operators combine or compare the results of two or more SELECT queries.

**AI use cases:**

- Combining multiple training datasets.
- Removing duplicate records.
- Detecting training and testing data leakage.
- Comparing model predictions.
- Finding unprocessed documents.
- Combining retrieval results from multiple sources.

### Types of Set Operators

| Operator | Purpose | Duplicates |
|---|---|---|
| `UNION` | Combine results | Removes |
| `UNION ALL` | Combine results | Preserves |
| `INTERSECT` | Return common records | Removes |
| `INTERSECT ALL` | Return common occurrences | Preserves shared occurrences |
| `EXCEPT` | Return records in the first query but absent from the second | Removes |
| `EXCEPT ALL` | Subtract matching occurrences | Preserves remaining occurrences |

---

# 2. Practice Dataset

Use your existing `ai_engineering` database.

## Training Dataset

```sql
CREATE TABLE practice.train_data (
    sample_id INT,
    label VARCHAR(50)
);
```

```sql
INSERT INTO practice.train_data
VALUES
    (1, 'Positive'),
    (2, 'Negative'),
    (3, 'Positive'),
    (4, 'Neutral'),
    (5, 'Negative');
```

## Testing Dataset

```sql
CREATE TABLE practice.test_data (
    sample_id INT,
    label VARCHAR(50)
);
```

```sql
INSERT INTO practice.test_data
VALUES
    (4, 'Neutral'),
    (5, 'Negative'),
    (6, 'Positive'),
    (7, 'Neutral'),
    (8, 'Negative');
```

### Dataset Overview

```text
Training Data : 1, 2, 3, 4, 5
Testing Data  :          4, 5, 6, 7, 8

Common IDs    :          4, 5
```

---

# 3. UNION

Combines results from multiple SELECT statements and removes duplicate rows.

### Syntax

```sql
SELECT column_name FROM table_a

UNION

SELECT column_name FROM table_b;
```

### Example

```sql
SELECT sample_id
FROM practice.train_data

UNION

SELECT sample_id
FROM practice.test_data

ORDER BY sample_id;
```

**Output**

```text
1, 2, 3, 4, 5, 6, 7, 8
```

**Total records:** 8

### Combine Complete Records

```sql
SELECT sample_id, label
FROM practice.train_data

UNION

SELECT sample_id, label
FROM practice.test_data

ORDER BY sample_id;
```

**Important:** UNION removes duplicate combinations of all selected columns. Matching IDs with different labels remain separate rows.

---

# 4. UNION ALL

Combines all query results while preserving duplicate records.

```sql
SELECT sample_id
FROM practice.train_data

UNION ALL

SELECT sample_id
FROM practice.test_data

ORDER BY sample_id;
```

**Output**

```text
1, 2, 3, 4, 4, 5, 5, 6, 7, 8
```

**Total records:** 10

## UNION vs UNION ALL

| Feature | UNION | UNION ALL |
|---|---|---|
| Combines results | Yes | Yes |
| Removes duplicates | Yes | No |
| Duplicate processing overhead | Yes | No |
| Performance | Generally slower | Generally faster |
| Use case | Unique combined datasets | Logs and transaction records |

### AI Example: Combine Datasets with Source Information

```sql
SELECT
    sample_id,
    label,
    'Training' AS source
FROM practice.train_data

UNION ALL

SELECT
    sample_id,
    label,
    'Testing' AS source
FROM practice.test_data;
```

Useful for tracking where each dataset record originated.

**Production tip:** Prefer `UNION ALL` when duplicate removal is unnecessary.

---

# 5. INTERSECT

Returns distinct records present in both query results.

```sql
SELECT sample_id
FROM practice.train_data

INTERSECT

SELECT sample_id
FROM practice.test_data

ORDER BY sample_id;
```

**Output**

| sample_id |
|---:|
| 4 |
| 5 |

## AI Application: Data Leakage Detection

Training and testing datasets should generally contain independent samples.

```sql
SELECT COUNT(*) AS overlapping_samples
FROM (
    SELECT sample_id
    FROM practice.train_data

    INTERSECT

    SELECT sample_id
    FROM practice.test_data
) AS overlap;
```

**Output**

```text
2
```

Two sample IDs appear in both datasets.

This may indicate data leakage and should be investigated before evaluating the model.

---

# 6. EXCEPT

Returns distinct records present in the first query but absent from the second query.

## 6.1 Training Records Missing from Testing

```sql
SELECT sample_id
FROM practice.train_data

EXCEPT

SELECT sample_id
FROM practice.test_data

ORDER BY sample_id;
```

**Output**

```text
1, 2, 3
```

## 6.2 Testing Records Missing from Training

```sql
SELECT sample_id
FROM practice.test_data

EXCEPT

SELECT sample_id
FROM practice.train_data

ORDER BY sample_id;
```

**Output**

```text
6, 7, 8
```

**Important:** The order of queries matters with EXCEPT.

```text
A EXCEPT B ≠ B EXCEPT A
```

---

# 7. Complete Set Operator Comparison

Assume:

```text
A = 1, 2, 3, 4, 5
B = 4, 5, 6, 7, 8
```

| Operation | Result | Count |
|---|---|---:|
| A UNION B | 1, 2, 3, 4, 5, 6, 7, 8 | 8 |
| A UNION ALL B | 1, 2, 3, 4, 4, 5, 5, 6, 7, 8 | 10 |
| A INTERSECT B | 4, 5 | 2 |
| A EXCEPT B | 1, 2, 3 | 3 |
| B EXCEPT A | 6, 7, 8 | 3 |

---

# 8. INTERSECT ALL and EXCEPT ALL

These operators consider the number of duplicate occurrences.

Assume:

```text
A = 1, 1, 2, 2, 2, 3
B = 1, 2, 2, 4
```

## INTERSECT ALL

Returns the minimum occurrence count shared by both datasets.

```sql
SELECT *
FROM (VALUES (1),(1),(2),(2),(2),(3)) AS a(id)

INTERSECT ALL

SELECT *
FROM (VALUES (1),(2),(2),(4)) AS b(id)

ORDER BY id;
```

```text
1, 2, 2
```

## EXCEPT ALL

Subtracts matching occurrences from the first dataset.

```sql
SELECT *
FROM (VALUES (1),(1),(2),(2),(2),(3)) AS a(id)

EXCEPT ALL

SELECT *
FROM (VALUES (1),(2),(2),(4)) AS b(id)

ORDER BY id;
```

```text
1, 2, 3
```

### Comparison

| Operator | Result |
|---|---|
| INTERSECT | 1, 2 |
| INTERSECT ALL | 1, 2, 2 |
| EXCEPT | 3 |
| EXCEPT ALL | 1, 2, 3 |

---

# 9. Rules of Set Operators

## Rule 1. Same Number of Columns

```sql
-- Incorrect
SELECT sample_id, label
FROM practice.train_data

UNION

SELECT sample_id
FROM practice.test_data;
```

Both queries must return the same number of columns.

## Rule 2. Compatible Data Types

```sql
SELECT 101::TEXT AS value

UNION

SELECT 'AI';
```

Use explicit casting when corresponding column types are incompatible.

## Rule 3. Column Names Come from the First Query

```sql
SELECT sample_id AS training_id
FROM practice.train_data

UNION

SELECT sample_id AS testing_id
FROM practice.test_data;
```

The resulting column name is `training_id`.

## Rule 4. ORDER BY Applies to the Combined Result

```sql
SELECT sample_id
FROM practice.train_data

UNION

SELECT sample_id
FROM practice.test_data

ORDER BY sample_id DESC;
```

## Rule 5. Parentheses for Individual LIMIT and ORDER BY

```sql
(
    SELECT sample_id
    FROM practice.train_data
    ORDER BY sample_id
    LIMIT 2
)

UNION ALL

(
    SELECT sample_id
    FROM practice.test_data
    ORDER BY sample_id
    LIMIT 2
)

ORDER BY sample_id;
```

**Output**

```text
1, 2, 4, 5
```

---

# 10. NULL Handling in Set Operators

Unlike ordinary equality comparisons, duplicate elimination in set operations treats corresponding NULL values as equal.

```sql
SELECT NULL

UNION

SELECT NULL;
```

**Output:** One NULL row.

```sql
SELECT NULL

UNION ALL

SELECT NULL;
```

**Output:** Two NULL rows.

```sql
SELECT NULL

INTERSECT

SELECT NULL;
```

**Output:** One NULL row.

---

# 11. Operator Precedence

PostgreSQL evaluates `INTERSECT` before `UNION` and `EXCEPT`.

```sql
SELECT 1

UNION

SELECT 2

INTERSECT

SELECT 2;
```

Equivalent to:

```sql
SELECT 1

UNION

(
    SELECT 2
    INTERSECT
    SELECT 2
);
```

Always use parentheses when combining multiple set operations to make the intended logic clear.

---

# 12. JOIN vs UNION

**Important interview question.**

| Feature | JOIN | UNION |
|---|---|---|
| Combination | Horizontal | Vertical |
| Main purpose | Combine related columns | Combine compatible rows |
| Matching condition | Usually required | Not required |
| Same column count required | No | Yes |
| Duplicate removal | No automatic removal | UNION removes duplicate rows |
| AI use case | Users with predictions | Combining datasets |

### Conceptual Example

```text
JOIN

User Information + Prediction Information
                    ↓
User ID | Name | Prediction | Confidence


UNION

Training Dataset
       +
Testing Dataset
       ↓
Combined Dataset
```

---

# 13. EXCEPT vs NOT IN vs NOT EXISTS

| Feature | EXCEPT | NOT IN | NOT EXISTS |
|---|---|---|---|
| Purpose | Set difference | Membership exclusion | Absence of matches |
| Removes duplicate output rows | Yes | No | No |
| NULL behaviour | Set comparison | Requires care | Depends on matching condition |
| Multiple-column comparison | Supported | Supported | Supported |
| Best use | Dataset comparison | Known non-NULL value lists | Missing related records |

---

# 14. Practical AI Implementation

## Example 1. RAG Document Processing

Suppose you have five documents, but embeddings have been generated for only three.

```sql
CREATE TEMP TABLE rag_documents (
    document_id INT PRIMARY KEY,
    title TEXT
);
```

```sql
CREATE TEMP TABLE rag_embeddings (
    document_id INT,
    model_version TEXT
);
```

```sql
INSERT INTO rag_documents
VALUES
    (1, 'Python'),
    (2, 'Machine Learning'),
    (3, 'Deep Learning'),
    (4, 'SQL'),
    (5, 'Generative AI');
```

```sql
INSERT INTO rag_embeddings
VALUES
    (1, 'v1'),
    (3, 'v1'),
    (5, 'v1');
```

### Find Missing Embeddings

```sql
SELECT document_id
FROM rag_documents

EXCEPT

SELECT document_id
FROM rag_embeddings
WHERE model_version = 'v1'

ORDER BY document_id;
```

| document_id |
|---:|
| 2 |
| 4 |

Only documents 2 and 4 require initial embedding generation for version `v1`.

---

## Example 2. Hybrid Search Candidate Retrieval

Hybrid search combines results from keyword search and vector similarity search.

```sql
CREATE TEMP TABLE vector_results (
    document_id INT,
    score NUMERIC(5,4)
);
```

```sql
CREATE TEMP TABLE keyword_results (
    document_id INT,
    score NUMERIC(5,4)
);
```

```sql
INSERT INTO vector_results
VALUES
    (1, 0.95),
    (2, 0.90),
    (3, 0.85);
```

```sql
INSERT INTO keyword_results
VALUES
    (2, 0.92),
    (3, 0.88),
    (4, 0.80);
```

### Retrieve Unique Candidate Documents

```sql
SELECT document_id
FROM vector_results

UNION

SELECT document_id
FROM keyword_results

ORDER BY document_id;
```

```text
1, 2, 3, 4
```

### Find Documents Retrieved by Both Methods

```sql
SELECT document_id
FROM vector_results

INTERSECT

SELECT document_id
FROM keyword_results

ORDER BY document_id;
```

```text
2, 3
```

### Find Documents Retrieved Only by Vector Search

```sql
SELECT document_id
FROM vector_results

EXCEPT

SELECT document_id
FROM keyword_results;
```

```text
1
```

This demonstrates candidate combination. Production hybrid search also requires a ranking strategy, such as Reciprocal Rank Fusion (RRF).

---

## Example 3. Symmetric Difference

Find records that exist in exactly one of two datasets.

```sql
(
    SELECT sample_id
    FROM practice.train_data

    EXCEPT

    SELECT sample_id
    FROM practice.test_data
)

UNION

(
    SELECT sample_id
    FROM practice.test_data

    EXCEPT

    SELECT sample_id
    FROM practice.train_data
)

ORDER BY sample_id;
```

**Output**

```text
1, 2, 3, 6, 7, 8
```

---

# 15. Common Mistakes

| Mistake | Correct Approach |
|---|---|
| Using UNION for transaction logs | Use UNION ALL when every record matters |
| Different column counts | Match selected column counts |
| Incompatible column types | Apply explicit casting |
| Assuming UNION sorts results | Use ORDER BY |
| Assuming UNION removes duplicate IDs only | Select the appropriate identifying columns |
| Reversing EXCEPT order | Identify the required direction |
| Combining incomparable similarity scores | Normalize scores or use rank fusion |
| Using UNION to detect data leakage | Use INTERSECT on sample identifiers |

---

# 16. Practice Problems

## 🟢 Beginner

Using `practice.train_data` and `practice.test_data`:

1. Combine both datasets and remove duplicates.
2. Combine both datasets while preserving duplicates.
3. Find common sample IDs.
4. Find training samples missing from testing.
5. Find testing samples missing from training.
6. Count unique sample IDs across both datasets.
7. Count all records, including duplicates.
8. Retrieve unique labels across both datasets.
9. Add a source column identifying training and testing records.
10. Return combined sample IDs in descending order.

## 🟡 Intermediate

11. Calculate the total number of overlapping sample IDs.
12. Calculate the percentage of testing samples appearing in training.
13. Find sample IDs appearing in exactly one dataset.
14. Retrieve the first three records from each dataset using UNION ALL.
15. Count records by label after combining both datasets.
16. Identify repeated sample IDs after UNION ALL.
17. Find documents without embeddings for a specific model version.
18. Find documents retrieved only through keyword search.
19. Compare INTERSECT and INTERSECT ALL using duplicate records.
20. Find common sample IDs having different labels across the two datasets.

---

## 🔴 Advanced

### Problem 21. Dataset Leakage Report

Generate a single report containing:

- Total training samples
- Total testing samples
- Unique combined samples
- Overlapping samples
- Training-only samples
- Testing-only samples
- Testing leakage percentage

### Formula

\[
\text{Leakage Percentage} =
\frac{\text{Overlapping Unique IDs}}
{\text{Total Unique Testing IDs}}\times100
\]

### Expected Result

| Metric | Value |
|---|---:|
| Training samples | 5 |
| Testing samples | 5 |
| Unique combined samples | 8 |
| Overlapping samples | 2 |
| Training-only samples | 3 |
| Testing-only samples | 3 |
| Testing leakage percentage | 40% |

Matching identifiers detect one form of leakage. Duplicate content with different IDs requires additional checks.

### Problem 22. Model Prediction Comparison

Create two tables:

```sql
CREATE TEMP TABLE model_a_predictions (
    sample_id INT,
    prediction TEXT
);

CREATE TEMP TABLE model_b_predictions (
    sample_id INT,
    prediction TEXT
);
```

Insert ten predictions into each table.

Identify:

- Identical predictions.
- Different predictions for common sample IDs.
- Samples evaluated only by Model A.
- Samples evaluated only by Model B.
- Prediction agreement percentage.

### Problem 23. Multi-Source AI Logs

Create three tables:

- `openai_logs`
- `gemini_logs`
- `llama_logs`

Each table should contain request ID, token consumption, cost and latency.

Combine logs using `UNION ALL` and calculate:

- Total requests
- Provider-wise requests
- Total token consumption
- Total API cost
- Average latency
- Most expensive provider by total spending

### Problem 24. Hybrid Retrieval Analysis

Using the vector and keyword results tables:

- Find all unique candidate documents.
- Find documents returned by both methods.
- Find documents exclusive to each method.
- Calculate retrieval overlap percentage.
- Count how many retrieval methods returned each document.
- Rank documents by the number of retrieval methods that found them.

---

# 17. Interview Questions

1. What is the difference between UNION and UNION ALL?
2. Why is UNION ALL generally faster?
3. What is the difference between JOIN and UNION?
4. What happens if two SELECT statements have different column counts?
5. How does UNION handle NULL values?
6. What is the difference between INTERSECT and INNER JOIN?
7. What is the difference between EXCEPT and NOT EXISTS?
8. What is the difference between EXCEPT and EXCEPT ALL?
9. Does UNION guarantee sorted output?
10. Which set operator has higher precedence?
11. How would you identify training and testing data leakage?
12. How would you combine results from multiple AI retrieval systems?
13. How would you find documents missing embeddings?
14. How would you calculate the symmetric difference between two tables?

**Notes:** `13-union-intersect-except.md`

**Practice:** `13-set-operators-practice.sql`

**Dataset:** `13-set-operators-dataset.sql`

## Study Priority

| Topic | Priority |
|---|---|
| UNION | Very High |
| UNION ALL | Very High |
| INTERSECT | Very High |
| EXCEPT | Very High |
| JOIN vs UNION | Very High |
| Dataset leakage detection | Very High |
| NULL handling | High |
| EXCEPT vs NOT EXISTS | High |
| INTERSECT ALL | Medium |
| EXCEPT ALL | Medium |