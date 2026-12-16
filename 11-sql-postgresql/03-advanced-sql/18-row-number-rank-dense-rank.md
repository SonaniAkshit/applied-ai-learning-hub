# 18. ROW_NUMBER(), RANK() and DENSE_RANK()

**Module 03 — Advanced SQL**

## 1. What are Ranking Functions?

Ranking functions are window functions that assign positions or ranks to individual rows based on a specified ordering.

**AI use cases:**

- Ranking AI models by accuracy.
- Retrieving top-K documents in RAG.
- Selecting the latest model version.
- Identifying duplicate records.
- Ranking users by token consumption.
- Selecting the best model per provider.

---

# 2. Quick Comparison

| Function | Duplicate Values | Skips Ranks |
|---|---|---|
| `ROW_NUMBER()` | Different numbers | No |
| `RANK()` | Same rank | Yes, after ties |
| `DENSE_RANK()` | Same rank | No |

### Example

| Model | Accuracy | ROW_NUMBER | RANK | DENSE_RANK |
|---|---:|---:|---:|---:|
| Model_A | 98 | 1 | 1 | 1 |
| Model_B | 95 | 2 | 2 | 2 |
| Model_C | 95 | 3 | 2 | 2 |
| Model_D | 90 | 4 | 4 | 3 |
| Model_E | 85 | 5 | 5 | 4 |

**Remember:**

```text
ROW_NUMBER → 1, 2, 3, 4, 5
RANK       → 1, 2, 2, 4, 5
DENSE_RANK → 1, 2, 2, 3, 4
```

**Practice dataset:** Use `practice.models` from Topic 07.

---

# 3. ROW_NUMBER()

Assigns a unique sequential number to every row within a partition.

### Syntax

```sql
ROW_NUMBER() OVER (
    PARTITION BY column_name
    ORDER BY column_name
)
```

## 3.1 Rank All Models by Accuracy

```sql
SELECT
    model_name,
    accuracy,

    ROW_NUMBER() OVER (
        ORDER BY accuracy DESC, model_id
    ) AS row_num

FROM practice.models

WHERE accuracy IS NOT NULL

ORDER BY row_num;
```

### Expected Output

| Model | Accuracy | Row Number |
|---|---:|---:|
| Model_E | 97.00 | 1 |
| Model_I | 97.00 | 2 |
| Model_A | 95.50 | 3 |
| Model_G | 94.00 | 4 |
| Model_C | 92.50 | 5 |
| Model_H | 91.00 | 6 |
| Model_B | 89.00 | 7 |
| Model_F | 88.50 | 8 |
| Model_D | 85.00 | 9 |

`model_id` acts as a unique tie-breaker to ensure deterministic ordering.

## 3.2 ROW_NUMBER with PARTITION BY

Assign separate sequential numbers for each provider.

```sql
SELECT
    provider,
    model_name,
    accuracy,

    ROW_NUMBER() OVER (
        PARTITION BY provider
        ORDER BY accuracy DESC NULLS LAST, model_id
    ) AS row_num

FROM practice.models

ORDER BY provider, row_num;
```

| Provider | Model | Accuracy | Row Number |
|---|---|---:|---:|
| Anthropic | Model_G | 94.00 | 1 |
| Google | Model_E | 97.00 | 1 |
| Google | Model_I | 97.00 | 2 |
| Google | Model_B | 89.00 | 3 |
| Meta | Model_C | 92.50 | 1 |
| Meta | Model_F | 88.50 | 2 |
| Meta | Model_J | NULL | 3 |
| OpenAI | Model_A | 95.50 | 1 |
| OpenAI | Model_H | 91.00 | 2 |
| OpenAI | Model_D | 85.00 | 3 |

The numbering restarts from 1 for every provider.

---

# 4. RANK()

Assigns the same rank to tied rows and skips subsequent ranking positions accordingly.

```sql
SELECT
    model_name,
    accuracy,

    RANK() OVER (
        ORDER BY accuracy DESC
    ) AS model_rank

FROM practice.models

WHERE accuracy IS NOT NULL

ORDER BY model_rank, model_id;
```

### Expected Output

| Model | Accuracy | Rank |
|---|---:|---:|
| Model_E | 97.00 | 1 |
| Model_I | 97.00 | 1 |
| Model_A | 95.50 | 3 |
| Model_G | 94.00 | 4 |
| Model_C | 92.50 | 5 |
| Model_H | 91.00 | 6 |
| Model_B | 89.00 | 7 |
| Model_F | 88.50 | 8 |
| Model_D | 85.00 | 9 |

Model_E and Model_I share rank 1. The next model receives rank 3.

**Use case:** Competition rankings, performance leaderboards and model benchmarking.

---

# 5. DENSE_RANK()

Assigns the same rank to tied rows without skipping subsequent ranks.

```sql
SELECT
    model_name,
    accuracy,

    DENSE_RANK() OVER (
        ORDER BY accuracy DESC
    ) AS dense_rank

FROM practice.models

WHERE accuracy IS NOT NULL

ORDER BY dense_rank, model_id;
```

### Expected Output

| Model | Accuracy | Dense Rank |
|---|---:|---:|
| Model_E | 97.00 | 1 |
| Model_I | 97.00 | 1 |
| Model_A | 95.50 | 2 |
| Model_G | 94.00 | 3 |
| Model_C | 92.50 | 4 |
| Model_H | 91.00 | 5 |
| Model_B | 89.00 | 6 |
| Model_F | 88.50 | 7 |
| Model_D | 85.00 | 8 |

**Use case:** Finding the second-highest or Nth-highest distinct value.

---

# 6. All Three Functions Together

```sql
SELECT
    model_name,
    accuracy,

    ROW_NUMBER() OVER (
        ORDER BY accuracy DESC, model_id
    ) AS row_num,

    RANK() OVER (
        ORDER BY accuracy DESC
    ) AS normal_rank,

    DENSE_RANK() OVER (
        ORDER BY accuracy DESC
    ) AS dense_rank

FROM practice.models

WHERE accuracy IS NOT NULL

ORDER BY row_num;
```

### Expected Output

| Model | Accuracy | ROW_NUMBER | RANK | DENSE_RANK |
|---|---:|---:|---:|---:|
| Model_E | 97.00 | 1 | 1 | 1 |
| Model_I | 97.00 | 2 | 1 | 1 |
| Model_A | 95.50 | 3 | 3 | 2 |
| Model_G | 94.00 | 4 | 4 | 3 |
| Model_C | 92.50 | 5 | 5 | 4 |
| Model_H | 91.00 | 6 | 6 | 5 |
| Model_B | 89.00 | 7 | 7 | 6 |
| Model_F | 88.50 | 8 | 8 | 7 |
| Model_D | 85.00 | 9 | 9 | 8 |

---

# 7. Important Interview Problems

## 7.1 Find the Second-Highest Accuracy

```sql
WITH ranked_models AS (

    SELECT
        model_name,
        accuracy,

        DENSE_RANK() OVER (
            ORDER BY accuracy DESC
        ) AS ranking

    FROM practice.models

    WHERE accuracy IS NOT NULL
)

SELECT model_name, accuracy
FROM ranked_models
WHERE ranking = 2;
```

| model_name | accuracy |
|---|---:|
| Model_A | 95.50 |

The same approach solves the classic second-highest salary interview question.

---

## 7.2 Find the Nth-Highest Accuracy

```sql
WITH ranked_models AS (

    SELECT
        model_name,
        accuracy,

        DENSE_RANK() OVER (
            ORDER BY accuracy DESC
        ) AS ranking

    FROM practice.models

    WHERE accuracy IS NOT NULL
)

SELECT *
FROM ranked_models
WHERE ranking = 3;
```

Change `3` to the required rank.

---

## 7.3 Find the Best Model per Provider

```sql
WITH ranked_models AS (

    SELECT
        provider,
        model_name,
        accuracy,

        ROW_NUMBER() OVER (
            PARTITION BY provider
            ORDER BY accuracy DESC, latency_ms, model_id
        ) AS row_num

    FROM practice.models

    WHERE accuracy IS NOT NULL
)

SELECT provider, model_name, accuracy

FROM ranked_models

WHERE row_num = 1

ORDER BY provider;
```

### Expected Output

| Provider | Model | Accuracy |
|---|---|---:|
| Anthropic | Model_G | 94.00 |
| Google | Model_E | 97.00 |
| Meta | Model_C | 92.50 |
| OpenAI | Model_A | 95.50 |

Google has two models with identical accuracy. The model with lower latency is selected.

---

## 7.4 Find All Highest-Accuracy Models per Provider

```sql
WITH ranked_models AS (

    SELECT
        provider,
        model_name,
        accuracy,

        DENSE_RANK() OVER (
            PARTITION BY provider
            ORDER BY accuracy DESC
        ) AS ranking

    FROM practice.models

    WHERE accuracy IS NOT NULL
)

SELECT *
FROM ranked_models

WHERE ranking = 1

ORDER BY provider, model_name;
```

This includes both Model_E and Model_I because they share Google's highest accuracy.

---

## 7.5 Top Three Models per Provider

```sql
WITH ranked_models AS (

    SELECT
        provider,
        model_name,
        accuracy,

        ROW_NUMBER() OVER (
            PARTITION BY provider
            ORDER BY accuracy DESC, model_id
        ) AS row_num

    FROM practice.models

    WHERE accuracy IS NOT NULL
)

SELECT *
FROM ranked_models
WHERE row_num <= 3
ORDER BY provider, row_num;
```

### Top-K Selection Rule

| Requirement | Function |
|---|---|
| At most three records per group | ROW_NUMBER |
| Top three competition positions including ties | RANK |
| Top three distinct scores including ties | DENSE_RANK |

---

# 8. Removing Duplicate Records Using ROW_NUMBER()

An important technique for data cleaning and preprocessing.

## Create Dataset

```sql
CREATE TEMP TABLE duplicate_users (
    user_id INT PRIMARY KEY,
    email TEXT,
    created_at DATE
);
```

```sql
INSERT INTO duplicate_users
VALUES
    (1, 'a@example.com', '2026-12-01'),
    (2, 'b@example.com', '2026-12-02'),
    (3, 'a@example.com', '2026-12-03'),
    (4, 'c@example.com', '2026-12-04'),
    (5, 'b@example.com', '2026-12-05');
```

## Identify Duplicates

```sql
WITH ranked_users AS (

    SELECT
        *,

        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY created_at DESC, user_id DESC
        ) AS row_num

    FROM duplicate_users
)

SELECT *
FROM ranked_users
WHERE row_num > 1;
```

### Output

| user_id | email | created_at | row_num |
|---:|---|---|---:|
| 1 | a@example.com | 2026-12-01 | 2 |
| 2 | b@example.com | 2026-12-02 | 2 |

## Keep Only the Latest Record

```sql
WITH ranked_users AS (

    SELECT
        *,

        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY created_at DESC, user_id DESC
        ) AS row_num

    FROM duplicate_users
)

SELECT *
FROM ranked_users
WHERE row_num = 1;
```

## Delete Duplicates Safely for Practice

```sql
BEGIN;

WITH ranked_users AS (

    SELECT
        user_id,

        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY created_at DESC, user_id DESC
        ) AS row_num

    FROM duplicate_users
)

DELETE FROM duplicate_users

WHERE user_id IN (
    SELECT user_id
    FROM ranked_users
    WHERE row_num > 1
)

RETURNING *;

ROLLBACK;
```

The rollback preserves your practice records.

---

# 9. Production AI Example — Top-K RAG Retrieval

Suppose a retrieval system returns multiple relevant documents for each user query.

## Step 1. Create Dataset

```sql
CREATE TEMP TABLE retrieval_scores (

    query_id INT,

    document_id INT,

    similarity_score NUMERIC(5,4),

    PRIMARY KEY (query_id, document_id)
);
```

```sql
INSERT INTO retrieval_scores
VALUES
    (1, 101, 0.95),
    (1, 102, 0.82),
    (1, 103, 0.98),
    (1, 104, 0.90),

    (2, 201, 0.88),
    (2, 202, 0.96),
    (2, 203, 0.91),
    (2, 204, 0.75);
```

## Step 2. Rank Documents Independently

```sql
WITH ranked_documents AS (

    SELECT
        query_id,
        document_id,
        similarity_score,

        ROW_NUMBER() OVER (
            PARTITION BY query_id
            ORDER BY similarity_score DESC, document_id
        ) AS document_rank

    FROM retrieval_scores

    WHERE similarity_score >= 0.80
)

SELECT *
FROM ranked_documents

WHERE document_rank <= 3

ORDER BY query_id, document_rank;
```

### Expected Output

| Query ID | Document ID | Similarity | Rank |
|---:|---:|---:|---:|
| 1 | 103 | 0.98 | 1 |
| 1 | 101 | 0.95 | 2 |
| 1 | 104 | 0.90 | 3 |
| 2 | 202 | 0.96 | 1 |
| 2 | 203 | 0.91 | 2 |
| 2 | 201 | 0.88 | 3 |

### Retrieval Pipeline

```text
Candidate Documents
        ↓
Similarity Threshold Filtering
        ↓
Partition by Query ID
        ↓
Rank by Similarity
        ↓
Select Top-K Documents
        ↓
LLM Context
```

This demonstrates batch top-K selection using precomputed similarity scores.

---

# 10. Production Example — Model Leaderboard

Rank models using multiple performance criteria.

### Priority

1. Highest accuracy.
2. Lowest latency.
3. Lowest cost.
4. Unique model ID as final tie-breaker.

```sql
WITH leaderboard AS (

    SELECT
        model_name,
        provider,
        accuracy,
        latency_ms,
        cost,

        ROW_NUMBER() OVER (
            ORDER BY
                accuracy DESC,
                latency_ms ASC,
                cost ASC,
                model_id ASC
        ) AS position

    FROM practice.models

    WHERE is_active = TRUE
      AND accuracy IS NOT NULL
)

SELECT *
FROM leaderboard
WHERE position <= 5
ORDER BY position;
```

### Expected Output

| Position | Model | Accuracy | Latency | Cost |
|---:|---|---:|---:|---:|
| 1 | Model_E | 97.00 | 100 | 0.006 |
| 2 | Model_I | 97.00 | 110 | 0.005 |
| 3 | Model_A | 95.50 | 120 | 0.005 |
| 4 | Model_G | 94.00 | 130 | 0.004 |
| 5 | Model_C | 92.50 | 150 | 0.002 |

---

# 11. Important Interview Trap

Consider these two queries.

### Query A

```sql
RANK() OVER (
    ORDER BY accuracy DESC
)
```

### Query B

```sql
RANK() OVER (
    ORDER BY accuracy DESC, model_id
)
```

| Model | Accuracy | Query A | Query B |
|---|---:|---:|---:|
| Model_E | 97 | 1 | 1 |
| Model_I | 97 | 1 | 2 |
| Model_A | 95.5 | 3 | 3 |

Adding a unique `model_id` inside the window ordering eliminates ties.

**Rule:** Add a unique tie-breaker to `ROW_NUMBER()` for deterministic results. Keep it outside the ranking window when equal scores should share a `RANK()` or `DENSE_RANK()`.

---

# 12. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| Using ranking functions directly in WHERE | Use a CTE or subquery |
| Using ROW_NUMBER for distinct salary rankings | Use DENSE_RANK |
| Forgetting PARTITION BY | Specify the required groups |
| Ignoring tied values | Select the correct ranking function |
| Ranking missing accuracy first | Use NULLS LAST or filter NULL |
| Assuming LIMIT 3 returns three rows per group | Use partitioned ROW_NUMBER |
| Adding unique IDs inside RANK unnecessarily | Preserve intended ties |
| Deleting duplicates without verification | Preview results and use transactions |

---

# 13. Practice Problems

## 🟢 Beginner

Using `practice.models`:

1. Assign sequential numbers to all models.
2. Rank models by accuracy.
3. Rank models by lowest latency.
4. Assign dense ranks based on cost.
5. Display all three ranking functions together.
6. Rank models separately for each provider.
7. Retrieve the top three models by accuracy.
8. Retrieve the five cheapest models.
9. Find the second-highest distinct accuracy.
10. Find the third-lowest distinct latency.

## 🟡 Intermediate

11. Retrieve the best model from each provider.
12. Retrieve the fastest model from each provider.
13. Retrieve the two cheapest models per provider.
14. Find all models sharing their provider's highest accuracy.
15. Rank active and inactive models separately.
16. Rank models using accuracy, latency and cost.
17. Identify duplicate model accuracy scores using ranking.
18. Retrieve models ranked between positions 3 and 7.
19. Calculate the difference between each model's accuracy and its provider's best accuracy.
20. Find providers whose second-highest distinct accuracy exceeds 90%.

---

## 🔴 Advanced

### Problem 21. Latest Model Version

Create a table:

```sql
CREATE TEMP TABLE model_versions (
    version_id INT PRIMARY KEY,
    model_name TEXT,
    version TEXT,
    accuracy NUMERIC(5,2),
    deployed_at TIMESTAMPTZ
);
```

Insert multiple versions of each model.

Retrieve:

- Latest version per model.
- Highest-accuracy version per model.
- Two most recent versions per model.
- Models whose latest version performs worse than their historical best.

### Problem 22. AI User Spending Leaderboard

Using `practice.join_users` and `practice.join_requests`:

- Calculate total user spending.
- Calculate total token consumption.
- Rank users by spending.
- Include users with zero spending.
- Assign equal ranks to equal spending.
- Retrieve the top three distinct spending levels.

### Problem 23. RAG Document Ranking

Using `retrieval_scores`:

- Select the top two documents per query.
- Exclude similarity scores below 0.85.
- Preserve all ties at the highest similarity score.
- Calculate the difference between each score and the best score for that query.
- Identify queries with fewer than three qualifying documents.

### Problem 24. Dataset Deduplication

Create a document table containing:

```text
document_id
source_url
content
updated_at
```

Implement:

- Duplicate URL detection.
- Latest record selection.
- Duplicate record counting.
- Selection of outdated records for deletion.
- Transaction-safe duplicate removal.

### Problem 25. Nth-Highest Salary

Solve the classic SQL interview problem using:

- DENSE_RANK()
- Correlated subquery
- DISTINCT with LIMIT and OFFSET

Test all approaches using duplicate salary values and confirm that they identify the same Nth-highest distinct salary.

---

# 14. Interview Questions

1. What is the difference between ROW_NUMBER, RANK and DENSE_RANK?
2. Which ranking function skips positions?
3. How do you find the second-highest distinct salary?
4. How do you retrieve the top three employees per department?
5. How does PARTITION BY affect ranking?
6. How do you remove duplicate records using ROW_NUMBER?
7. How do you retrieve the latest record per user?
8. Why should ROW_NUMBER have deterministic ordering?
9. What happens when a unique column is added to RANK ordering?
10. Can ranking functions be used directly inside WHERE?
11. How do you retrieve exactly K records per group when enough records exist?
12. How do you include tied records in top-K results?
13. How would you rank candidate documents in a RAG system?
14. How would you design an AI model evaluation leaderboard?

**Notes:** `18-row-number-rank-dense-rank.md`

**Practice:** `18-ranking-functions-practice.sql`

**Mini-project:** `18-rag-document-ranking.sql`

## Study Priority

| Topic | Priority |
|---|---|
| ROW_NUMBER | Very High |
| RANK | Very High |
| DENSE_RANK | Very High |
| Top-K per group | Very High |
| Nth-highest value | Very High |
| Duplicate removal | Very High |
| Latest record per group | Very High |
| Ranking with CTEs | Very High |
| Tie handling | Very High |
| RAG document ranking | Very High |

**My recommendation:** Master these four problem patterns before moving forward.

- Nth-highest distinct value.
- Top-K records per group.
- Latest record per group.
- Duplicate removal using ROW_NUMBER.

These patterns appear repeatedly in SQL interviews and real-world data engineering work.
