# 01. Introduction to DBMS, RDBMS and PostgreSQL

## 1. What is Data?

Data is a collection of raw facts and information that can be stored, processed and analyzed.

### Types of Data

| Type | Example |
|---|---|
| Structured | SQL tables, spreadsheets |
| Semi-structured | JSON, XML |
| Unstructured | Images, audio, videos, text documents |

## 2. What is a Database?

A database is an organized collection of data that can be efficiently stored, accessed, updated and managed.

### Example: AI Application Database

| user_id | name | model | tokens_used |
|---:|---|---|---:|
| 101 | Akshit | GPT | 1500 |
| 102 | Rahul | Llama | 2500 |
| 103 | Priya | Gemini | 1200 |

---

# 3. DBMS (Database Management System)

A DBMS is software used to create, store, retrieve, update and manage databases.

### Responsibilities

- Data storage and retrieval
- Data security
- Access control
- Backup and recovery
- Concurrency management
- Data integrity

### Examples

- PostgreSQL
- MySQL
- MongoDB
- SQLite
- Oracle Database

### Types of DBMS

| Type | Data Structure | Example |
|---|---|---|
| Relational | Tables | PostgreSQL |
| Document | Documents | MongoDB |
| Key-value | Key-value pairs | Redis |
| Graph | Nodes and relationships | Neo4j |
| Wide-column | Column families | Cassandra |

---

# 4. RDBMS (Relational Database Management System)

An RDBMS is a type of DBMS that manages data using the relational model, typically represented through tables containing rows and columns.

Relationships between tables are commonly established using primary and foreign keys.

## 4.1 Basic Terminology

| Term | Meaning |
|---|---|
| Table / Relation | Collection of related records |
| Row / Tuple | Individual record |
| Column / Attribute | Individual data property |
| Schema | Logical organization of database objects |
| Primary Key | Uniquely identifies each row |
| Foreign Key | References a key in another or the same table |
| Constraint | Rule applied to data |
| NULL | Missing or unknown value |
| Query | Instruction to retrieve or manipulate data |

## 4.2 Example of Relational Data

### Users Table

| user_id (PK) | name |
|---:|---|
| 101 | Akshit |
| 102 | Rahul |

### Conversations Table

| chat_id (PK) | user_id (FK) | message |
|---:|---:|---|
| 1 | 101 | Explain AI |
| 2 | 101 | Explain RAG |
| 3 | 102 | Explain SQL |

### Relationship

```text
Users
    user_id (Primary Key)
         |
         | One-to-Many
         |
Conversations
    user_id (Foreign Key)
```

One user can have multiple conversations.

---

# 5. DBMS vs RDBMS

| Feature | DBMS | RDBMS |
|---|---|---|
| Meaning | Database management system | Relational database management system |
| Data model | Can use multiple models | Relational model |
| Storage | Documents, graphs, tables, etc. | Logical tables |
| Relationships | Depends on data model | Relational keys and constraints |
| Query language | Depends on system | Usually SQL |
| Examples | MongoDB, Redis, PostgreSQL | PostgreSQL, MySQL, Oracle |

**Important:** Every RDBMS is a DBMS, but every DBMS is not an RDBMS.

---

# 6. SQL (Structured Query Language)

SQL is a declarative programming language used to communicate with relational databases.

Declarative means specifying what result you want while the database determines how to execute the query.

### Basic Example

```sql
SELECT name, tokens_used
FROM users
WHERE tokens_used > 1000;
```

### SQL Command Categories

| Category | Full Form | Commands |
|---|---|---|
| DDL | Data Definition Language | CREATE, ALTER, DROP |
| DML | Data Manipulation Language | INSERT, UPDATE, DELETE |
| DQL | Data Query Language | SELECT |
| DCL | Data Control Language | GRANT, REVOKE |
| TCL | Transaction Control Language | COMMIT, ROLLBACK, SAVEPOINT |

These are conventional learning categories. Some classifications include SELECT under DML.

---

# 7. PostgreSQL

PostgreSQL, commonly called **Postgres**, is an open-source object-relational database management system (ORDBMS).

It supports traditional relational operations alongside advanced data types, extensibility and complex queries.

### Key Features

- Open-source and free to use
- ACID transactions
- Advanced SQL queries
- JSON and JSONB support
- Arrays and custom data types
- Full-text search
- Advanced indexing
- Concurrent transaction handling
- Python integration
- Vector search through the `pgvector` extension

### PostgreSQL Default Connection Details

| Property | Common Value |
|---|---|
| Host | `localhost` |
| Port | `5432` |
| Administrative user | `postgres` |
| Maintenance database | `postgres` |
| Password | Configured during setup |

---

# 8. SQL vs PostgreSQL vs pgAdmin

| Technology | Purpose |
|---|---|
| SQL | Language used to query databases |
| PostgreSQL | Database management system |
| pgAdmin | Graphical PostgreSQL administration tool |
| psql | PostgreSQL command-line client |
| Psycopg | Python database adapter |
| SQLAlchemy | Python SQL toolkit and ORM |
| pgvector | PostgreSQL extension for vector search |

---

# 9. PostgreSQL Architecture

PostgreSQL follows a client-server architecture.

```text
Python / FastAPI / pgAdmin / psql
                |
           SQL Queries
                |
        PostgreSQL Server
                |
        Query Processing
                |
          Data Storage
```

### Database Object Hierarchy

```text
PostgreSQL Cluster
    └── Database
         └── Schema
              ├── Tables
              ├── Views
              ├── Indexes
              ├── Functions
              └── Sequences
```

- **Cluster:** Collection of databases managed by a PostgreSQL server instance.
- **Database:** Logical collection of database objects.
- **Schema:** Namespace organizing database objects.
- **Table:** Stores records in rows and columns.

---

# 10. Types of Relationships

| Relationship | Example |
|---|---|
| One-to-One (1:1) | User and user profile |
| One-to-Many (1:N) | User and conversations |
| Many-to-Many (M:N) | Documents and tags |

### Many-to-Many Example

```text
Documents
     |
Document_Tags
     |
    Tags
```

A junction table connects two tables in a many-to-many relationship.

---

# 11. ACID Properties

ACID properties help maintain reliable database transactions.

| Property | Meaning |
|---|---|
| Atomicity | All transaction operations succeed or all are rolled back |
| Consistency | Transactions maintain defined database integrity rules |
| Isolation | Concurrent transactions interact according to their isolation level |
| Durability | Committed changes survive failures under normal durability settings |

### AI Application Example

Suppose an AI application performs three database operations:

1. Save an AI response.
2. Record consumed tokens.
3. Deduct user credits.

These operations can be grouped into a transaction. If one fails, the database changes can be rolled back together.

---

# 12. SQL vs NoSQL

| Feature | SQL Databases | NoSQL Databases |
|---|---|---|
| Data model | Relational | Document, graph, key-value, etc. |
| Schema | Usually explicitly defined | Often flexible |
| Relationships | JOINs and foreign keys | Model-dependent |
| Transactions | Strong relational transaction support | Database-dependent |
| Scaling | Vertical and horizontal options | Often designed for distributed scaling |
| Examples | PostgreSQL, MySQL | MongoDB, Redis |

### AI Engineering Use Cases

| Requirement | Suitable Technology |
|---|---|
| User authentication records | PostgreSQL |
| Chat history | PostgreSQL |
| Model configuration | PostgreSQL JSONB |
| API usage analytics | PostgreSQL |
| Embedding storage | PostgreSQL + pgvector |
| Response caching | Redis |
| Knowledge graphs | Neo4j |
| Large document files | Object storage |

---

# 13. Basic Practical SQL Example

You can execute these queries after completing PostgreSQL installation.

## Create Table

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    tokens_used INT DEFAULT 0
        CHECK (tokens_used >= 0)
);
```

## Insert Data

```sql
INSERT INTO users (user_id, name, tokens_used)
VALUES
    (101, 'Akshit', 1500),
    (102, 'Rahul', 2500),
    (103, 'Priya', 1200);
```

## Retrieve Data

```sql
SELECT *
FROM users
ORDER BY user_id;
```

**Output**

| user_id | name | tokens_used |
|---:|---|---:|
| 101 | Akshit | 1500 |
| 102 | Rahul | 2500 |
| 103 | Priya | 1200 |

## Filter Data

```sql
SELECT name, tokens_used
FROM users
WHERE tokens_used > 1400
ORDER BY tokens_used DESC;
```

**Output**

| name | tokens_used |
|---|---:|
| Rahul | 2500 |
| Akshit | 1500 |

## Calculate Total Token Usage

```sql
SELECT SUM(tokens_used) AS total_tokens
FROM users;
```

**Output**

| total_tokens |
|---:|
| 5200 |

---

# 14. Practice Problems

## 🟢 Beginner

1. Define data, database, DBMS and RDBMS.
2. Explain the difference between SQL and PostgreSQL.
3. Identify rows, columns and primary keys in a student table.
4. Explain all three types of database relationships.
5. Give five real-world applications of PostgreSQL.

## 🟡 Intermediate

### Problem 6. Identify Relationships

Identify the relationship type between:

- Users and orders
- Students and courses
- Employees and employee profiles
- AI conversations and messages
- Documents and tags

### Problem 7. Database Design

Design tables for an AI chatbot application.

Required entities:

- Users
- Conversations
- Messages
- AI models
- Token usage

Identify:

- Table names
- Column names
- Primary keys
- Foreign keys
- Relationships

No SQL implementation is required yet.

## 🔴 Industry Problem

### Problem 8. AI SaaS Database Design

An AI platform supports:

- 10,000 users
- Multiple AI models
- Chat history
- Subscription plans
- Monthly token limits
- Document uploads
- API cost tracking

Determine:

1. Which tables are required?
2. Which columns should each table contain?
3. Which tables should be connected?
4. Where should JSONB be useful?
5. Which operations require transactions?
6. Which data should be stored outside PostgreSQL?

---

# 15. Interview Questions

1. What is the difference between DBMS and RDBMS?
2. Why is PostgreSQL called an object-relational database?
3. What is the difference between a database and a schema?
4. What is the difference between SQL and PostgreSQL?
5. What are primary and foreign keys?
6. Explain ACID properties with an example.
7. What is referential integrity?
8. What is the difference between SQL and NoSQL?
9. Why would you choose PostgreSQL for an AI application?
10. Can PostgreSQL store embeddings and JSON documents?

---


**Practice:** `01-introduction-practice.sql`

**Priority:** Understand relational concepts, keys, relationships and ACID fundamentals. Avoid spending hours memorizing database definitions. Most of your SQL learning should come from writing queries.
