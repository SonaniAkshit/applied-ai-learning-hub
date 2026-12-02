# 36. Storing LLM Conversations and Metadata

**Module 05 — PostgreSQL with Python**

## 1. Introduction

LLM applications need persistent storage because individual model requests do not automatically retain the complete conversation history.

PostgreSQL can store:

- User information.
- Conversation history.
- User prompts and AI responses.
- Model configuration.
- Token consumption and API costs.
- Response latency.
- User feedback.
- Retrieved document references.

## 2. Conversation vs Message vs Metadata

| Term | Meaning |
|---|---|
| Conversation | A complete chat session |
| Message | An individual user or AI message |
| Role | Identifies the message sender |
| Content | Actual message text |
| Metadata | Additional information about a message |
| Token usage | Number of tokens processed |
| Latency | Time taken to generate a response |

### Message Roles

| Role | Purpose |
|---|---|
| system | Application instructions |
| user | User input |
| assistant | AI-generated response |
| tool | External tool execution result |

## 3. Database Schema Design

Use the `users` table created in Topic 35.

### Conversations Table

```sql
CREATE TABLE conversations (
    id BIGSERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(id)
        ON DELETE CASCADE,
    title VARCHAR(255),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Messages Table

```sql
CREATE TABLE messages (
    id BIGSERIAL PRIMARY KEY,

    conversation_id BIGINT NOT NULL
        REFERENCES conversations(id)
        ON DELETE CASCADE,

    role VARCHAR(20) NOT NULL
        CHECK (role IN (
            'system', 'user', 'assistant', 'tool'
        )),

    content TEXT NOT NULL,
    model_name VARCHAR(100),

    input_tokens INT CHECK (input_tokens >= 0),
    output_tokens INT CHECK (output_tokens >= 0),

    cost_usd NUMERIC(12, 8),
    latency_ms INT,

    metadata JSONB NOT NULL DEFAULT '{}',

    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Relationships

| Parent | Child | Relationship |
|---|---|---|
| users | conversations | One-to-Many |
| conversations | messages | One-to-Many |

One user can have multiple conversations. Each conversation can contain multiple messages.

## 4. Why JSONB for Metadata?

JSONB allows flexible storage of additional information without frequently changing the table schema.

Example metadata:

```json
{
    "temperature": 0.7,
    "max_tokens": 1000,
    "provider": "OpenAI",
    "language": "English",
    "finish_reason": "stop",
    "retrieved_documents": [101, 102, 103]
}
```

**Best practice:** Store frequently queried fields such as tokens, cost and model name in dedicated columns. Use JSONB for flexible attributes.

## 5. Python Database Connection

Reuse the `get_connection()` function from Topic 35.

```python
from psycopg.rows import dict_row
from psycopg.types.json import Jsonb
```

## 6. Create a Conversation

```python
def create_conversation(user_id, title):

    with get_connection() as conn:
        with conn.cursor() as cur:

            cur.execute("""
                INSERT INTO conversations
                (user_id, title)
                VALUES (%s, %s)
                RETURNING id
            """, (user_id, title))

            return cur.fetchone()[0]
```

```python
user_id = create_user(
    "Akshit",
    "chat@example.com",
    22
)

conversation_id = create_conversation(
    user_id,
    "Learning AI Engineering"
)

print(conversation_id)
```

## 7. Store Messages and Metadata

```python
def save_message(
    conversation_id,
    role,
    content,
    model_name=None,
    input_tokens=None,
    output_tokens=None,
    cost_usd=None,
    latency_ms=None,
    metadata=None
):

    with get_connection() as conn:
        with conn.cursor() as cur:

            cur.execute("""
                INSERT INTO messages (
                    conversation_id,
                    role,
                    content,
                    model_name,
                    input_tokens,
                    output_tokens,
                    cost_usd,
                    latency_ms,
                    metadata
                )
                VALUES (
                    %s, %s, %s, %s, %s,
                    %s, %s, %s, %s
                )
                RETURNING id
            """, (
                conversation_id,
                role,
                content,
                model_name,
                input_tokens,
                output_tokens,
                cost_usd,
                latency_ms,
                Jsonb(metadata or {})
            ))

            message_id = cur.fetchone()[0]

            cur.execute("""
                UPDATE conversations
                SET updated_at = NOW()
                WHERE id = %s
            """, (conversation_id,))

            return message_id
```

### Store User Message

```python
save_message(
    conversation_id,
    "user",
    "What is RAG?"
)
```

### Store AI Response

```python
save_message(
    conversation_id,
    "assistant",
    "RAG stands for Retrieval-Augmented Generation.",
    model_name="example-model",
    input_tokens=25,
    output_tokens=15,
    cost_usd=0.00015,
    latency_ms=850,
    metadata={
        "temperature": 0.7,
        "provider": "OpenAI",
        "finish_reason": "stop"
    }
)
```

These are sample usage values for practice.

## 8. Retrieve Conversation History

```python
def get_chat_history(conversation_id, user_id):

    with get_connection() as conn:
        with conn.cursor(row_factory=dict_row) as cur:

            cur.execute("""
                SELECT m.role, m.content
                FROM messages m
                JOIN conversations c
                    ON m.conversation_id = c.id
                WHERE c.id = %s
                  AND c.user_id = %s
                ORDER BY m.id
            """, (conversation_id, user_id))

            return cur.fetchall()
```

```python
history = get_chat_history(
    conversation_id,
    user_id
)

print(history)
```

### Expected Output

```python
[
    {
        "role": "user",
        "content": "What is RAG?"
    },
    {
        "role": "assistant",
        "content": "RAG stands for Retrieval-Augmented Generation."
    }
]
```

This format can be adapted for an LLM's chat API.

## 9. Retrieve Latest 10 Messages

Sending the entire conversation history can increase token consumption and latency.

```sql
SELECT role, content
FROM (
    SELECT id, role, content
    FROM messages
    WHERE conversation_id = 1
    ORDER BY id DESC
    LIMIT 10
) AS recent_messages
ORDER BY id ASC;
```

The inner query retrieves the latest messages. The outer query restores chronological order.

For production applications, also enforce a token budget.

## 10. Retrieve User Conversations

```sql
SELECT id, title, updated_at
FROM conversations
WHERE user_id = 1
ORDER BY updated_at DESC;
```

Used for displaying chatbot sidebar history.

## 11. Query JSONB Metadata

### Extract Provider

```sql
SELECT
    content,
    metadata->>'provider' AS provider
FROM messages;
```

### Filter by Provider

```sql
SELECT *
FROM messages
WHERE metadata @> '{"provider":"OpenAI"}';
```

### Update Metadata

```sql
UPDATE messages
SET metadata = metadata || '{"rating": 5}'::jsonb
WHERE id = 2;
```

## 12. Token and Cost Analytics

### Total Token Consumption

```sql
SELECT
    SUM(COALESCE(input_tokens, 0)) AS input_tokens,
    SUM(COALESCE(output_tokens, 0)) AS output_tokens
FROM messages;
```

### Model-Wise API Cost

```sql
SELECT
    model_name,
    COUNT(*) AS total_requests,
    SUM(cost_usd) AS total_cost,
    AVG(latency_ms) AS avg_latency
FROM messages
WHERE role = 'assistant'
GROUP BY model_name;
```

### Daily API Usage

```sql
SELECT
    DATE(created_at) AS usage_date,
    COUNT(*) AS requests,
    SUM(cost_usd) AS daily_cost
FROM messages
WHERE role = 'assistant'
GROUP BY DATE(created_at)
ORDER BY usage_date DESC;
```

These queries assume one stored assistant response per model request.

## 13. Indexing for Performance

```sql
CREATE INDEX idx_messages_conversation
ON messages(conversation_id, id DESC);
```

```sql
CREATE INDEX idx_conversations_user
ON conversations(user_id, updated_at DESC);
```

```sql
CREATE INDEX idx_messages_metadata
ON messages USING GIN(metadata);
```

| Index | Purpose |
|---|---|
| Composite message index | Retrieve recent messages |
| Composite conversation index | Retrieve user chat history |
| GIN index | Search JSONB metadata |

## 14. Store User Feedback

Feedback is useful for evaluating and improving AI applications.

```sql
CREATE TABLE message_feedback (
    id BIGSERIAL PRIMARY KEY,
    message_id BIGINT NOT NULL
        REFERENCES messages(id)
        ON DELETE CASCADE,
    rating INT CHECK (rating BETWEEN 1 AND 5),
    feedback TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

```sql
INSERT INTO message_feedback
(message_id, rating, feedback)
VALUES
(2, 5, 'Accurate and helpful response');
```

Use an existing assistant message ID.

## 15. Production Conversation Management

| Technique | Purpose |
|---|---|
| Full history | Retrieve all previous messages |
| Sliding window | Retrieve recent messages |
| Conversation summarization | Reduce context size |
| Semantic memory | Retrieve relevant historical information |
| Token budgeting | Control context length and cost |
| Soft deletion | Hide records while retaining them temporarily |

## 16. Production Best Practices

- Validate conversation ownership before every read and write.
- Use authenticated user IDs.
- Protect sensitive conversation data.
- Never store API keys inside metadata.
- Record actual token usage returned by the model provider.
- Store timestamps using `TIMESTAMPTZ`.
- Use pagination for long conversations.
- Define data retention and deletion policies.
- Release database connections before calling LLM APIs.
- Use unique request IDs to prevent duplicate records during retries.

## 17. Practice Problems

### Easy

1. Create conversations and messages tables.
2. Create three conversations for one user.
3. Insert ten messages into each conversation.
4. Retrieve all messages in chronological order.
5. Retrieve the latest five messages.
6. Rename a conversation.

### Intermediate

7. Store model metadata using JSONB.
8. Retrieve messages generated by a specific model.
9. Calculate total token consumption per user.
10. Calculate daily API costs.
11. Find the five slowest AI responses.
12. Store user feedback.
13. Retrieve conversations with their latest message.
14. Implement conversation deletion.

### Advanced

15. Implement message pagination.
16. Prevent unauthorized conversation access.
17. Implement soft deletion.
18. Retrieve chat history within a 4,000-token budget.
19. Prevent duplicate messages during API retries.
20. Create a model performance report using cost, latency and feedback.

## 18. Mini Project — Persistent AI Chat Memory

Build a Python-based conversation storage system using PostgreSQL.

### Required Functions

```python
create_conversation()
save_message()
get_chat_history()
get_recent_messages()
get_user_conversations()
update_conversation_title()
delete_conversation()
calculate_token_usage()
calculate_api_cost()
save_feedback()
```

### Required Features

- Multi-user support.
- Persistent chat history.
- Conversation metadata.
- Token and cost tracking.
- Response latency monitoring.
- Feedback collection.
- Secure conversation access.
- Exception handling.

You can use simulated AI responses until you integrate an actual LLM API.

## 19. Interview Questions

- How do you implement persistent memory in an AI chatbot?
- Why store conversations and messages separately?
- Why use JSONB for LLM metadata?
- How do you manage long conversation histories?
- How do you reduce LLM context costs?
- How do you prevent users from accessing other conversations?
- How do you track model performance and API costs?
- How would you handle millions of chatbot messages?

```text
36-llm-conversation-storage/
├── README.md
├── schema.sql
├── 01-conversation-crud.ipynb
├── 02-message-storage.ipynb
├── 03-jsonb-metadata.ipynb
├── 04-token-cost-analytics.ipynb
├── 05-practice-problems.ipynb
├── 06-persistent-chat-memory.ipynb
├── .env.example
├── .gitignore
└── requirements.txt
```

**requirements.txt**

```text
psycopg[binary]
python-dotenv
```