# 40. HNSW and IVFFlat Indexes

**Module 05 — PostgreSQL with Python**

## 1. Why Vector Indexing?

Without a vector index, PostgreSQL compares the query embedding against every stored embedding.

This becomes expensive when storing millions of vectors.

Vector indexes accelerate similarity search by reducing the number of comparisons.

**AI engineering use cases**

- Production RAG applications.
- Semantic search engines.
- AI agent memory.
- Recommendation systems.
- Large-scale document retrieval.

## 2. Exact vs Approximate Nearest Neighbour Search

| Feature | Exact Search | Approximate Search (ANN) |
|---|---|---|
| Search method | Compare every vector | Search selected candidates |
| Speed | Slower at scale | Generally faster |
| Nearest-neighbour recall | 100% | May be below 100% |
| Index required | No | Yes |
| Suitable for | Small datasets | Large datasets |

pgvector supports two main approximate vector indexes:

- HNSW
- IVFFlat

## 3. HNSW Index

**HNSW — Hierarchical Navigable Small World**

HNSW creates a multilayer graph where similar vectors are connected.

Search starts at upper layers and progressively moves towards closer vectors at lower layers.

### Advantages

- Fast similarity search.
- High recall.
- No initial training required.
- Supports continuous data insertion.

### Disadvantages

- Higher memory consumption.
- Slower index creation.
- Additional insertion overhead.

## 4. Create HNSW Index

Use the `document_embeddings` table from Topic 39.

```sql
CREATE INDEX IF NOT EXISTS idx_document_embedding_hnsw
ON document_embeddings
USING hnsw (embedding vector_cosine_ops)
WITH (
    m = 16,
    ef_construction = 64
);
```

### HNSW Parameters

| Parameter | Purpose |
|---|---|
| `m` | Controls graph connectivity |
| `ef_construction` | Candidate list size during index construction |
| `ef_search` | Candidate list size during retrieval |

### Parameter Tuning

| Increase Parameter | Benefit | Trade-off |
|---|---|---|
| `m` | Potentially better recall | Higher memory usage |
| `ef_construction` | Better graph quality | Slower index building |
| `ef_search` | Better retrieval recall | Higher search latency |

## 5. HNSW Search Configuration

```sql
SET hnsw.ef_search = 100;
```

Check current value:

```sql
SHOW hnsw.ef_search;
```

For a single transaction:

```sql
BEGIN;

SET LOCAL hnsw.ef_search = 100;

-- Execute similarity search here

COMMIT;
```

Higher `ef_search` generally improves recall at the cost of search speed.

## 6. IVFFlat Index

**IVFFlat — Inverted File Flat**

IVFFlat divides embeddings into groups called lists.

During similarity search, PostgreSQL identifies the closest lists and searches vectors inside those lists.

### Advantages

- Faster index construction.
- Lower memory consumption.
- Suitable for large, relatively stable datasets.

### Disadvantages

- Requires representative data before index creation.
- Requires parameter tuning.
- Generally lower recall than HNSW at comparable query speeds.

## 7. Create IVFFlat Index

Example configuration for approximately 100,000 embeddings:

```sql
CREATE INDEX idx_document_embedding_ivfflat
ON document_embeddings
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);
```

### IVFFlat Parameters

| Parameter | Purpose |
|---|---|
| `lists` | Number of vector clusters |
| `probes` | Number of clusters searched |

```sql
SET ivfflat.probes = 10;
```

```sql
SHOW ivfflat.probes;
```

### Recommended Starting Values

| Dataset Size | Lists | Probes |
|---|---:|---:|
| 10,000 | 10 | 3 |
| 100,000 | 100 | 10 |
| 1,000,000 | 1,000 | 32 |
| 10,000,000 | 3,162 | 56 |

General starting formulas:

- Up to 1 million rows → `lists = rows / 1000`
- Above 1 million rows → `lists = √rows`
- `probes = √lists`

These are starting points for benchmarking, not guaranteed optimal values. [GitHub](https://github.com/pgvector/pgvector?utm_source=chatgpt.com)

## 8. HNSW vs IVFFlat

| Feature | HNSW | IVFFlat |
|---|---|---|
| Algorithm | Multilayer graph | Vector clustering |
| Search speed | Generally faster | Generally slower |
| Recall | Generally higher | Depends heavily on probes |
| Memory usage | Higher | Lower |
| Index creation | Slower | Faster |
| Training required | No | Yes |
| Empty table indexing | Supported | Ineffective without representative data |
| Main tuning parameter | `ef_search` | `probes` |
| Dynamic datasets | Suitable | May require rebuilding |

HNSW is a good starting choice for latency-sensitive RAG applications. IVFFlat is worth testing when memory or index construction time is a constraint.

## 9. Distance Operator Classes

| Distance | Operator | Index Operator Class |
|---|---|---|
| Cosine | `<=>` | `vector_cosine_ops` |
| Euclidean | `<->` | `vector_l2_ops` |
| Inner product | `<#>` | `vector_ip_ops` |
| Manhattan | `<+>` | `vector_l1_ops` (HNSW) |

The distance operator in your query must match the index operator class.

## 10. Practical — Generate 10,000 Embeddings

Use a separate practice table for benchmarking.

```sql
CREATE TABLE vector_benchmark (
    id BIGSERIAL PRIMARY KEY,
    embedding VECTOR(384) NOT NULL
);
```

### Generate Sample Vectors Using Python

```python
import numpy as np

from pgvector.psycopg import register_vector

rng = np.random.default_rng(42)

vectors = rng.random(
    (10000, 384),
    dtype=np.float32
)
```

### Insert Vectors

Reuse `get_connection()` from Topic 35.

```python
with get_connection() as conn:

    register_vector(conn)

    with conn.cursor() as cur:

        cur.executemany(
            """
            INSERT INTO vector_benchmark (embedding)
            VALUES (%s)
            """,
            [(v,) for v in vectors]
        )
```

Random vectors are useful for learning benchmark mechanics. Use real embeddings for production performance evaluation.

## 11. Measure Search Performance

```python
from time import perf_counter

query_vector = rng.random(384, dtype=np.float32)
```

```python
def benchmark_search(vector, k=10):

    with get_connection() as conn:
        register_vector(conn)

        with conn.cursor() as cur:

            start = perf_counter()

            cur.execute("""
                SELECT id
                FROM vector_benchmark
                ORDER BY embedding <=> %s
                LIMIT %s
            """, (vector, k))

            results = cur.fetchall()

            elapsed = (perf_counter() - start) * 1000

            return [row[0] for row in results], elapsed
```

### Step 1 — Exact Search

Before creating any vector index:

```python
exact_ids, exact_time = benchmark_search(query_vector)

print("Exact Search:", exact_time, "ms")
```

### Step 2 — HNSW Search

Execute in pgAdmin:

```sql
CREATE INDEX benchmark_hnsw
ON vector_benchmark
USING hnsw (embedding vector_cosine_ops);

ANALYZE vector_benchmark;
```

```python
hnsw_ids, hnsw_time = benchmark_search(query_vector)

print("HNSW:", hnsw_time, "ms")
```

### Step 3 — IVFFlat Search

Remove only the practice HNSW index to isolate the comparison.

```sql
DROP INDEX benchmark_hnsw;

CREATE INDEX benchmark_ivfflat
ON vector_benchmark
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 10);

ANALYZE vector_benchmark;
```

```python
ivf_ids, ivf_time = benchmark_search(query_vector)

print("IVFFlat:", ivf_time, "ms")
```

Verify actual index usage with `EXPLAIN ANALYZE`. Run multiple queries for reliable measurements.

## 12. Calculate Recall@K

Recall measures how many true nearest neighbours an approximate search successfully retrieves.

\[
Recall@K =
\frac{|ExactResults \cap ApproximateResults|}{K}
\]

```python
def recall_at_k(exact, approximate):

    return len(
        set(exact) & set(approximate)
    ) / len(exact)
```

```python
print("HNSW Recall:", recall_at_k(exact_ids, hnsw_ids))

print("IVFFlat Recall:", recall_at_k(exact_ids, ivf_ids))
```

Example:

```text
Exact search results = 10
Correct approximate results = 9
Recall@10 = 0.90
```

This measures agreement with exact vector search, not whether documents answer the user's question correctly.

## 13. Check Index Size

```sql
SELECT
    indexrelname,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
WHERE relname = 'vector_benchmark';
```

Run this after creating each index.

## 14. Performance Comparison Report

Record your actual benchmark results.

| Metric | Exact | HNSW | IVFFlat |
|---|---|---|---|
| Dataset size | 10,000 | 10,000 | 10,000 |
| Dimensions | 384 | 384 | 384 |
| Search latency | | | |
| Recall@10 | 100% | | |
| Index size | N/A | | |
| Index build time | N/A | | |

## 15. Production Best Practices

- Start with exact search as a baseline.
- Use representative embeddings for benchmarking.
- Match distance operators with index types.
- Build IVFFlat after loading representative data.
- Monitor recall, latency and memory consumption.
- Test metadata filtering with approximate indexes.
- Measure p50, p95 and p99 latency.
- Avoid maintaining unnecessary vector indexes.
- Tune parameters using actual application queries.

## 16. Practice Problems

### Easy

1. Create an HNSW index.
2. Create an IVFFlat index.
3. Check vector index storage.
4. Display the current `ef_search` value.
5. Display the current `probes` value.

### Intermediate

6. Generate 50,000 random embeddings.
7. Compare exact search and approximate search.
8. Test HNSW with `ef_search` values of 20, 50 and 100.
9. Test IVFFlat with different probe values.
10. Calculate Recall@5 and Recall@10.
11. Verify index usage using `EXPLAIN ANALYZE`.

### Advanced

12. Benchmark 100,000 real document embeddings.
13. Compare index construction time.
14. Measure p50, p95 and p99 retrieval latency.
15. Evaluate metadata filtering with approximate indexes.
16. Plot recall versus query latency using Matplotlib.
17. Find the best configuration achieving at least 95% Recall@10.
18. Design a vector retrieval system for one million documents.

## 17. Interview Questions

- What is approximate nearest-neighbour search?
- How does HNSW work?
- How does IVFFlat work?
- What is the difference between HNSW and IVFFlat?
- What are `ef_search` and `ef_construction`?
- What are lists and probes?
- Why does IVFFlat require training data?
- What is the speed-recall trade-off?
- How do you calculate Recall@K?
- Which index would you choose for a production RAG application and why?

```text
40-hnsw-ivfflat-indexes/
├── README.md
├── schema.sql
├── 01-hnsw-index.sql
├── 02-ivfflat-index.sql
├── 03-vector-benchmark.ipynb
├── 04-recall-evaluation.ipynb
├── 05-parameter-tuning.ipynb
├── 06-practice-problems.ipynb
├── benchmark-results.csv
└── requirements.txt
```

**requirements.txt**

```text
psycopg[binary]
pgvector
numpy
pandas
matplotlib
python-dotenv
```