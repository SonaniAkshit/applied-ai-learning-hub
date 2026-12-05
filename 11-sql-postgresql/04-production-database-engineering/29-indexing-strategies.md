# 29. Indexing Strategies in PostgreSQL

**Module 04 — Production Database Engineering**

## 1. What is an Index?

An index is a data structure that helps PostgreSQL find records faster without scanning the entire table.

Similar to using a book's index to find a particular topic.

**Advantages**

- Faster data retrieval.
- Improved JOIN performance.
- Faster filtering and sorting.

**Disadvantages**

- Additional storage.
- Slower INSERT, UPDATE and DELETE operations.
- Additional maintenance overhead.

## 2. Practice Table

```sql
CREATE TABLE ai_requests (
    id BIGSERIAL PRIMARY KEY,
    user_id INT,
    model_name VARCHAR(50),
    tokens INT,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);
```

Generate 1 million records for performance testing.

```sql
INSERT INTO ai_requests
(user_id, model_name, tokens, metadata, created_at)
SELECT
    FLOOR(RANDOM() * 10000)::INT + 1,
    CASE WHEN RANDOM() < 0.5
         THEN 'GPT'
         ELSE 'Gemini'
    END,
    FLOOR(RANDOM() * 5000)::INT,
    jsonb_build_object(
        'status',
        CASE WHEN RANDOM() < 0.95
             THEN 'success'
             ELSE 'failed'
        END
    ),
    NOW() - (1000000 - i) * INTERVAL '1 second'
FROM generate_series(1, 1000000) AS i;

ANALYZE ai_requests;
```

## 3. Types of Indexes

| Index | Best Use Case |
|---|---|
| B-Tree | Equality, range, sorting |
| Hash | Exact equality |
| GIN | JSONB, arrays, full-text search |
| GiST | Spatial data, ranges, nearest-neighbour searches |
| BRIN | Large, physically ordered datasets |
| SP-GiST | Partitioned search spaces, geometric data |

PostgreSQL uses B-Tree by default. [postgresql.org](https://www.postgresql.org/docs/current/indexes-types.html?utm_source=chatgpt.com)

## 4. B-Tree Index

Most commonly used index.

Supports `=`, `<`, `>`, `<=`, `>=`, `BETWEEN` and sorting.

```sql
CREATE INDEX idx_user_id
ON ai_requests(user_id);
```

```sql
SELECT *
FROM ai_requests
WHERE user_id = 101;
```

**Use case:** Fetching a user's AI request history.

## 5. Hash Index

Used for exact equality comparisons.

```sql
CREATE INDEX idx_user_hash
ON ai_requests USING HASH(user_id);
```

```sql
SELECT *
FROM ai_requests
WHERE user_id = 500;
```

Hash indexes cannot support range queries or sorting.

B-Tree is generally the better starting choice. Avoid maintaining both indexes without a measured benefit.

## 6. GIN Index

**Generalized Inverted Index**

Useful for searching values inside complex data structures.

- JSONB
- Arrays
- Full-text search

```sql
CREATE INDEX idx_metadata_gin
ON ai_requests USING GIN(metadata);
```

```sql
SELECT *
FROM ai_requests
WHERE metadata @> '{"status":"failed"}';
```

`@>` checks whether a JSONB value contains another JSONB value.

**AI use case:** Searching document metadata and filtering RAG documents.

## 7. GiST Index

**Generalized Search Tree**

Useful for spatial data, ranges and supported nearest-neighbour searches.

```sql
CREATE TABLE locations (
    id SERIAL PRIMARY KEY,
    coordinates POINT
);
```

```sql
CREATE INDEX idx_location_gist
ON locations USING GIST(coordinates);
```

```sql
SELECT *
FROM locations
ORDER BY coordinates <-> POINT(10, 20)
LIMIT 5;
```

`<->` calculates distance between points.

**Note:** For AI embedding similarity searches, pgvector provides specialized indexes such as HNSW and IVFFlat.

## 8. BRIN Index

**Block Range Index**

Stores summaries of groups of physical table blocks.

Best suited for very large tables where values follow physical insertion order.

```sql
CREATE INDEX idx_created_brin
ON ai_requests USING BRIN(created_at);
```

```sql
SELECT *
FROM ai_requests
WHERE created_at >= NOW() - INTERVAL '1 hour';
```

**Use cases**

- AI application logs
- API request history
- Time-series data
- Monitoring systems

## 9. Composite Index

An index containing multiple columns.

```sql
CREATE INDEX idx_user_created
ON ai_requests(user_id, created_at DESC);
```

```sql
SELECT *
FROM ai_requests
WHERE user_id = 101
ORDER BY created_at DESC
LIMIT 10;
```

### Column Order Matters

For an index on `(user_id, created_at)`:

| Query condition | Expected efficiency |
|---|---|
| `WHERE user_id = 10` | High |
| `WHERE user_id = 10 AND created_at > ...` | High |
| `WHERE created_at > ...` | Generally lower |

Multicolumn B-Tree indexes are most efficient when queries constrain their leading columns. [postgresql.org](https://www.postgresql.org/docs/current/indexes-multicolumn.html?utm_source=chatgpt.com)

## 10. Partial Index

Indexes only rows satisfying a particular condition.

```sql
CREATE INDEX idx_failed_requests
ON ai_requests(user_id)
WHERE metadata @> '{"status":"failed"}';
```

```sql
SELECT *
FROM ai_requests
WHERE user_id = 101
AND metadata @> '{"status":"failed"}';
```

**Benefit:** Smaller index when only a small percentage of records satisfy the condition.

## 11. Expression Index

Creates an index on a calculated expression.

```sql
CREATE INDEX idx_lower_model
ON ai_requests(LOWER(model_name));
```

```sql
SELECT *
FROM ai_requests
WHERE LOWER(model_name) = 'gpt';
```

The planner may still choose a sequential scan when many rows match.

## 12. Unique Index

Prevents duplicate values.

```sql
CREATE TABLE ai_users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(150) NOT NULL
);
```

```sql
CREATE UNIQUE INDEX idx_unique_email
ON ai_users(email);
```

PostgreSQL automatically creates unique indexes for `PRIMARY KEY` and `UNIQUE` constraints.

## 13. Practical — Before vs After Indexing

### Step 1 — Without Index

```sql
EXPLAIN ANALYZE
SELECT *
FROM ai_requests
WHERE tokens = 2500;
```

Observe the execution time and scan method.

### Step 2 — Create Index

```sql
CREATE INDEX idx_tokens
ON ai_requests(tokens);
```

### Step 3 — With Index

```sql
EXPLAIN ANALYZE
SELECT *
FROM ai_requests
WHERE tokens = 2500;
```

### Compare Results

| Without Index | With Index |
|---|---|
| Usually Sequential Scan | Usually Index or Bitmap Scan |
| Examines more rows | Examines fewer rows |
| Higher expected execution time | Lower expected execution time |

Run each query multiple times and compare actual results.

## 14. Index Management

### View Indexes

```sql
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'ai_requests';
```

### Check Index Storage

```sql
SELECT pg_size_pretty(
    pg_indexes_size('ai_requests')
);
```

### Delete Index

```sql
DROP INDEX IF EXISTS idx_tokens;
```

### Create Index in Production

```sql
CREATE INDEX CONCURRENTLY idx_request_tokens
ON ai_requests(tokens);
```

Allows normal writes during index creation. Run outside an explicit transaction.

## 15. When to Avoid Indexing

- Very small tables.
- Rarely queried columns.
- Columns with poor selectivity.
- Frequently updated columns with little read benefit.
- Duplicate or redundant indexes.

**Production rule:** Create indexes based on actual query patterns and measured performance.

## 16. AI Engineering Use Cases

| Requirement | Recommended Index |
|---|---|
| User lookup | B-Tree |
| Chat history | Composite B-Tree |
| Document metadata filtering | GIN |
| API monitoring logs | BRIN |
| Failed request tracking | Partial Index |
| Unique API request ID | Unique Index |
| Embedding similarity search | HNSW / IVFFlat |
| Full-text document search | GIN |

## 17. Practice Problems

### Easy

1. Create a B-Tree index on `tokens`.
2. Create a Hash index on `user_id`.
3. Display all indexes of a table.
4. Check total index storage.
5. Remove an existing index.

### Intermediate

6. Create a composite index for fetching the latest 10 requests of a user.
7. Create a GIN index for JSONB metadata.
8. Create a partial index for failed requests.
9. Create an expression index for case-insensitive email searching.
10. Compare query performance before and after indexing.

### Advanced

11. Compare B-Tree and BRIN index storage on `created_at`.
12. Compare Hash and B-Tree equality lookup performance.
13. Measure INSERT performance with and without indexes.
14. Identify redundant indexes in `ai_requests`.
15. Optimize a query that fetches the latest 20 failed requests for a specific user.

## 18. Interview Questions

- How does indexing improve performance?
- Why do indexes slow down write operations?
- What is the difference between B-Tree and Hash?
- What is index selectivity?
- Why is column order important in composite indexes?
- What is a partial index?
- Why might PostgreSQL ignore an existing index?
- What is the difference between GIN and GiST?
- When would you choose BRIN over B-Tree?
- How would you create an index on a live production table?

**Notes:** `29-indexing-strategies.md`

**Practice:** `29-indexing-strategies-practice.sql`