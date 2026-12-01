# 25. Database Design and ER Modelling

**Module 04 — Production Database Engineering**

## 1. What is Database Design?

Database design is the process of organizing data into tables, columns, relationships and constraints to ensure accuracy, scalability and maintainability.

**AI Engineering use cases:**

- AI chatbot databases
- RAG document storage
- Model evaluation systems
- AI agent execution tracking
- Token usage and billing systems
- Multi-user AI applications

### Goals of Good Database Design

- Reduce unnecessary data duplication.
- Maintain data integrity.
- Support efficient queries.
- Simplify maintenance.
- Support future application growth.

---

# 2. Database Design Process

```text
Requirement Analysis
        ↓
Identify Entities
        ↓
Identify Attributes
        ↓
Define Relationships
        ↓
Create ER Model
        ↓
Normalization
        ↓
Define Constraints
        ↓
Implement PostgreSQL Tables
        ↓
Indexing and Optimization
```

## Three Levels of Database Design

| Level | Purpose |
|---|---|
| Conceptual Design | Identify entities and relationships |
| Logical Design | Define tables, columns and keys |
| Physical Design | Implement data types, indexes and storage strategies |

---

# 3. ER Model

**ER (Entity-Relationship) Model** represents database entities, their attributes and relationships.

### Main Components

| Component | Meaning | Example |
|---|---|---|
| Entity | Real-world object | User |
| Attribute | Property of an entity | Email |
| Relationship | Connection between entities | User creates conversation |
| Primary Key | Unique record identifier | User ID |
| Foreign Key | Reference to another entity | Conversation's user ID |
| Cardinality | Number of related records | One-to-many |

---

# 4. Entities

An entity represents an identifiable object about which information is stored.

### Example: AI Chatbot Application

| Entity | Purpose |
|---|---|
| Users | Store user information |
| Conversations | Store chat sessions |
| Messages | Store conversation messages |
| Models | Store AI model information |
| API Requests | Track API usage |
| Documents | Store document information |
| Embeddings | Store document vectors |
| Payments | Track financial transactions |

## 4.1 Strong Entity

An entity that has its own identifying key and can exist independently.

Examples:

- Users
- Products
- AI Models

## 4.2 Weak Entity

An entity whose identification depends on the key of another entity.

Example:

```text
Document
    document_id (PK)

Document_Chunks
    document_id (PK, FK)
    chunk_number (PK)
    content
```

A chunk is uniquely identified using both `document_id` and `chunk_number`.

---

# 5. Attributes

Attributes describe the properties of an entity.

### Example

```text
User
    user_id
    full_name
    email
    phone
    created_at
```

## Types of Attributes

| Type | Meaning | Example |
|---|---|---|
| Simple | Cannot meaningfully be divided further | Salary |
| Composite | Contains smaller components | Address |
| Single-valued | One value per entity | Date of birth |
| Multi-valued | Multiple values per entity | Phone numbers |
| Derived | Calculated from other values | Age |
| Key attribute | Identifies an entity | User ID |
| Optional | May have no value | Profile image |

### Stored vs Derived Attributes

| Stored Attribute | Derived Attribute |
|---|---|
| Date of birth | Age |
| Input and output tokens | Total tokens |
| Start and end timestamps | Execution duration |
| Unit price and quantity | Total cost |

Avoid unnecessarily storing derived values that can become inconsistent with their source data.

---

# 6. Relationships and Cardinality

## 6.1 One-to-One (1:1)

One record in Table A corresponds to at most one record in Table B and vice versa.

### Example: User and Profile

```text
Users (1) ───────── (0..1) User Profiles
```

```sql
CREATE SCHEMA IF NOT EXISTS ai_app;

CREATE TABLE ai_app.users (

    user_id BIGINT
        GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    username TEXT NOT NULL,

    email TEXT UNIQUE NOT NULL,

    created_at TIMESTAMPTZ
        NOT NULL DEFAULT NOW()
);
```

```sql
CREATE TABLE ai_app.user_profiles (

    user_id BIGINT PRIMARY KEY
        REFERENCES ai_app.users(user_id)
        ON DELETE CASCADE,

    bio TEXT,

    profile_image TEXT,

    preferred_language TEXT
);
```

Using the foreign key as the profile's primary key prevents multiple profiles for the same user.

---

## 6.2 One-to-Many (1:N)

One record in Table A can have multiple related records in Table B.

### Example: User and Conversations

```text
User 101
    ├── Conversation 1
    ├── Conversation 2
    └── Conversation 3
```

```sql
CREATE TABLE ai_app.conversations (

    conversation_id UUID PRIMARY KEY
        DEFAULT gen_random_uuid(),

    user_id BIGINT NOT NULL
        REFERENCES ai_app.users(user_id)
        ON DELETE CASCADE,

    title TEXT NOT NULL,

    created_at TIMESTAMPTZ
        NOT NULL DEFAULT NOW()
);
```

**Rule:** In a one-to-many relationship, the foreign key generally belongs on the many side.

---

## 6.3 Many-to-Many (M:N)

Multiple records in Table A can relate to multiple records in Table B.

A junction table implements this relationship.

### Example: Documents and Tags

```text
Documents
    document_id (PK)
          |
          | 1:N
          |
Document_Tags
    document_id (PK, FK)
    tag_id      (PK, FK)
          |
          | N:1
          |
Tags
    tag_id (PK)
```

### Create Documents Table

```sql
CREATE TABLE ai_app.documents (

    document_id UUID PRIMARY KEY
        DEFAULT gen_random_uuid(),

    title TEXT NOT NULL,

    content TEXT NOT NULL
);
```

### Create Tags Table

```sql
CREATE TABLE ai_app.tags (

    tag_id INT
        GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    tag_name TEXT UNIQUE NOT NULL
);
```

### Create Junction Table

```sql
CREATE TABLE ai_app.document_tags (

    document_id UUID
        REFERENCES ai_app.documents(document_id)
        ON DELETE CASCADE,

    tag_id INT
        REFERENCES ai_app.tags(tag_id)
        ON DELETE CASCADE,

    PRIMARY KEY (document_id, tag_id)
);
```

The composite primary key prevents duplicate document-tag assignments.

---

## 6.4 Self-Referencing Relationship

A table references itself.

**AI use cases:** Agent subtasks, document categories and conversation branches.

```sql
CREATE TABLE ai_app.agent_tasks (

    task_id BIGINT
        GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    task_name TEXT NOT NULL,

    parent_task_id BIGINT
        REFERENCES ai_app.agent_tasks(task_id),

    CHECK (task_id <> parent_task_id)
);
```

The CHECK prevents direct self-reference. Longer circular dependencies require additional validation.

---

# 7. Cardinality and Participation

| Notation | Meaning |
|---|---|
| `1` | Exactly one |
| `0..1` | Zero or one |
| `1..N` | One or more |
| `0..N` | Zero or more |

### AI Application Examples

| Relationship | Cardinality |
|---|---|
| User → Profile | 1 : 0..1 |
| User → Conversations | 1 : 0..N |
| Conversation → Messages | 1 : 0..N |
| Model → API Requests | 1 : 0..N |
| Document → Chunks | 1 : 0..N |
| Documents ↔ Tags | M : N |

### Mandatory Relationship

```sql
user_id BIGINT NOT NULL
    REFERENCES ai_app.users(user_id)
```

### Optional Relationship

```sql
user_id BIGINT
    REFERENCES ai_app.users(user_id)
```

A nullable foreign key allows a record to exist without a related parent.

---

# 8. Bad vs Good Database Design

## Bad Design

Storing everything in a single table.

| User | Email | Model | Provider | Message |
|---|---|---|---|---|
| Akshit | a@example.com | GPT | OpenAI | Hello |
| Akshit | a@example.com | GPT | OpenAI | Explain AI |
| Rahul | r@example.com | GPT | OpenAI | Explain SQL |

### Problems

- Repeated user information.
- Repeated model information.
- Update inconsistencies.
- Difficult maintenance.
- Unnecessary storage.

## Improved Design

```text
Users
    user_id (PK)
    username
    email

Models
    model_id (PK)
    model_name
    provider

Messages
    message_id (PK)
    user_id (FK)
    model_id (FK)
    content
```

Each entity maintains its own information, and foreign keys connect related records.

---

# 9. Database Design Principles

## 9.1 Choose Appropriate Primary Keys

| Requirement | Recommended Type |
|---|---|
| Internal sequential ID | BIGINT IDENTITY |
| Distributed request ID | UUID |
| Conversation ID | UUID |
| Document ID | UUID |
| Junction table | Composite primary key |

## 9.2 Use Appropriate Data Types

| Attribute | Data Type |
|---|---|
| Username | TEXT |
| API cost | NUMERIC(14,8) |
| Token count | INTEGER |
| Request timestamp | TIMESTAMPTZ |
| Model configuration | JSONB |
| Success status | BOOLEAN |
| Latency | INTEGER |
| Embedding | VECTOR(n) using pgvector |

## 9.3 Maintain Data Integrity

Use:

- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- NOT NULL
- CHECK
- Appropriate deletion rules

## 9.4 Design Around Query Requirements

Before creating tables, identify frequently executed queries.

Examples:

- Retrieve the latest 20 messages.
- Find documents belonging to a user.
- Calculate monthly API spending.
- Search conversation history.
- Retrieve relevant document chunks.

These requirements influence table structure and indexing decisions.

---

# 10. Production Practical — AI Chatbot Database Design

## Step 1. Business Requirements

The application supports:

- Multiple users.
- Multiple conversations per user.
- Multiple messages per conversation.
- Multiple AI models.
- Token usage tracking.
- API cost monitoring.
- Request latency tracking.

## Step 2. ER Model

```text
Users
    |
    | 1:N
    ↓
Conversations
    |
    ├── 1:N → Messages
    |
    └── 1:N → API Requests
                   |
                   | N:1
                   ↓
                AI Models
```

## Step 3. Create Remaining Tables

The `users` and `conversations` tables were created earlier in this lesson.

### AI Models

```sql
CREATE TABLE ai_app.models (

    model_id INT
        GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    model_name TEXT NOT NULL,

    provider TEXT NOT NULL,

    model_version TEXT NOT NULL,

    configuration JSONB NOT NULL DEFAULT '{}',

    is_active BOOLEAN NOT NULL DEFAULT TRUE,

    UNIQUE (provider, model_name, model_version)
);
```

### Messages

```sql
CREATE TABLE ai_app.messages (

    message_id BIGINT
        GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    conversation_id UUID NOT NULL
        REFERENCES ai_app.conversations(conversation_id)
        ON DELETE CASCADE,

    role TEXT NOT NULL
        CHECK (
            role IN ('user', 'assistant', 'system', 'tool')
        ),

    content TEXT NOT NULL,

    created_at TIMESTAMPTZ
        NOT NULL DEFAULT NOW()
);
```

### API Requests

```sql
CREATE TABLE ai_app.api_requests (

    request_id UUID PRIMARY KEY
        DEFAULT gen_random_uuid(),

    conversation_id UUID
        REFERENCES ai_app.conversations(conversation_id)
        ON DELETE SET NULL,

    model_id INT NOT NULL
        REFERENCES ai_app.models(model_id)
        ON DELETE RESTRICT,

    input_tokens INT NOT NULL
        CHECK (input_tokens >= 0),

    output_tokens INT NOT NULL
        CHECK (output_tokens >= 0),

    cost_usd NUMERIC(14,8) NOT NULL
        CHECK (cost_usd >= 0),

    latency_ms INT
        CHECK (latency_ms >= 0),

    success BOOLEAN NOT NULL,

    metadata JSONB NOT NULL DEFAULT '{}',

    created_at TIMESTAMPTZ
        NOT NULL DEFAULT NOW()
);
```

### Important Design Decision

`ON DELETE SET NULL` preserves request records when a conversation is deleted. If billing history must remain attributable to a customer, store a separate billing account reference. The conversation relationship alone is insufficient.

## Step 4. Create Useful Indexes

```sql
CREATE INDEX idx_conversations_user
ON ai_app.conversations(user_id, created_at DESC);
```

```sql
CREATE INDEX idx_messages_conversation
ON ai_app.messages(
    conversation_id,
    created_at DESC,
    message_id DESC
);
```

```sql
CREATE INDEX idx_requests_model
ON ai_app.api_requests(model_id, created_at);
```

```sql
CREATE INDEX idx_requests_conversation
ON ai_app.api_requests(conversation_id);
```

## Step 5. Retrieve Model Performance

```sql
SELECT
    m.model_name,
    m.provider,

    COUNT(r.request_id) AS total_requests,

    COALESCE(
        SUM(r.input_tokens::BIGINT + r.output_tokens),
        0
    ) AS total_tokens,

    COALESCE(SUM(r.cost_usd), 0) AS total_cost,

    ROUND(AVG(r.latency_ms), 2) AS avg_latency

FROM ai_app.models AS m

LEFT JOIN ai_app.api_requests AS r
    ON m.model_id = r.model_id

GROUP BY
    m.model_id,
    m.model_name,
    m.provider

ORDER BY total_cost DESC;
```

---

# 11. Database Design for RAG Applications

### Recommended Architecture

```text
Users
    |
    ↓
Documents
    |
    ├── Document Metadata
    |
    ├── Document Tags → Tags
    |
    ↓
Document Chunks
    |
    ↓
Embeddings
    |
    ↓
Embedding Models
```

### Required Tables

| Table | Responsibility |
|---|---|
| users | Document ownership |
| documents | Original document information |
| document_chunks | Text segments |
| embeddings | Vector representations |
| embedding_models | Embedding model versions |
| tags | Reusable document categories |
| document_tags | Many-to-many relationships |

### Important Constraints

```sql
UNIQUE (document_id, chunk_number)
```

Prevents duplicate chunk positions within a document.

```sql
UNIQUE (chunk_id, embedding_model_id)
```

Prevents duplicate embeddings for the same chunk and embedding model.

For document updates, also track content hashes or document versions.

---

# 12. Common Database Design Mistakes

| Mistake | Better Approach |
|---|---|
| Storing everything in one table | Separate independent entities |
| Missing primary keys | Define stable identifiers |
| Missing foreign keys | Enforce referential integrity |
| Storing comma-separated IDs | Use junction tables |
| Using FLOAT for billing | Use NUMERIC |
| Using JSONB for every field | Combine structured and flexible columns |
| Unnecessary duplicate information | Apply normalization |
| Using CASCADE everywhere | Choose deletion rules carefully |
| Missing timestamps | Track relevant events |
| Indexing every column | Index actual query patterns |
| Ignoring ownership | Model user and tenant relationships |
| Storing plaintext passwords | Use secure authentication and password hashing |

---

# 13. Practice Problems

## 🟢 Beginner

1. Identify entities for a college management system.
2. Identify attributes for a student entity.
3. Design a one-to-one relationship between users and profiles.
4. Design a one-to-many relationship between customers and orders.
5. Design a many-to-many relationship between students and courses.
6. Create a self-referencing employee table.
7. Identify primary and foreign keys for a library database.
8. Explain the difference between stored and derived attributes.

## 🟡 Intermediate

### Problem 9. AI Model Registry

Design a database containing:

- AI providers
- Models
- Model versions
- Evaluation datasets
- Evaluation results

Requirements:

- One provider can have multiple models.
- One model can have multiple versions.
- Each version can be evaluated on multiple datasets.
- Store accuracy, precision, recall and latency.
- Support repeated evaluation runs.

### Problem 10. AI Subscription System

Design tables for:

- Users
- Subscription plans
- Subscriptions
- Payments
- Token transactions

Requirements:

- Maintain subscription history.
- Prevent negative token balances.
- Prevent duplicate payment records.
- Track token consumption.
- Preserve financial history.

### Problem 11. RAG Knowledge Base

Design tables for:

- Users
- Knowledge bases
- Documents
- Document chunks
- Embeddings
- Embedding models
- Tags

Identify all relationships, primary keys, foreign keys and unique constraints.

---

## 🔴 Advanced

### Problem 12. Multi-Tenant AI SaaS Application

Design a database supporting multiple organizations.

```text
Organizations
    ├── Members
    ├── Workspaces
    ├── AI Agents
    ├── Documents
    ├── Conversations
    └── Billing Accounts
```

Requirements:

- A user can belong to multiple organizations.
- Organizations can contain multiple workspaces.
- Users can have different roles in each organization.
- Documents must remain isolated between organizations.
- Track API usage per organization.
- Maintain independent billing records.
- Prevent cross-organization references.

### Problem 13. AI Agent Monitoring System

Design a database containing:

- Agents
- Agent versions
- Tools
- Agent-tool permissions
- Execution runs
- Execution steps
- Tool calls
- Error logs
- Token consumption

Support hierarchical task execution, retries and performance monitoring.

---

# 14. Mini Project — Production AI Platform Database

Design a complete database for an AI application supporting chat, RAG and subscription billing.

### Required Tables

| No. | Table |
|---|---|
| 1 | users |
| 2 | user_profiles |
| 3 | models |
| 4 | conversations |
| 5 | messages |
| 6 | api_requests |
| 7 | documents |
| 8 | document_chunks |
| 9 | embeddings |
| 10 | subscription_plans |
| 11 | subscriptions |
| 12 | payments |
| 13 | token_transactions |

### Deliverables

- Entity relationship model.
- Table definitions.
- Primary and foreign keys.
- Relationship cardinalities.
- Appropriate data types.
- Integrity constraints.
- Seed data.
- Ten business queries.
- Index recommendations.

For embeddings, define the logical design now and implement the vector column when we cover pgvector.

---

# 15. Interview Questions

1. What is database design?
2. What is an ER model?
3. What is the difference between an entity and an attribute?
4. What is a weak entity?
5. What is cardinality?
6. Explain one-to-one, one-to-many and many-to-many relationships.
7. Why do we need a junction table?
8. What is a self-referencing foreign key?
9. What is the difference between logical and physical database design?
10. When should you use UUID instead of BIGINT?
11. How would you design a chatbot database?
12. How would you design a database for RAG applications?
13. How would you maintain token billing history?
14. How would you prevent duplicate embeddings?
15. How would you design a multi-tenant AI application?

**Notes:** `25-database-design-er-modelling.md`

**Practice:** `25-database-design-practice.sql`

**Mini-project:**

```text
25-ai-platform-database/
    ├── README.md
    ├── er-model.md
    ├── schema.sql
    ├── constraints.sql
    ├── indexes.sql
    ├── seed.sql
    └── queries.sql
```

## Study Priority

| Topic | Priority |
|---|---|
| Entity identification | Very High |
| Relationships and cardinality | Very High |
| Primary and foreign keys | Very High |
| Junction tables | Very High |
| Data integrity | Very High |
| AI chatbot database design | Very High |
| RAG database design | Very High |
| Multi-tenant architecture | High |
| Conceptual and physical design | High |
| Advanced ER terminology | Medium |

**My recommendation:** Spend more time designing schemas from business requirements than memorizing ER terminology. A job-ready AI engineer should be able to independently design the database behind an AI application before writing its backend.
