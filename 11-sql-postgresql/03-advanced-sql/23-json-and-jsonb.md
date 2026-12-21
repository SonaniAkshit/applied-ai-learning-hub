# 23. JSON and JSONB in PostgreSQL

**Module 03 — Advanced SQL**

## 1. What is JSON?

JSON (JavaScript Object Notation) is a lightweight format for storing and exchanging semi-structured data.

PostgreSQL provides two native JSON data types:

- `JSON` — Stores the original JSON text.
- `JSONB` — Stores JSON in a decomposed binary representation optimized for processing.

### AI Engineering Use Cases

- LLM API responses
- Model configurations
- AI agent tool calls
- RAG document metadata
- Conversation history
- Evaluation results
- Dynamic application settings

---

# 2. JSON vs JSONB

| Feature | JSON | JSONB |
|---|---|---|
| Storage | Original text | Binary representation |
| Insertion | Generally faster | Additional conversion overhead |
| Query performance | Requires reparsing | Generally faster |
| Preserves whitespace | Yes | No |
| Preserves object key order | Yes | No |
| Duplicate object keys | Preserved | Last value retained |
| GIN indexing | No | Yes |
| Recommended use | Original JSON preservation | Searchable application data |

PostgreSQL recommends JSONB for most applications unless preserving the original JSON representation is important. [postgresql.org](https://www.postgresql.org/docs/current/datatype-json.html?utm_source=chatgpt.com)

---

# 3. Practice Dataset

## Create Table

```sql
CREATE TABLE practice.llm_responses (

    request_id INT PRIMARY KEY,

    model_name VARCHAR(100) NOT NULL,

    response JSONB NOT NULL,

    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

## Insert JSONB Records

```sql
INSERT INTO practice.llm_responses
    (request_id, model_name, response)
VALUES
(
    1,
    'GPT',
    '{
        "answer": "AI is artificial intelligence",
        "confidence": 0.95,
        "success": true,
        "usage": {
            "input_tokens": 100,
            "output_tokens": 50
        },
        "tags": ["AI", "Python"]
    }'
),
(
    2,
    'Llama',
    '{
        "answer": "Machine learning learns patterns",
        "confidence": 0.85,
        "success": true,
        "usage": {
            "input_tokens": 200,
            "output_tokens": 100
        },
        "tags": ["ML", "Python"]
    }'
),
(
    3,
    'Gemini',
    '{
        "answer": null,
        "success": false,
        "error": "Request timeout",
        "usage": {
            "input_tokens": 150,
            "output_tokens": 0
        },
        "tags": ["AI"]
    }'
);
```

---

# 4. JSON and JSONB Operators

| Operator | Purpose | Return Type |
|---|---|---|
| `->` | Extract JSON field | JSON/JSONB |
| `->>` | Extract field as text | TEXT |
| `#>` | Extract nested JSON path | JSON/JSONB |
| `#>>` | Extract nested path as text | TEXT |
| `@>` | Contains JSON value | BOOLEAN |
| `<@` | Is contained by | BOOLEAN |
| `?` | Check top-level key or array string | BOOLEAN |
| `?\|` | Check whether any specified key exists | BOOLEAN |
| `?&` | Check whether all specified keys exist | BOOLEAN |
| `\|\|` | Combine JSONB values | JSONB |
| `-` | Remove key or array element | JSONB |
| `#-` | Remove nested path | JSONB |

---

# 5. Extracting JSON Data

## 5.1 Using `->`

Returns a JSON or JSONB value.

```sql
SELECT
    model_name,
    response -> 'answer' AS answer
FROM practice.llm_responses;
```

```text
"AI is artificial intelligence"
```

## 5.2 Using `->>`

Returns a text value.

```sql
SELECT
    model_name,
    response ->> 'answer' AS answer
FROM practice.llm_responses;
```

```text
AI is artificial intelligence
```

### `->` vs `->>`

| `->` | `->>` |
|---|---|
| Returns JSON/JSONB | Returns TEXT |
| Preserves JSON type | Converts to text |
| Useful for nested extraction | Useful for filtering and casting |

## 5.3 Extract Nested Values

```sql
SELECT
    model_name,

    response -> 'usage' ->> 'input_tokens'
        AS input_tokens,

    response -> 'usage' ->> 'output_tokens'
        AS output_tokens

FROM practice.llm_responses;
```

| Model | Input Tokens | Output Tokens |
|---|---:|---:|
| GPT | 100 | 50 |
| Llama | 200 | 100 |
| Gemini | 150 | 0 |

## 5.4 Using Nested Path Operators

```sql
SELECT
    response #> '{usage,input_tokens}'
FROM practice.llm_responses;
```

```sql
SELECT
    response #>> '{usage,input_tokens}'
FROM practice.llm_responses;
```

The second query returns text.

---

# 6. Type Casting JSON Values

The `->>` and `#>>` operators return text. Convert extracted values before mathematical calculations.

```sql
SELECT
    model_name,

    (response ->> 'confidence')::NUMERIC
        AS confidence,

    (response ->> 'success')::BOOLEAN
        AS success,

    (response #>> '{usage,input_tokens}')::INT
        AS input_tokens

FROM practice.llm_responses;
```

## Calculate Total Tokens

```sql
SELECT
    model_name,

    (response #>> '{usage,input_tokens}')::INT
    +
    (response #>> '{usage,output_tokens}')::INT
        AS total_tokens

FROM practice.llm_responses;
```

| Model | Total Tokens |
|---|---:|
| GPT | 150 |
| Llama | 300 |
| Gemini | 150 |

**Important:** Invalid numeric strings can cause casting errors. Validate external JSON before performing calculations.

---

# 7. Filtering JSONB Data

## 7.1 Filter by Confidence

```sql
SELECT model_name, response

FROM practice.llm_responses

WHERE (response ->> 'confidence')::NUMERIC >= 0.90;
```

## 7.2 Filter Successful Requests

```sql
SELECT model_name

FROM practice.llm_responses

WHERE (response ->> 'success')::BOOLEAN = TRUE;
```

## 7.3 Containment Operator `@>`

```sql
SELECT model_name

FROM practice.llm_responses

WHERE response @> '{"success": true}';
```

**Output**

```text
GPT
Llama
```

## 7.4 Check Key Existence

```sql
SELECT model_name

FROM practice.llm_responses

WHERE response ? 'error';
```

```text
Gemini
```

## 7.5 Check Multiple Keys

### Any Key Exists

```sql
SELECT *
FROM practice.llm_responses

WHERE response ?| ARRAY[
    'error',
    'warning'
];
```

### All Keys Exist

```sql
SELECT *
FROM practice.llm_responses

WHERE response ?& ARRAY[
    'answer',
    'confidence',
    'usage'
];
```

## 7.6 Filter Nested Values

```sql
SELECT model_name

FROM practice.llm_responses

WHERE (response #>> '{usage,input_tokens}')::INT > 100;
```

---

# 8. Working with JSON Arrays

## Extract First Array Element

```sql
SELECT
    model_name,
    response -> 'tags' ->> 0 AS first_tag

FROM practice.llm_responses;
```

| Model | First Tag |
|---|---|
| GPT | AI |
| Llama | ML |
| Gemini | AI |

**Important:** JSON array indexing starts from `0`, while native PostgreSQL arrays normally start from `1`.

## Count Array Elements

```sql
SELECT
    model_name,
    jsonb_array_length(response -> 'tags')
        AS tag_count

FROM practice.llm_responses;
```

## Find Records Containing a Tag

```sql
SELECT model_name

FROM practice.llm_responses

WHERE response @> '{"tags":["Python"]}';
```

## Convert JSON Array into Rows

```sql
SELECT
    model_name,
    tag

FROM practice.llm_responses

CROSS JOIN LATERAL
    jsonb_array_elements_text(
        response -> 'tags'
    ) AS t(tag);
```

### Expected Output

| Model | Tag |
|---|---|
| GPT | AI |
| GPT | Python |
| Llama | ML |
| Llama | Python |
| Gemini | AI |

---

# 9. JSONB Modification

## 9.1 Update Existing Value

```sql
UPDATE practice.llm_responses

SET response = jsonb_set(
    response,
    '{confidence}',
    '0.98'::JSONB
)

WHERE request_id = 1;
```

## 9.2 Update Nested Value

```sql
UPDATE practice.llm_responses

SET response = jsonb_set(
    response,
    '{usage,output_tokens}',
    '120'::JSONB
)

WHERE request_id = 1;
```

## 9.3 Add New Field

```sql
UPDATE practice.llm_responses

SET response = response ||
    '{"language":"English"}'::JSONB

WHERE request_id = 1;
```

## 9.4 Add Nested JSON String

```sql
UPDATE practice.llm_responses

SET response = jsonb_set(
    response,
    '{usage,unit}',
    '"tokens"'::JSONB
)

WHERE request_id = 1;
```

## 9.5 Delete JSON Key

```sql
UPDATE practice.llm_responses

SET response = response - 'language'

WHERE request_id = 1;
```

## 9.6 Delete Nested Key

```sql
UPDATE practice.llm_responses

SET response = response #- '{usage,unit}'

WHERE request_id = 1;
```

Run these modifications inside a `BEGIN` and `ROLLBACK` transaction if you want to preserve the original practice data.

**Important:** The `||` operator performs a top-level merge. It does not recursively merge nested objects.

---

# 10. Important JSONB Functions

| Function | Purpose |
|---|---|
| `jsonb_build_object()` | Create a JSON object |
| `jsonb_build_array()` | Create a JSON array |
| `jsonb_set()` | Insert or update JSON values |
| `jsonb_array_length()` | Count array elements |
| `jsonb_array_elements()` | Expand array into JSONB rows |
| `jsonb_array_elements_text()` | Expand array into text rows |
| `jsonb_each()` | Convert object into key-value rows |
| `jsonb_object_keys()` | Retrieve object keys |
| `jsonb_typeof()` | Identify JSON value type |
| `jsonb_agg()` | Aggregate records into JSON arrays |
| `jsonb_pretty()` | Format JSON for readability |
| `jsonb_strip_nulls()` | Remove object fields containing JSON null |
| `to_jsonb()` | Convert SQL data into JSONB |

## Example 1. Create JSON Object

```sql
SELECT jsonb_build_object(
    'model', 'GPT',
    'accuracy', 95.50,
    'active', TRUE
);
```

```json
{
    "model": "GPT",
    "accuracy": 95.50,
    "active": true
}
```

## Example 2. Retrieve Object Keys

```sql
SELECT jsonb_object_keys(response)

FROM practice.llm_responses

WHERE request_id = 1;
```

## Example 3. Convert JSON into Key-Value Rows

```sql
SELECT e.key, e.value

FROM practice.llm_responses AS r

CROSS JOIN LATERAL
    jsonb_each(r.response -> 'usage') AS e

WHERE r.request_id = 1;
```

| Key | Value |
|---|---:|
| input_tokens | 100 |
| output_tokens | 50 |

## Example 4. Pretty Print JSON

```sql
SELECT jsonb_pretty(response)
FROM practice.llm_responses
WHERE request_id = 1;
```

---

# 11. JSON NULL vs SQL NULL

**Important interview concept.**

JSON null, missing keys and SQL NULL represent different situations.

```sql
SELECT jsonb_typeof('null'::JSONB);
```

Returns the text value `null`.

```sql
SELECT jsonb_typeof(NULL::JSONB);
```

Returns SQL NULL. [postgresql.org](https://www.postgresql.org/docs/current/functions-json.html?utm_source=chatgpt.com)

### Comparison

| JSON Data | `data ? 'answer'` | `data ->> 'answer'` |
|---|---|---|
| `{"answer":"AI"}` | TRUE | AI |
| `{"answer":null}` | TRUE | SQL NULL |
| `{}` | FALSE | SQL NULL |

### Detect Missing and Null Fields

```sql
SELECT
    model_name,

    CASE
        WHEN NOT (response ? 'answer')
            THEN 'Missing Key'

        WHEN jsonb_typeof(response -> 'answer') = 'null'
            THEN 'JSON Null'

        ELSE 'Available'
    END AS answer_status

FROM practice.llm_responses;
```

---

# 12. JSONB with Aggregate Functions

## Model-Wise Token Usage

```sql
SELECT
    model_name,

    COUNT(*) AS total_requests,

    SUM(
        (response #>> '{usage,input_tokens}')::INT
    ) AS total_input_tokens,

    SUM(
        (response #>> '{usage,output_tokens}')::INT
    ) AS total_output_tokens,

    ROUND(
        AVG(
            (response ->> 'confidence')::NUMERIC
        ), 2
    ) AS avg_confidence

FROM practice.llm_responses

GROUP BY model_name;
```

## Generate JSON API Response

```sql
SELECT jsonb_agg(
    jsonb_build_object(
        'model', model_name,
        'answer', response ->> 'answer',
        'confidence',
            (response ->> 'confidence')::NUMERIC
    )
    ORDER BY request_id
) AS api_response

FROM practice.llm_responses;
```

Useful for generating structured responses for backend APIs.

---

# 13. JSONB Indexing

Large JSONB datasets may require indexes for efficient filtering.

## 13.1 GIN Index

GIN stands for **Generalized Inverted Index**.

```sql
CREATE INDEX idx_llm_response_gin

ON practice.llm_responses

USING GIN (response);
```

### Suitable Queries

```sql
SELECT *
FROM practice.llm_responses
WHERE response @> '{"success":true}';
```

```sql
SELECT *
FROM practice.llm_responses
WHERE response ? 'error';
```

The default JSONB GIN operator class supports containment, key-existence and certain JSONPath operators. [postgresql.org](https://www.postgresql.org/docs/current/datatype-json.html?utm_source=chatgpt.com)

## 13.2 Expression Index

Useful when frequently filtering a specific extracted field.

```sql
CREATE INDEX idx_llm_confidence

ON practice.llm_responses (
    ((response ->> 'confidence')::NUMERIC)
);
```

```sql
SELECT *
FROM practice.llm_responses

WHERE (response ->> 'confidence')::NUMERIC > 0.90;
```

### GIN vs B-Tree Expression Index

| GIN Index | B-Tree Expression Index |
|---|---|
| JSON containment searches | Specific extracted values |
| Key-existence queries | Equality and range comparisons |
| Flexible metadata filtering | Numeric sorting and filtering |
| Multiple supported JSON operations | Targeted access |

Indexes add storage and write overhead. Verify their effectiveness using `EXPLAIN ANALYZE` on realistic datasets.

---

# 14. JSONPath Queries

JSONPath allows more complex searches inside JSON documents.

```sql
SELECT model_name

FROM practice.llm_responses

WHERE response @?
    '$.usage.input_tokens ? (@ > 100)';
```

### Common JSONPath Symbols

| Symbol | Meaning |
|---|---|
| `$` | Root document |
| `.` | Access object field |
| `[*]` | All array elements |
| `@` | Current item |
| `?` | Filter condition |
| `@?` | Check whether path returns an item |
| `@@` | Evaluate a JSONPath predicate |

### Extract Matching Values

```sql
SELECT jsonb_path_query(
    response,
    '$.tags[*]'
)
FROM practice.llm_responses;
```

---

# 15. Production AI Example — RAG Document Metadata

## Create Document Table

```sql
CREATE TABLE practice.rag_metadata (

    document_id UUID PRIMARY KEY
        DEFAULT gen_random_uuid(),

    content TEXT NOT NULL,

    metadata JSONB NOT NULL DEFAULT '{}',

    created_at TIMESTAMPTZ
        NOT NULL DEFAULT NOW(),

    CHECK (jsonb_typeof(metadata) = 'object')
);
```

## Insert Documents

```sql
INSERT INTO practice.rag_metadata
    (content, metadata)

VALUES
(
    'Python supports object-oriented programming',
    '{
        "source": "python.pdf",
        "page": 12,
        "category": "Programming",
        "language": "English",
        "tags": ["Python", "OOP"]
    }'
),
(
    'RAG combines retrieval and generation',
    '{
        "source": "rag.pdf",
        "page": 5,
        "category": "AI",
        "language": "English",
        "tags": ["RAG", "LLM"]
    }'
);
```

## Filter Documents by Category

```sql
SELECT
    content,
    metadata ->> 'source' AS source,
    metadata ->> 'page' AS page

FROM practice.rag_metadata

WHERE metadata @> '{"category":"AI"}';
```

## Filter by Multiple Metadata Conditions

```sql
SELECT *
FROM practice.rag_metadata

WHERE metadata @> '{
    "category":"AI",
    "language":"English"
}'

AND (metadata ->> 'page')::INT <= 10;
```

## Filter by Tags

```sql
SELECT *
FROM practice.rag_metadata

WHERE metadata @> '{"tags":["RAG"]}';
```

### RAG Retrieval Workflow

```text
User Query
     ↓
Metadata Filtering
     ↓
Vector Similarity Search
     ↓
Top-K Documents
     ↓
LLM Context Generation
```

We'll implement vector similarity search with pgvector later.

---

# 16. JSONB vs Relational Columns

| Data | Recommended Storage |
|---|---|
| User ID | UUID / BIGINT |
| Request ID | UUID |
| Email | TEXT |
| Token count | INTEGER |
| API cost | NUMERIC |
| Request timestamp | TIMESTAMPTZ |
| Response status | BOOLEAN / TEXT |
| Dynamic model configuration | JSONB |
| Document metadata | JSONB |
| Tool arguments | JSONB |
| Provider-specific response | JSONB |
| Embeddings | VECTOR(n) using pgvector |

**Production recommendation:** Use relational columns for frequently queried, constrained and business-critical fields. Use JSONB for flexible, variable metadata.

Storing everything inside one JSONB column makes validation, analytics and database maintenance harder.

---

# 17. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| Using `->` for text comparison | Use `->>` |
| Comparing numeric values as strings | Cast to numeric types |
| Assuming JSON arrays start at 1 | Start at 0 |
| Confusing JSON null with SQL NULL | Use `jsonb_typeof()` and `?` |
| Assuming `\|\|` performs deep merging | Use `jsonb_set()` for nested updates |
| Storing every field inside JSONB | Combine relational columns and JSONB |
| Creating unnecessary GIN indexes | Index actual query patterns |
| Assuming valid JSON means valid application data | Validate using Pydantic and constraints |
| Storing sensitive raw LLM responses indefinitely | Apply privacy and retention controls |

---

# 18. Practice Problems

## 🟢 Beginner

1. Create a table containing a JSONB column.
2. Insert five simulated LLM responses.
3. Extract the answer from every response.
4. Extract confidence scores as numeric values.
5. Extract nested input and output token counts.
6. Calculate total tokens per request.
7. Retrieve successful requests.
8. Find responses containing an error key.
9. Extract the first element of a JSON array.
10. Count the number of tags in each response.

## 🟡 Intermediate

11. Retrieve responses with confidence above 0.90.
12. Find responses with missing confidence fields.
13. Differentiate JSON null from missing keys.
14. Update a nested token count using `jsonb_set()`.
15. Add a model version field to existing JSONB records.
16. Remove an unnecessary metadata field.
17. Expand JSON tags into individual rows.
18. Calculate model-wise average confidence.
19. Generate a JSON array containing all successful responses.
20. Create and test a GIN index.

---

## 🔴 Advanced

### Problem 21. LLM Response Analytics

Store the following response structure:

```json
{
    "model": "demo-model",
    "response": {
        "answer": "Artificial Intelligence",
        "confidence": 0.96
    },
    "usage": {
        "input_tokens": 250,
        "output_tokens": 100
    },
    "performance": {
        "latency_ms": 850,
        "success": true
    }
}
```

Insert at least 20 records.

Calculate:

- Total requests
- Successful requests
- Average confidence
- Total token consumption
- Average latency
- P95 latency
- Failure percentage

### Problem 22. RAG Metadata Filtering

Create a dataset containing 30 documents.

Each document should include:

- Source filename
- Page number
- Category
- Language
- Author
- Tags
- Document version
- Upload date

Implement:

- Category-based filtering.
- Multiple-tag filtering.
- Page-range filtering.
- Language-based filtering.
- Missing metadata detection.
- Metadata updates.
- GIN indexing.

### Problem 23. AI Agent Tool Logs

Store tool execution records using JSONB.

```json
{
    "agent": "research_agent",
    "tool": "document_search",
    "arguments": {
        "query": "Machine Learning",
        "top_k": 5
    },
    "execution": {
        "success": true,
        "latency_ms": 350
    }
}
```

Calculate:

- Most frequently used tools.
- Average tool execution time.
- Tool failure rates.
- Most frequently requested top-K values.
- Slowest tool.
- Agent-wise tool usage.

### Problem 24. JSONB Performance Benchmark

Generate 100,000 simulated JSONB records using `generate_series()`.

Compare:

1. JSONB filtering without indexes.
2. JSONB filtering with a GIN index.
3. Numeric filtering with an expression index.
4. Filtering using a dedicated relational column with a B-tree index.

Measure execution time using `EXPLAIN ANALYZE`.

---

# 19. Interview Questions

1. What is the difference between JSON and JSONB?
2. Why is JSONB generally preferred in PostgreSQL?
3. What is the difference between `->` and `->>`?
4. How do you extract nested JSON values?
5. What is the difference between `#>` and `#>>`?
6. What is the JSONB containment operator?
7. How do you check whether a JSON key exists?
8. How do you update nested JSONB values?
9. How do you convert JSON arrays into rows?
10. What is the difference between JSON null and SQL NULL?
11. What is a GIN index?
12. When should you use an expression index?
13. How would you store metadata for a RAG application?
14. How would you store and analyze LLM API responses?
15. When should you prefer relational columns over JSONB?

**Notes:** `23-json-and-jsonb.md`

**Practice:** `23-jsonb-operations-practice.sql`

**Mini-project:** `23-rag-metadata-management.sql`

## Study Priority

| Topic | Priority |
|---|---|
| JSON vs JSONB | Very High |
| JSON extraction operators | Very High |
| Nested JSON handling | Very High |
| JSONB filtering | Very High |
| JSONB updates | Very High |
| JSON array expansion | Very High |
| RAG metadata filtering | Very High |
| GIN indexing | Very High |
| JSON aggregation | High |
| JSONPath | High |
| JSON null handling | High |

**My recommendation:** JSONB deserves extra practice for your Applied AI and GenAI Engineering career. Focus on extracting nested LLM responses, filtering RAG metadata, validating tool arguments and optimizing JSONB queries.
