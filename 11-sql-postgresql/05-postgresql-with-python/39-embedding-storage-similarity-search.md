# 39. Embedding Storage and Similarity Search

**Module 05 — PostgreSQL with Python**

## 1. What is Embedding Storage?

Embedding storage is the process of generating numerical representations of data and storing them in a vector database for future retrieval.

**AI engineering use cases**

- Semantic search.
- RAG pipelines.
- Long-term AI memory.
- Document retrieval.
- Recommendation systems.
- Duplicate content detection.

## 2. Embedding Models

Embedding models convert text into numerical vectors representing semantic information.

We will use **Sentence Transformers** with the `all-MiniLM-L6-v2` model.

| Property | Value |
|---|---|
| Model | all-MiniLM-L6-v2 |
| Dimensions | 384 |
| Default maximum input | 256 word pieces |
| API key | Not required |
| Execution | Local |
| Primary use | Semantic similarity |

The model converts sentences and short paragraphs into 384-dimensional embeddings. [Hugging Face](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2?utm_source=chatgpt.com)

## 3. Installation

```python
%pip install sentence-transformers pgvector numpy "psycopg[binary]" python-dotenv
```

## 4. Load Embedding Model

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer(
    "sentence-transformers/all-MiniLM-L6-v2"
)
```

The first execution downloads the model.

## 5. Generate Embeddings

```python
text = "Python is used in artificial intelligence."

embedding = model.encode(
    text,
    normalize_embeddings=True
)

print(embedding.shape)
print(embedding[:5])
```

Expected shape:

```text
(384,)
```

### Generate Multiple Embeddings

```python
documents = [
    "Python is a programming language.",
    "Machine learning learns patterns from data.",
    "PostgreSQL is a relational database.",
    "Football is a popular outdoor sport.",
    "Neural networks are used in deep learning."
]

embeddings = model.encode(
    documents,
    normalize_embeddings=True
)

print(embeddings.shape)
```

Output:

```text
(5, 384)
```

## 6. Calculate Similarity Using Python

```python
from sentence_transformers import util

text1 = "I love programming."
text2 = "I enjoy writing code."

e1 = model.encode(text1)
e2 = model.encode(text2)

score = util.cos_sim(e1, e2)

print(score.item())
```

Higher cosine similarity generally indicates stronger semantic similarity.

## 7. Create PostgreSQL Embedding Table

Run in pgAdmin.

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

```sql
CREATE TABLE document_embeddings (
    id BIGSERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    embedding VECTOR(384) NOT NULL,
    model_name TEXT NOT NULL,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Important:** Topic 38 used `VECTOR(3)` for demonstration. This embedding model requires `VECTOR(384)`.

## 8. Python Database Integration

Reuse `get_connection()` from Topic 35.

```python
from pgvector.psycopg import register_vector
from psycopg.types.json import Jsonb
from psycopg.rows import dict_row

MODEL_NAME = "sentence-transformers/all-MiniLM-L6-v2"
```

## 9. Store Real Embeddings

```python
def store_document(content, metadata=None):

    embedding = model.encode(
        content,
        normalize_embeddings=True
    )

    with get_connection() as conn:
        register_vector(conn)

        with conn.cursor() as cur:

            cur.execute("""
                INSERT INTO document_embeddings
                (content, embedding, model_name, metadata)
                VALUES (%s, %s, %s, %s)
                RETURNING id
            """, (
                content,
                embedding,
                MODEL_NAME,
                Jsonb(metadata or {})
            ))

            return cur.fetchone()[0]
```

### Insert Documents

```python
store_document(
    "Python is widely used in AI development.",
    {"category": "Programming"}
)

store_document(
    "PostgreSQL stores structured relational data.",
    {"category": "Database"}
)

store_document(
    "Deep learning uses artificial neural networks.",
    {"category": "AI"}
)

store_document(
    "Cricket is played between two teams.",
    {"category": "Sports"}
)
```

## 10. Bulk Embedding Storage

Generate embeddings in batches for better throughput.

```python
def store_documents(documents):

    vectors = model.encode(
        documents,
        batch_size=32,
        normalize_embeddings=True
    )

    records = [
        (text, vector, MODEL_NAME)
        for text, vector in zip(documents, vectors)
    ]

    with get_connection() as conn:
        register_vector(conn)

        with conn.cursor() as cur:

            cur.executemany("""
                INSERT INTO document_embeddings
                (content, embedding, model_name)
                VALUES (%s, %s, %s)
            """, records)
```

```python
store_documents(documents)
```

Rerunning these insertion cells creates duplicate records. Implement deduplication in your practice exercise.

## 11. Semantic Similarity Search

```python
def semantic_search(query, top_k=3):

    query_embedding = model.encode(
        query,
        normalize_embeddings=True
    )

    with get_connection() as conn:
        register_vector(conn)

        with conn.cursor(row_factory=dict_row) as cur:

            cur.execute("""
                SELECT
                    id,
                    content,
                    metadata,
                    1 - (embedding <=> %s) AS similarity
                FROM document_embeddings
                WHERE model_name = %s
                ORDER BY embedding <=> %s
                LIMIT %s
            """, (
                query_embedding,
                MODEL_NAME,
                query_embedding,
                top_k
            ))

            return cur.fetchall()
```

### Test Search

```python
results = semantic_search(
    "Which language is useful for AI?"
)

for result in results:
    print(result["content"])
    print(round(result["similarity"], 4))
```

The search should favour documents discussing Python and AI development. Actual rankings depend on the generated embeddings.

## 12. Similarity Threshold

A similarity threshold filters out weak matches.

```python
def filtered_search(query, threshold=0.5, top_k=5):

    results = semantic_search(query, top_k)

    return [
        result for result in results
        if result["similarity"] >= threshold
    ]
```

```python
filtered_search("Artificial intelligence")
```

There is no universal best threshold. Select it using evaluation queries from your application.

## 13. Metadata Filtering

Retrieve relevant documents from a specific category.

```python
def category_search(query, category, top_k=3):

    vector = model.encode(
        query,
        normalize_embeddings=True
    )

    with get_connection() as conn:
        register_vector(conn)

        with conn.cursor(row_factory=dict_row) as cur:

            cur.execute("""
                SELECT
                    content,
                    1 - (embedding <=> %s) AS similarity
                FROM document_embeddings
                WHERE metadata->>'category' = %s
                  AND model_name = %s
                ORDER BY embedding <=> %s
                LIMIT %s
            """, (
                vector,
                category,
                MODEL_NAME,
                vector,
                top_k
            ))

            return cur.fetchall()
```

```python
category_search(
    "How do neural networks work?",
    "AI"
)
```

## 14. Vector Indexing

Create an HNSW index for faster approximate similarity search on larger datasets.

```sql
CREATE INDEX idx_document_embedding_hnsw
ON document_embeddings
USING hnsw (embedding vector_cosine_ops);
```

Create a metadata index for category filtering.

```sql
CREATE INDEX idx_document_category
ON document_embeddings ((metadata->>'category'));
```

| Method | Advantage | Limitation |
|---|---|---|
| Exact search | Perfect nearest-neighbour recall | Slower on large datasets |
| HNSW | Fast retrieval and good recall | Higher memory usage |
| IVFFlat | Lower index memory requirements | Requires tuning and representative data |

## 15. Document Chunking

Large documents should be divided into smaller chunks before generating embeddings.

A basic word-based chunking function:

```python
def chunk_text(text, chunk_size=100, overlap=20):

    if not 0 <= overlap < chunk_size:
        raise ValueError("Invalid overlap")

    words = text.split()
    chunks = []

    for i in range(0, len(words), chunk_size - overlap):

        chunk = words[i:i + chunk_size]
        chunks.append(" ".join(chunk))

        if i + chunk_size >= len(words):
            break

    return chunks
```

```python
chunks = chunk_text(
    "Your long document content goes here."
)

store_documents(chunks)
```

| Parameter | Meaning |
|---|---|
| Chunk size | Maximum words per chunk in this example |
| Overlap | Shared words between consecutive chunks |
| Chunk ID | Identifier of an individual chunk |
| Source ID | Identifier of the original document |

For production applications, use tokenizer-aware chunking to prevent input truncation.

## 16. Retrieve Context for RAG

```python
def retrieve_context(question, top_k=3):

    results = semantic_search(question, top_k)

    context = "\n\n".join(
        result["content"]
        for result in results
    )

    return context
```

```python
question = "What is deep learning?"

context = retrieve_context(question)

print(context)
```

The retrieved context can later be supplied to an LLM for answer generation.

## 17. Evaluate Retrieval Quality

| Metric | Purpose |
|---|---|
| Precision@K | Fraction of retrieved documents that are relevant |
| Recall@K | Fraction of relevant documents successfully retrieved |
| MRR | Measures the rank of the first relevant result |
| Hit Rate@K | Fraction of queries with at least one relevant result |
| Latency | Time required to retrieve results |

### Measure Search Latency

```python
from time import perf_counter

start = perf_counter()

results = semantic_search("Machine learning")

elapsed = perf_counter() - start

print(f"Latency: {elapsed * 1000:.2f} ms")
```

This measures end-to-end retrieval time, including embedding generation and database access.

## 18. Production Best Practices

- Generate embeddings in batches.
- Store embedding model names and versions.
- Maintain consistent vector dimensions.
- Prevent duplicate document ingestion.
- Store source IDs and chunk IDs.
- Regenerate embeddings when content changes.
- Enforce document access permissions.
- Evaluate retrieval quality before deployment.
- Monitor retrieval latency.
- Tune Top-K and similarity thresholds using real queries.

## 19. Practice Problems

### Easy

1. Load a Sentence Transformer model.
2. Generate embeddings for ten sentences.
3. Check embedding dimensions.
4. Calculate cosine similarity between two sentences.
5. Store embeddings in PostgreSQL.
6. Retrieve the three nearest documents.

### Intermediate

7. Generate and store 100 document embeddings.
8. Implement metadata-based filtering.
9. Implement similarity threshold filtering.
10. Create a document chunking function.
11. Update embeddings when document content changes.
12. Prevent duplicate embedding storage.
13. Compare keyword search and semantic search.

### Advanced

14. Generate embeddings for 10,000 document chunks.
15. Compare exact search and HNSW performance.
16. Implement user-specific document retrieval.
17. Calculate Precision@5 and Recall@5.
18. Compare different chunk sizes and overlaps.
19. Build a reusable `VectorStore` Python class.
20. Implement document retrieval with source references.

## 20. Mini Project — Semantic Document Retrieval System

Build a semantic search engine capable of retrieving relevant information from text documents.

### Required Functions

```python
load_documents()
chunk_documents()
generate_embeddings()
store_embeddings()
semantic_search()
filter_by_metadata()
update_document()
delete_document()
retrieve_context()
evaluate_retrieval()
```

### Technology Stack

- Python
- PostgreSQL
- pgvector
- Psycopg
- Sentence Transformers
- NumPy

**Project outcome:** A working retrieval component that can later be integrated into a production RAG application.

## 21. Interview Questions

- How are text embeddings generated?
- Why do embedding dimensions matter?
- What is embedding normalization?
- What is semantic similarity search?
- Why is document chunking necessary?
- How do you determine the optimal chunk size?
- What is the purpose of a similarity threshold?
- What happens when you change embedding models?
- How do you prevent duplicate embeddings?
- How do you evaluate retrieval quality?
- How would you optimize similarity search over millions of documents?

```text
39-embedding-storage-similarity-search/
├── README.md
├── schema.sql
├── 01-embedding-generation.ipynb
├── 02-embedding-storage.ipynb
├── 03-semantic-search.ipynb
├── 04-chunking-and-filtering.ipynb
├── 05-retrieval-evaluation.ipynb
├── 06-practice-problems.ipynb
├── 07-semantic-search-project.ipynb
├── .env.example
├── .gitignore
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