# 41. Hybrid Search and Metadata Filtering

**Module 05 — PostgreSQL with Python**

## 1. What is Hybrid Search?

Hybrid search combines **keyword search and semantic search** to improve document retrieval accuracy.

- **Keyword search:** Finds matching words and technical terms.
- **Semantic search:** Finds semantically similar content using embeddings.
- **Hybrid search:** Combines results from both methods.

### Example

**User query:** `How to fix PostgreSQL error 23505?`

- Keyword search identifies the exact error code `23505`.
- Semantic search identifies documents explaining unique constraint violations.
- Hybrid search retrieves and ranks both types of relevant documents.

## 2. Keyword vs Semantic vs Hybrid Search

| Feature | Keyword | Semantic | Hybrid |
|---|---|---|---|
| Exact keywords | Strong | Variable | Strong |
| Semantic meaning | Limited | Strong | Strong |
| Synonyms | Limited | Strong | Strong |
| Technical identifiers | Strong | Variable | Strong |
| Embeddings required | No | Yes | Yes |
| Implementation complexity | Low | Medium | Higher |

## 3. What is Metadata Filtering?

Metadata filtering restricts search results using structured document attributes.

Example metadata:

```json
{
    "category": "AI",
    "language": "English",
    "department": "Engineering",
    "document_type": "PDF",
    "year": 2026
}
```

**AI engineering use cases**

- User-specific document retrieval.
- Multi-tenant RAG applications.
- Category-based search.
- Date-based filtering.
- Private knowledge bases.

## 4. Database Preparation

Use the `document_embeddings` table from Topic 39.

### Add Full-Text Search Column

```sql
ALTER TABLE document_embeddings
ADD COLUMN search_vector TSVECTOR
GENERATED ALWAYS AS (
    to_tsvector('english', content)
) STORED;
```

### Create Keyword Search Index

```sql
CREATE INDEX idx_documents_fts
ON document_embeddings
USING GIN(search_vector);
```

### Create Vector Index

```sql
CREATE INDEX IF NOT EXISTS idx_document_embedding_hnsw
ON document_embeddings
USING hnsw (embedding vector_cosine_ops);
```

### Create Metadata Index

```sql
CREATE INDEX idx_embedding_metadata
ON document_embeddings
USING GIN(metadata);
```

## 5. Metadata Filtering Using SQL

### Single Filter

```sql
SELECT *
FROM document_embeddings
WHERE metadata @> '{"category":"AI"}';
```

### Multiple Filters

```sql
SELECT *
FROM document_embeddings
WHERE metadata @> '{
    "category":"AI",
    "language":"English"
}';
```

### Numerical Filter

```sql
SELECT *
FROM document_embeddings
WHERE (metadata->>'year')::INT >= 2025;
```

### Search Within Multiple Categories

```sql
SELECT *
FROM document_embeddings
WHERE metadata->>'category'
IN ('AI', 'Programming');
```

## 6. Keyword Search with Metadata Filtering

```sql
SELECT
    id,
    content,
    ts_rank(
        search_vector,
        plainto_tsquery('english', 'deep learning')
    ) AS score
FROM document_embeddings
WHERE search_vector
      @@ plainto_tsquery('english', 'deep learning')
AND metadata @> '{"category":"AI"}'
ORDER BY score DESC
LIMIT 5;
```

## 7. Semantic Search with Metadata Filtering

Reuse `model`, `MODEL_NAME` and `get_connection()` from Topic 39.

```python
from pgvector.psycopg import register_vector
from psycopg.rows import dict_row
from psycopg.types.json import Jsonb
```

```python
def semantic_search(query, filters, k=10):

    vector = model.encode(
        query,
        normalize_embeddings=True
    )

    with get_connection() as conn:
        register_vector(conn)

        with conn.cursor(row_factory=dict_row) as cur:

            cur.execute("""
                SELECT id, content, metadata,
                    1 - (embedding <=> %s) AS score
                FROM document_embeddings
                WHERE metadata @> %s
                AND model_name = %s
                ORDER BY embedding <=> %s
                LIMIT %s
            """, (
                vector,
                Jsonb(filters),
                MODEL_NAME,
                vector,
                k
            ))

            return cur.fetchall()
```

```python
semantic_search(
    "How do neural networks work?",
    {"category": "AI"}
)
```

## 8. Keyword Search Using Python

```python
def keyword_search(query, filters, k=10):

    with get_connection() as conn:
        with conn.cursor(row_factory=dict_row) as cur:

            cur.execute("""
                SELECT id, content, metadata,
                    ts_rank(search_vector, q) AS score
                FROM document_embeddings,
                websearch_to_tsquery('english', %s) AS q
                WHERE search_vector @@ q
                AND metadata @> %s
                AND model_name = %s
                ORDER BY score DESC, id
                LIMIT %s
            """, (
                query,
                Jsonb(filters),
                MODEL_NAME,
                k
            ))

            return cur.fetchall()
```

## 9. Combining Search Results

Two common techniques are used to combine keyword and semantic search results.

| Technique | Description |
|---|---|
| Weighted scoring | Combines normalized relevance scores |
| Reciprocal Rank Fusion (RRF) | Combines document ranking positions |

### Weighted Scoring

\[
Score = \alpha S_{semantic}+(1-\alpha)S_{keyword}
\]

```python
semantic_score = 0.90
keyword_score = 0.70

alpha = 0.6

final_score = (
    alpha * semantic_score +
    (1 - alpha) * keyword_score
)

print(final_score)
```

Output:

```text
0.82
```

The scores must be normalized or calibrated before combining them because PostgreSQL text ranking and cosine similarity use different scales.

## 10. Reciprocal Rank Fusion (RRF)

RRF combines search results using ranking positions instead of raw relevance scores.

It is a useful starting point for hybrid retrieval systems. [GitHub](https://github.com/pgvector/pgvector?utm_source=chatgpt.com)

### Formula

\[
RRF(d)=\sum_{i}\frac{1}{k+rank_i(d)}
\]

Where:

- `d` = document.
- `k` = smoothing constant, commonly 60.
- `rank` = position in each search result.

### Example

| Document | Keyword Rank | Semantic Rank | RRF Score |
|---|---:|---:|---:|
| A | 1 | 3 | 0.03227 |
| B | 2 | 1 | 0.03252 |
| C | 3 | 2 | 0.03200 |

Final ranking: B, A, C.

## 11. Implement RRF Using Python

```python
def reciprocal_rank_fusion(result_lists, k=60):

    scores = {}
    documents = {}

    for results in result_lists:

        for rank, doc in enumerate(results, start=1):

            doc_id = doc["id"]

            scores[doc_id] = (
                scores.get(doc_id, 0)
                + 1 / (k + rank)
            )

            documents[doc_id] = {
                "id": doc_id,
                "content": doc["content"],
                "metadata": doc["metadata"]
            }

    ranked_ids = sorted(
        scores,
        key=scores.get,
        reverse=True
    )

    return [
        {
            **documents[doc_id],
            "rrf_score": scores[doc_id]
        }
        for doc_id in ranked_ids
    ]
```

## 12. Complete Hybrid Search Function

```python
def hybrid_search(query, filters=None, top_k=5):

    filters = filters or {}

    keyword_results = keyword_search(
        query, filters, k=20
    )

    semantic_results = semantic_search(
        query, filters, k=20
    )

    combined_results = reciprocal_rank_fusion([
        keyword_results,
        semantic_results
    ])

    return combined_results[:top_k]
```

### Test Hybrid Search

```python
results = hybrid_search(
    query="Deep learning and neural networks",
    filters={"category": "AI"},
    top_k=3
)

for result in results:
    print(result["content"])
    print(result["rrf_score"])
```

### Verify Metadata Filtering

```python
assert results

assert all(
    doc["metadata"]["category"] == "AI"
    for doc in results
)
```

## 13. Hybrid Search for RAG

```python
def retrieve_context(question, filters=None):

    results = hybrid_search(
        question,
        filters,
        top_k=5
    )

    return "\n\n".join(
        f"[Document {doc['id']}] {doc['content']}"
        for doc in results
    )
```

```python
context = retrieve_context(
    "Explain deep learning",
    {"category": "AI"}
)

print(context)
```

This context can be passed to an LLM with document references.

## 14. Production Best Practices

- Apply metadata filters to both retrieval methods.
- Enforce user authorization independently of optional search filters.
- Use GIN indexes for full-text and JSONB searches.
- Use HNSW or IVFFlat for vector retrieval.
- Retrieve more candidates before final ranking.
- Remove duplicate documents.
- Evaluate retrieval quality using real questions.
- Monitor search latency.
- Test approximate vector search with restrictive filters, because fewer than K results may be returned.
- Never treat an RRF score as a probability.

## 15. Practice Problems

### Easy

1. Insert ten documents with different categories.
2. Filter documents by category.
3. Filter documents by language.
4. Filter documents using multiple metadata fields.
5. Perform keyword search with metadata filtering.

### Intermediate

6. Implement semantic search with category filtering.
7. Create GIN and HNSW indexes.
8. Implement weighted scoring with normalized scores.
9. Implement Reciprocal Rank Fusion.
10. Retrieve the top five hybrid search results.
11. Remove duplicate documents from combined results.
12. Verify that excluded categories never appear.

### Advanced

13. Compare keyword, semantic and hybrid search performance.
14. Calculate Precision@5 for all three methods.
15. Implement user-specific knowledge base retrieval.
16. Implement date-range metadata filtering.
17. Evaluate different RRF smoothing constants.
18. Measure hybrid search p95 latency.
19. Implement parallel keyword and semantic retrieval.
20. Build a hybrid retrieval pipeline with source citations.

## 16. Mini Project — Hybrid RAG Retrieval Engine

Build a document retrieval system supporting:

- Document ingestion.
- Text chunking.
- Embedding generation.
- PostgreSQL vector storage.
- Full-text search.
- Semantic search.
- Metadata filtering.
- Reciprocal Rank Fusion.
- Top-K retrieval.
- Retrieval evaluation.

### Required Functions

```python
ingest_document()
generate_embeddings()
store_document()
keyword_search()
semantic_search()
reciprocal_rank_fusion()
hybrid_search()
retrieve_context()
evaluate_retrieval()
```

## 17. Interview Questions

- What is hybrid search?
- Why is vector search alone sometimes insufficient?
- What is metadata filtering?
- What is Reciprocal Rank Fusion?
- Why should raw keyword and vector scores not be directly added?
- What is the difference between weighted scoring and RRF?
- How does metadata filtering affect HNSW retrieval?
- How would you prevent unauthorized document retrieval?
- How do you evaluate hybrid search quality?
- How would you optimize hybrid search latency?

```text
41-hybrid-search-metadata-filtering/
├── README.md
├── schema.sql
├── 01-metadata-filtering.sql
├── 02-keyword-search.ipynb
├── 03-semantic-search.ipynb
├── 04-reciprocal-rank-fusion.ipynb
├── 05-hybrid-search.ipynb
├── 06-practice-problems.ipynb
├── 07-hybrid-retrieval-project.ipynb
└── requirements.txt
```

**requirements.txt**

```text
sentence-transformers
psycopg[binary]
pgvector
numpy
python-dotenv
```