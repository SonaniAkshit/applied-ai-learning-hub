# 31. Database Partitioning and Sharding

**Module 04 — Production Database Engineering**

## 1. What is Partitioning?

Partitioning divides a large table into smaller physical tables called partitions while maintaining a single logical table.

**Advantages**

- Faster queries when irrelevant partitions can be skipped.
- Easier data maintenance.
- Efficient historical data removal.
- Smaller individual indexes.

## 2. Types of Partitioning

| Type | Based On | Example |
|---|---|---|
| Range | Value ranges | Monthly AI logs |
| List | Specific values | Model names, countries |
| Hash | Hash calculation | User IDs |

## 3. Range Partitioning

Divides data based on ranges of values.

### Create Parent Table

```sql
CREATE TABLE ai_logs (
    id BIGSERIAL,
    user_id INT,
    model_name VARCHAR(50),
    tokens INT,
    created_at DATE NOT NULL,
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);
```

### Create Monthly Partitions

```sql
CREATE TABLE ai_logs_jan
PARTITION OF ai_logs
FOR VALUES FROM ('2026-01-01')
TO ('2026-02-01');

CREATE TABLE ai_logs_feb
PARTITION OF ai_logs
FOR VALUES FROM ('2026-02-01')
TO ('2026-03-01');
```

The lower boundary is inclusive and the upper boundary is exclusive.

### Insert Records

```sql
INSERT INTO ai_logs
(user_id, model_name, tokens, created_at)
VALUES
(1, 'GPT', 1200, '2026-01-10'),
(2, 'Gemini', 800, '2026-02-15'),
(3, 'GPT', 1500, '2026-01-20');
```

PostgreSQL automatically routes records to their matching partitions.

### Check Partition Distribution

```sql
SELECT tableoid::regclass AS partition_name, *
FROM ai_logs;
```

| Partition | Records |
|---|---:|
| ai_logs_jan | 2 |
| ai_logs_feb | 1 |

**Important:** A primary key on a partitioned table must include all partition key columns.

## 4. List Partitioning

Divides records based on specific values.

```sql
CREATE TABLE model_requests (
    id BIGSERIAL,
    model_name VARCHAR(50),
    tokens INT
) PARTITION BY LIST(model_name);
```

```sql
CREATE TABLE gpt_requests
PARTITION OF model_requests
FOR VALUES IN ('GPT');

CREATE TABLE gemini_requests
PARTITION OF model_requests
FOR VALUES IN ('Gemini');
```

### Default Partition

Stores records that do not match another partition.

```sql
CREATE TABLE other_requests
PARTITION OF model_requests
DEFAULT;
```

```sql
INSERT INTO model_requests(model_name, tokens)
VALUES
('GPT', 1000),
('Gemini', 500),
('Claude', 800);
```

The Claude record goes into `other_requests`.

## 5. Hash Partitioning

Distributes records using a hash calculation on the partition key.

```sql
CREATE TABLE user_history (
    id BIGSERIAL,
    user_id INT,
    message TEXT
) PARTITION BY HASH(user_id);
```

```sql
CREATE TABLE history_p0
PARTITION OF user_history
FOR VALUES WITH (
    MODULUS 2, REMAINDER 0
);

CREATE TABLE history_p1
PARTITION OF user_history
FOR VALUES WITH (
    MODULUS 2, REMAINDER 1
);
```

- `MODULUS` determines the number of buckets in this setup.
- `REMAINDER` identifies the bucket.

PostgreSQL uses the hash of `user_id`, so this is not simply even and odd user IDs.

**AI use case:** Distributing millions of users' chat histories.

## 6. Partition Pruning

Partition pruning allows PostgreSQL to skip partitions that cannot contain matching records.

```sql
EXPLAIN ANALYZE
SELECT *
FROM ai_logs
WHERE created_at >= '2026-01-01'
AND created_at < '2026-02-01';
```

PostgreSQL should scan only `ai_logs_jan`.

Check whether partition pruning is enabled.

```sql
SHOW enable_partition_pruning;
```

Partitioning improves performance most when queries filter using the partition key. [postgresql.org](https://www.postgresql.org/docs/current/ddl-partitioning.html?utm_source=chatgpt.com)

## 7. Managing Partitions

### Create Index

```sql
CREATE INDEX idx_logs_user
ON ai_logs(user_id);
```

PostgreSQL creates corresponding indexes on the partitions.

### View Partitions

```sql
SELECT *
FROM pg_partition_tree('ai_logs');
```

### Detach Partition

```sql
ALTER TABLE ai_logs
DETACH PARTITION ai_logs_jan;
```

The partition becomes an independent table and retains its data.

### Attach Partition

```sql
ALTER TABLE ai_logs
ATTACH PARTITION ai_logs_jan
FOR VALUES FROM ('2026-01-01')
TO ('2026-02-01');
```

### Delete Partition

```sql
DROP TABLE ai_logs_jan;
```

**Warning:** This permanently removes the partition and its records once committed. Skip this command if you need the practice data.

## 8. What is Sharding?

Sharding distributes data horizontally across multiple database servers.

Example distribution:

| Database Server | User IDs |
|---|---|
| Server 1 | 1–100000 |
| Server 2 | 100001–200000 |
| Server 3 | 200001–300000 |

Each server stores a subset of the total data.

### Sharding Strategies

| Strategy | Description |
|---|---|
| Range-based | Distributes records by ranges |
| Hash-based | Distributes records using hashes |
| Geographic | Distributes records by region |
| Directory-based | Uses a lookup table to locate shards |

PostgreSQL sharding can be implemented using application-level routing or distributed PostgreSQL solutions such as Citus.

## 9. Partitioning vs Sharding

| Feature | Partitioning | Sharding |
|---|---|---|
| Location | Typically one database instance | Multiple database instances |
| Main purpose | Data organization and maintenance | Horizontal scaling |
| Implementation | Relatively simple | Complex |
| JOIN operations | Easier | Cross-shard joins can be expensive |
| Transactions | Standard | May require distributed coordination |
| Maintenance | Lower complexity | Higher complexity |

## 10. Horizontal vs Vertical Scaling

| Vertical Scaling | Horizontal Scaling |
|---|---|
| Increase server resources | Add more servers |
| More RAM, CPU and storage | Distribute workload |
| Simpler implementation | More complex implementation |
| Limited by individual hardware | Can scale across machines |

## 11. AI Engineering Use Cases

| Application | Strategy |
|---|---|
| LLM API logs | Range partitioning |
| Monthly token usage | Range partitioning |
| Model-specific analytics | List partitioning |
| User conversation history | Hash partitioning |
| Large multi-tenant AI platform | Tenant-based sharding |
| Global AI applications | Geographic sharding |

**Production rule:** Start with good database design, indexing and query optimization. Introduce partitioning or sharding when measured workload and maintenance requirements justify them.

## 12. Practice Problems

### Easy

1. Create a range-partitioned table for AI requests.
2. Create partitions for January, February and March.
3. Insert 15 records across all partitions.
4. Display the partition name of each record.
5. Create a default partition.

### Intermediate

6. Partition AI requests by model name.
7. Create four hash partitions using `user_id`.
8. Count records in each partition.
9. Verify partition pruning using `EXPLAIN ANALYZE`.
10. Detach and reattach an existing partition.

### Advanced

11. Generate 1 million AI log records across 12 monthly partitions.
12. Compare partitioned and non-partitioned query performance.
13. Design a database that retains only 90 days of AI logs.
14. Design a sharding strategy for 10 million chatbot users.
15. Identify potential problems when one shard receives significantly more traffic than others.

## 13. Interview Questions

- What is database partitioning?
- What is partition pruning?
- What is the difference between partitioning and sharding?
- What happens when no partition matches an inserted record?
- Can indexes and partitioning work together?
- What is a shard key?
- What is a hot shard?
- Why are distributed transactions difficult?
- When should you avoid sharding?
- How would you scale a database containing one billion AI requests?

**Notes:** `31-partitioning-and-sharding.md`

**Practice:** `31-partitioning-sharding-practice.sql`
