# 30. Query Optimization and EXPLAIN ANALYZE

**Module 04 — Production Database Engineering**

## 1. What is Query Optimization?

Query optimization is the process of improving SQL query performance while reducing execution time, CPU usage, memory usage and disk operations.

**AI engineering use cases**

- Faster chat history retrieval.
- Low-latency AI APIs.
- Efficient document retrieval.
- Faster analytics on millions of records.

Use the `ai_requests` table containing 1 million records from Topic 29.

## 2. EXPLAIN

Displays the execution plan PostgreSQL intends to use without executing the query.

```sql
EXPLAIN
SELECT *
FROM ai_requests
WHERE user_id = 101;
```

Example output:

```text
Index Scan using idx_user_id on ai_requests
(cost=0.42..402.15 rows=100 width=80)
```

| Property | Meaning |
|---|---|
| cost | Estimated execution cost in planner units |
| rows | Estimated output rows |
| width | Estimated average row size in bytes |

## 3. EXPLAIN ANALYZE

Executes the query and displays actual performance statistics.

```sql
EXPLAIN ANALYZE
SELECT *
FROM ai_requests
WHERE user_id = 101;
```

Example output:

```text
Index Scan using idx_user_id on ai_requests
(cost=0.42..402.15 rows=100 width=80)
(actual time=0.025..0.580 rows=95 loops=1)

Planning Time: 0.150 ms
Execution Time: 0.620 ms
```

| Property | Meaning |
|---|---|
| actual time | Actual time to first and last row, in milliseconds |
| rows | Actual rows returned per loop |
| loops | Number of executions |
| Planning Time | Time spent preparing the execution plan |
| Execution Time | Time spent executing the query |

**Important:** `EXPLAIN ANALYZE` actually executes INSERT, UPDATE and DELETE statements.

## 4. EXPLAIN ANALYZE with BUFFERS

Shows how PostgreSQL accesses data pages.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM ai_requests
WHERE user_id = 101;
```

| Metric | Meaning |
|---|---|
| Shared Hit | Pages found in PostgreSQL's buffer cache |
| Shared Read | Pages loaded into the buffer cache |
| Shared Dirtied | Pages modified |
| Shared Written | Pages written by the backend |

A shared read may still be served by the operating system's cache.

## 5. Scan Types

| Scan Type | Description |
|---|---|
| Sequential Scan | Scans the table |
| Index Scan | Uses an index to locate matching rows |
| Index Only Scan | Can retrieve required data from the index |
| Bitmap Index Scan | Collects matching row locations |
| Bitmap Heap Scan | Retrieves rows using the bitmap |
| Parallel Seq Scan | Multiple workers scan the table |

A sequential scan can be faster when a query returns a large percentage of a table.

## 6. JOIN Algorithms

PostgreSQL automatically selects a JOIN algorithm.

| Algorithm | Best suited for |
|---|---|
| Nested Loop | Small outer datasets with efficient inner lookups |
| Hash Join | Equality joins on larger datasets |
| Merge Join | Joining suitably sorted datasets |

```sql
EXPLAIN ANALYZE
SELECT u.email, r.tokens
FROM ai_users u
JOIN ai_requests r
ON u.id = r.user_id;
```

## 7. Query Optimization Techniques

### 7.1 Avoid Unnecessary Columns

Less efficient:

```sql
SELECT *
FROM ai_requests;
```

Better when only these columns are required:

```sql
SELECT user_id, tokens
FROM ai_requests;
```

### 7.2 Use Appropriate Indexes

```sql
CREATE INDEX IF NOT EXISTS idx_user_created
ON ai_requests(user_id, created_at DESC);
```

```sql
SELECT *
FROM ai_requests
WHERE user_id = 101
ORDER BY created_at DESC
LIMIT 10;
```

### 7.3 Avoid Functions on Indexed Columns

Less efficient with a normal timestamp index:

```sql
SELECT *
FROM ai_requests
WHERE DATE(created_at) = CURRENT_DATE;
```

Optimized:

```sql
SELECT *
FROM ai_requests
WHERE created_at >= CURRENT_DATE
AND created_at < CURRENT_DATE + INTERVAL '1 day';
```

### 7.4 Use EXISTS for Existence Checks

Less efficient:

```sql
SELECT COUNT(*) > 0
FROM ai_requests
WHERE user_id = 101;
```

Optimized:

```sql
SELECT EXISTS (
    SELECT 1
    FROM ai_requests
    WHERE user_id = 101
);
```

`EXISTS` can stop after finding the first matching record.

### 7.5 Use Keyset Pagination

Offset pagination:

```sql
SELECT *
FROM ai_requests
ORDER BY id
LIMIT 20 OFFSET 500000;
```

Keyset pagination:

```sql
SELECT *
FROM ai_requests
WHERE id > 500000
ORDER BY id
LIMIT 20;
```

Use the last received ID as the cursor.

**AI use case:** Loading older messages in a chatbot.

### 7.6 Avoid Unnecessary DISTINCT

```sql
SELECT DISTINCT id
FROM ai_requests;
```

Since `id` is already a primary key, use:

```sql
SELECT id
FROM ai_requests;
```

## 8. ANALYZE and VACUUM

### ANALYZE

Updates database statistics used by the query planner.

```sql
ANALYZE ai_requests;
```

### VACUUM

Reclaims space from dead row versions for reuse.

```sql
VACUUM ai_requests;
```

### VACUUM ANALYZE

Performs both operations.

```sql
VACUUM ANALYZE ai_requests;
```

PostgreSQL normally performs routine maintenance through autovacuum. Run manual VACUUM outside an explicit transaction.

## 9. Covering Index

A covering index stores additional columns required by a query using `INCLUDE`.

```sql
CREATE INDEX idx_user_covering
ON ai_requests(user_id)
INCLUDE (model_name, tokens);
```

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT model_name, tokens
FROM ai_requests
WHERE user_id = 101;
```

This can enable an Index Only Scan and reduce table access.

## 10. Practical — Performance Comparison

### Query 1 — Offset Pagination

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM ai_requests
ORDER BY id
LIMIT 20 OFFSET 900000;
```

### Query 2 — Keyset Pagination

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM ai_requests
WHERE id > 900000
ORDER BY id
LIMIT 20;
```

Record your actual results.

| Metric | Offset | Keyset |
|---|---|---|
| Planning time | | |
| Execution time | | |
| Shared hits | | |
| Shared reads | | |
| Scan type | | |

Run each query multiple times for a more reliable comparison.

## 11. Production Optimization Checklist

- Identify slow queries.
- Run `EXPLAIN (ANALYZE, BUFFERS)`.
- Compare estimated and actual rows.
- Check expensive scans, joins and sorting.
- Check index availability.
- Update outdated statistics.
- Optimize the query.
- Measure performance again.
- Verify that results remain correct.

## 12. Practice Problems

### Easy

1. Execute `EXPLAIN` on a SELECT query.
2. Find the execution time of a query.
3. Identify a sequential scan.
4. Check shared buffer hits.
5. Update table statistics.

### Intermediate

6. Compare `COUNT(*)` and `EXISTS`.
7. Compare offset and keyset pagination.
8. Compare `SELECT *` with selected columns.
9. Optimize a date-filtering query.
10. Create and test a covering index.

### Advanced

11. Optimize a query fetching the latest 50 AI requests of a user.
12. Compare estimated rows against actual rows.
13. Analyze the execution plan of a three-table JOIN.
14. Optimize a query calculating daily token consumption.
15. Benchmark five queries before and after optimization and document their percentage improvement.

## 13. Interview Questions

- What is the difference between EXPLAIN and EXPLAIN ANALYZE?
- What is a query execution plan?
- What is the difference between cost and execution time?
- Why does PostgreSQL ignore an index?
- What is an Index Only Scan?
- What is the difference between VACUUM and ANALYZE?
- What are the three main JOIN algorithms?
- Why is keyset pagination faster for deep pages?
- How would you debug a slow production SQL query?

**Notes:** `30-query-optimization-explain-analyze.md`

**Practice:** `30-query-optimization-practice.sql`

**Benchmark:** `30-performance-comparison.md`
