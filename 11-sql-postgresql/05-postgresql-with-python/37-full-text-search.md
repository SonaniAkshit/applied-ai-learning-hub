# 37. Full-Text Search in PostgreSQL

**Module 05 — PostgreSQL with Python**

## 1. What is Full-Text Search?

Full-text search (FTS) allows PostgreSQL to efficiently search natural language text using word normalization, keyword matching and relevance ranking.

**AI engineering use cases**

- Searching chatbot conversations.
- Document retrieval.
- Knowledge base search.
- RAG applications.
- Hybrid search systems.
- Searching technical documentation.

## 2. LIKE vs Full-Text Search

| Feature | LIKE / ILIKE | Full-Text Search |
|---|---|---|
| Matching | Character patterns | Normalized words |
| Relevance ranking | No | Yes |
| Stemming | No | Yes, depending on configuration |
| Stop-word removal | No | Yes, depending on configuration |
| Large-scale document search | Limited | Efficient with indexing |
| Index support | B-Tree or trigram, depending on pattern | GIN, GiST |

## 3. Important FTS Components

| Component | Purpose |
|---|---|
| `tsvector` | Searchable representation of a document |
| `tsquery` | Search query representation |
| `to_tsvector()` | Convert text into searchable tokens |
| `to_tsquery()` | Create structured search queries |
| `plainto_tsquery()` | Convert plain text into a query |
| `phraseto_tsquery()` | Search ordered phrases |
| `websearch_to_tsquery()` | Support web-style search syntax |
| `@@` | Match document against query |
| `ts_rank()` | Calculate relevance score |
| `ts_headline()` | Highlight matching words |

## 4. Create Practice Table

```sql
CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

```sql
INSERT INTO documents (title, content)
VALUES
('Machine Learning',
 'Machine learning allows computers to learn from data.'),

('Deep Learning',
 'Deep learning uses neural networks.'),

('Generative AI',
 'Generative AI creates text, images and code.'),

('RAG Architecture',
 'Retrieval augmented generation improves LLM responses.'),

('PostgreSQL',
 'PostgreSQL supports full text search and JSONB.');
```

## 5. to_tsvector()

Converts text into normalized searchable words called **lexemes**.

```sql
SELECT to_tsvector(
    'english',
    'The dogs are running quickly'
);
```

Expected output:

```text
'dog':2 'quick':5 'run':4
```

### Text Processing Concepts

| Concept | Example |
|---|---|
| Tokenization | Splitting sentences into words |
| Stemming | running → run |
| Stop-word removal | Removing the, are, is |
| Normalization | Dogs → dog |

## 6. to_tsquery()

Creates a structured search query.

```sql
SELECT to_tsquery(
    'english',
    'machine & learning'
);
```

### Search Operators

| Operator | Meaning |
|---|---|
| `&` | AND |
| `\|` | OR |
| `!` | NOT |
| `<->` | Followed immediately by |
| `:*` | Prefix matching |

## 7. Basic Full-Text Search

```sql
SELECT *
FROM documents
WHERE to_tsvector('english', content)
@@ to_tsquery('english', 'learning');
```

Expected matching documents:

- Machine Learning
- Deep Learning

### AND Search

```sql
SELECT *
FROM documents
WHERE to_tsvector('english', content)
@@ to_tsquery('english', 'machine & learning');
```

### OR Search

```sql
SELECT *
FROM documents
WHERE to_tsvector('english', content)
@@ to_tsquery('english', 'neural | generation');
```

### NOT Search

```sql
SELECT *
FROM documents
WHERE to_tsvector('english', content)
@@ to_tsquery('english', 'learning & !deep');
```

## 8. Plain Text Search

Automatically combines searchable words using AND.

```sql
SELECT *
FROM documents
WHERE to_tsvector('english', content)
@@ plainto_tsquery('english', 'machine learning');
```

Useful for simple user search inputs.

## 9. Phrase Search

Search words in their specified order and positions.

```sql
SELECT *
FROM documents
WHERE to_tsvector('english', content)
@@ phraseto_tsquery('english', 'neural networks');
```

## 10. Web-Style Search

`websearch_to_tsquery()` supports familiar search syntax such as quoted phrases, OR and negative terms. [postgresql.org](https://www.postgresql.org/docs/current/textsearch-controls.html?utm_source=chatgpt.com)

```sql
SELECT *
FROM documents
WHERE to_tsvector('english', content)
@@ websearch_to_tsquery(
    'english',
    '"machine learning" OR "deep learning"'
);
```

### Example Inputs

| Input | Meaning |
|---|---|
| `machine learning` | Both words |
| `"machine learning"` | Phrase |
| `Python OR SQL` | Either word |
| `learning -deep` | Learning without deep |

## 11. Relevance Ranking

`ts_rank()` calculates how relevant a document is to a search query.

```sql
SELECT
    title,
    ts_rank(
        to_tsvector('english', content),
        plainto_tsquery('english', 'learning')
    ) AS score
FROM documents
WHERE to_tsvector('english', content)
@@ plainto_tsquery('english', 'learning')
ORDER BY score DESC;
```

Higher scores indicate stronger matches according to the ranking function.

| Function | Purpose |
|---|---|
| `ts_rank()` | Frequency-based relevance ranking |
| `ts_rank_cd()` | Ranking that also considers term proximity |

## 12. Highlight Search Results

```sql
SELECT
    title,
    ts_headline(
        'english',
        content,
        plainto_tsquery('english', 'learning')
    ) AS highlighted_text
FROM documents
WHERE to_tsvector('english', content)
@@ plainto_tsquery('english', 'learning');
```

Example output:

```html
Machine <b>learning</b> allows computers to learn from data.
```

## 13. Optimize Full-Text Search Using GIN

### Step 1 — Create Generated Column

```sql
ALTER TABLE documents
ADD COLUMN search_vector TSVECTOR
GENERATED ALWAYS AS (
    to_tsvector('english', title || ' ' || content)
) STORED;
```

PostgreSQL automatically updates this column whenever the title or content changes.

### Step 2 — Create GIN Index

```sql
CREATE INDEX idx_documents_search
ON documents
USING GIN(search_vector);
```

### Step 3 — Search Documents

```sql
SELECT id, title
FROM documents
WHERE search_vector
@@ websearch_to_tsquery('english', 'machine learning');
```

### Step 4 — Check Performance

```sql
EXPLAIN ANALYZE
SELECT *
FROM documents
WHERE search_vector
@@ plainto_tsquery('english', 'learning');
```

Small tables may still use sequential scans.

## 14. Weighted Full-Text Search

Give higher importance to document titles than document content.

```sql
SELECT
    setweight(
        to_tsvector('english', title), 'A'
    )
    ||
    setweight(
        to_tsvector('english', content), 'B'
    ) AS weighted_vector
FROM documents;
```

| Weight | Default Value | Priority |
|---|---:|---|
| A | 1.0 | Highest |
| B | 0.4 | High |
| C | 0.2 | Medium |
| D | 0.1 | Lowest |

Weighted ranking is useful for document retrieval systems.

## 15. Full-Text Search Using Python

Reuse `get_connection()` from Topic 35.

```python
from psycopg.rows import dict_row
```

```python
def search_documents(query: str, limit: int = 5):

    with get_connection() as conn:
        with conn.cursor(row_factory=dict_row) as cur:

            cur.execute("""
                SELECT
                    id,
                    title,
                    content,
                    ts_rank(search_vector, q) AS score
                FROM documents,
                websearch_to_tsquery('english', %s) AS q
                WHERE search_vector @@ q
                ORDER BY score DESC, id
                LIMIT %s
            """, (query, limit))

            return cur.fetchall()
```

### Test

```python
results = search_documents("machine learning")

for doc in results:
    print(doc["title"])
    print(doc["content"])
    print(doc["score"])
```

## 16. Search LLM Conversation History

Use the `messages` table from Topic 36.

```sql
CREATE INDEX idx_messages_fts
ON messages
USING GIN(to_tsvector('english', content));
```

```sql
SELECT
    m.conversation_id,
    m.role,
    m.content
FROM messages m
JOIN conversations c
ON m.conversation_id = c.id
WHERE c.user_id = 1
AND to_tsvector('english', m.content)
@@ plainto_tsquery('english', 'RAG')
ORDER BY m.created_at DESC;
```

Always enforce user ownership when searching private conversations.

## 17. Full-Text Search vs Vector Search

| Feature | Full-Text Search | Vector Search |
|---|---|---|
| Search method | Lexical matching | Semantic similarity |
| Representation | Lexemes | Embeddings |
| PostgreSQL support | Built-in | pgvector extension |
| Common index | GIN | HNSW, IVFFlat |
| Exact terminology | Strong | Model-dependent |
| Meaning-based retrieval | Limited | Strong |
| Embedding model required | No | Yes |

### Example

**Search query:** `automobile`

- Full-text search may miss documents containing only `car`.
- Vector search can retrieve documents containing `car` based on semantic similarity.

### Hybrid Search

Combines full-text search and vector search to improve retrieval quality.

Useful for production RAG applications involving technical documents, product names and natural language questions.

## 18. Practice Problems

### Easy

1. Create a documents table containing 20 records.
2. Convert sentences into `tsvector`.
3. Search documents containing Python.
4. Implement AND, OR and NOT searches.
5. Implement phrase matching.
6. Implement prefix matching.

### Intermediate

7. Rank documents by relevance.
8. Highlight matching keywords.
9. Create a generated `tsvector` column.
10. Create a GIN index.
11. Implement weighted title and content search.
12. Search chatbot conversation history.
13. Build a Python document search function.

### Advanced

14. Generate 100,000 documents.
15. Compare LIKE and full-text search performance.
16. Implement search result pagination.
17. Implement user-specific document retrieval.
18. Return the five most relevant documents.
19. Build a keyword-based retrieval pipeline for an LLM.
20. Evaluate retrieval quality using a set of test queries.

## 19. Mini Project — AI Knowledge Base Search Engine

Build a Python and PostgreSQL document retrieval system.

**Features**

- Add documents.
- Update documents.
- Delete documents.
- Search using natural language keywords.
- Retrieve ranked results.
- Highlight matching text.
- Filter documents by category.
- Return top five relevant documents.
- Measure search latency.
- Restrict private document access.

This project will become the foundation for learning vector databases and RAG.

## 20. Interview Questions

- What is full-text search?
- What is the difference between `tsvector` and `tsquery`?
- What is stemming?
- What are stop words?
- Why use GIN indexes?
- What is relevance ranking?
- What is weighted search?
- What is the difference between full-text and semantic search?
- What is hybrid search?
- Why is keyword search still useful in RAG applications?

```text
37-full-text-search/
├── README.md
├── schema.sql
├── 01-full-text-search.sql
├── 02-ranking-and-indexing.sql
├── 03-python-search.ipynb
├── 04-conversation-search.ipynb
├── 05-practice-problems.ipynb
├── 06-knowledge-base-search.ipynb
└── requirements.txt
```

**requirements.txt**

```text
psycopg[binary]
python-dotenv
```