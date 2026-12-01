# 35. Python with PostgreSQL and CRUD Operations

**Module 05 — PostgreSQL with Python**

## 1. Python PostgreSQL Integration

Python connects with PostgreSQL using database adapters such as Psycopg.

**CRUD Operations**

| Operation | SQL Command | Purpose |
|---|---|---|
| Create | INSERT | Add records |
| Read | SELECT | Retrieve records |
| Update | UPDATE | Modify records |
| Delete | DELETE | Remove records |

## 2. Installation

```python
%pip install "psycopg[binary]" python-dotenv
```

## 3. Database Configuration

Create a `.env` file.

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ai_engineering
DB_USER=postgres
DB_PASSWORD=your_password
```

## 4. Database Connection

```python
import os
import psycopg
from dotenv import load_dotenv

load_dotenv()

def get_connection():
    return psycopg.connect(
        host=os.getenv("DB_HOST"),
        port=os.getenv("DB_PORT"),
        dbname=os.getenv("DB_NAME"),
        user=os.getenv("DB_USER"),
        password=os.getenv("DB_PASSWORD")
    )
```

### Test Connection

```python
with get_connection() as conn:
    print("Database connected successfully")
```

## 5. Create Table

```python
with get_connection() as conn:
    with conn.cursor() as cur:

        cur.execute("""
            CREATE TABLE IF NOT EXISTS users (
                id SERIAL PRIMARY KEY,
                name VARCHAR(100) NOT NULL,
                email VARCHAR(150) UNIQUE NOT NULL,
                age INT CHECK (age >= 0),
                created_at TIMESTAMP DEFAULT NOW()
            )
        """)
```

## 6. CREATE — Insert Records

```python
def create_user(name, email, age):

    with get_connection() as conn:
        with conn.cursor() as cur:

            cur.execute("""
                INSERT INTO users (name, email, age)
                VALUES (%s, %s, %s)
                RETURNING id
            """, (name, email, age))

            return cur.fetchone()[0]
```

```python
user_id = create_user(
    "Akshit",
    "akshit@example.com",
    22
)

print(user_id)
```

## 7. READ — Retrieve All Records

```python
def get_users():

    with get_connection() as conn:
        with conn.cursor() as cur:

            cur.execute("SELECT * FROM users ORDER BY id")

            return cur.fetchall()
```

```python
for user in get_users():
    print(user)
```

## 8. READ — Retrieve Single Record

```python
def get_user(user_id):

    with get_connection() as conn:
        with conn.cursor() as cur:

            cur.execute(
                "SELECT * FROM users WHERE id = %s",
                (user_id,)
            )

            return cur.fetchone()
```

```python
print(get_user(user_id))
```

## 9. UPDATE — Modify Record

```python
def update_user(user_id, age):

    with get_connection() as conn:
        with conn.cursor() as cur:

            cur.execute("""
                UPDATE users
                SET age = %s
                WHERE id = %s
            """, (age, user_id))

            return cur.rowcount
```

```python
print(update_user(user_id, 23))
```

## 10. DELETE — Remove Record

```python
def delete_user(user_id):

    with get_connection() as conn:
        with conn.cursor() as cur:

            cur.execute(
                "DELETE FROM users WHERE id = %s",
                (user_id,)
            )

            return cur.rowcount
```

```python
print(delete_user(user_id))
```

## 11. Bulk Insert

```python
users = [
    ("Rahul", "rahul@example.com", 24),
    ("Priya", "priya@example.com", 21),
    ("Amit", "amit@example.com", 25)
]
```

```python
with get_connection() as conn:
    with conn.cursor() as cur:

        cur.executemany("""
            INSERT INTO users (name, email, age)
            VALUES (%s, %s, %s)
            ON CONFLICT (email) DO NOTHING
        """, users)
```

## 12. Fetch Records as Dictionaries

```python
from psycopg.rows import dict_row

with get_connection() as conn:
    with conn.cursor(row_factory=dict_row) as cur:

        cur.execute("SELECT * FROM users")

        results = cur.fetchall()

        for row in results:
            print(row["name"])
```

Useful for FastAPI and JSON responses.

## 13. Exception Handling

```python
try:
    create_user("Rahul", "rahul@example.com", 24)

except psycopg.errors.UniqueViolation:
    print("Email already exists")

except psycopg.Error as error:
    print("Database error:", error)
```

## 14. Important Database Methods

| Method | Purpose |
|---|---|
| `connect()` | Establish connection |
| `cursor()` | Create SQL cursor |
| `execute()` | Execute SQL query |
| `executemany()` | Execute multiple parameter sets |
| `fetchone()` | Retrieve one record |
| `fetchmany(n)` | Retrieve n records |
| `fetchall()` | Retrieve remaining records |
| `rowcount` | Number of affected rows |
| `commit()` | Save changes |
| `rollback()` | Undo uncommitted changes |
| `close()` | Release resources |

## 15. Transaction Management

```python
conn = get_connection()

try:
    with conn.cursor() as cur:

        cur.execute("""
            UPDATE users
            SET age = age + 1
            WHERE age < 25
        """)

    conn.commit()

except psycopg.Error:
    conn.rollback()
    raise

finally:
    conn.close()
```

### Context Manager Behaviour

Using `with get_connection() as conn` automatically handles:

- Successful execution → Commit
- Unhandled exception → Rollback
- Block completion → Close connection

## 16. SQL Injection Prevention

### Incorrect

```python
query = f"SELECT * FROM users WHERE email = '{email}'"
```

### Correct

```python
query = "SELECT * FROM users WHERE email = %s"

cur.execute(query, (email,))
```

Always use parameterized queries for user-provided values.

## 17. Production Best Practices

- Store credentials in `.env`.
- Use parameterized queries.
- Use context managers.
- Implement exception handling.
- Validate input using Pydantic.
- Use connection pooling in production.
- Never commit database passwords to GitHub.
- Avoid loading large datasets with `fetchall()`.

## 18. Practice Problems

### Easy

1. Connect Python with PostgreSQL.
2. Create an `employees` table.
3. Insert five employees.
4. Retrieve all employees.
5. Search an employee by ID.
6. Update an employee's salary.
7. Delete an employee by ID.

### Intermediate

8. Insert 100 records using `executemany()`.
9. Search users by email.
10. Handle duplicate email errors.
11. Retrieve results as dictionaries.
12. Implement pagination.
13. Create a reusable CRUD class.
14. Implement transaction rollback.

### Advanced

15. Implement CRUD operations with Pydantic validation.
16. Implement bulk UPSERT using `ON CONFLICT`.
17. Add database logging.
18. Implement CRUD operations with connection pooling.
19. Write Pytest test cases for CRUD functions.
20. Implement soft deletion using an `is_deleted` column.

## 19. Mini Project — AI Chat History Manager

Build a Python application using Psycopg and PostgreSQL.

### Tables

| Table | Columns |
|---|---|
| users | id, name, email, created_at |
| conversations | id, user_id, title, created_at |
| messages | id, conversation_id, role, content, tokens, created_at |

### Features

- Register users.
- Create conversations.
- Store user and AI messages.
- Retrieve conversation history.
- Rename conversations.
- Delete conversations.
- Calculate total token consumption.
- Retrieve the latest ten messages.
- Handle database exceptions.

Use foreign keys and appropriate constraints.

## 20. Interview Questions

- What is Psycopg?
- What is a database cursor?
- What is CRUD?
- What is the difference between `execute()` and `executemany()`?
- What is the difference between commit and rollback?
- How do parameterized queries prevent SQL injection?
- Why use context managers?
- What is the purpose of `RETURNING`?
- How would you handle duplicate records?
- How would you implement production-ready CRUD operations?

```text
35-python-postgresql-crud/
├── README.md
├── 01-database-connection.ipynb
├── 02-crud-operations.ipynb
├── 03-transaction-exception-handling.ipynb
├── 04-practice-problems.ipynb
├── 05-ai-chat-history-manager.ipynb
├── schema.sql
├── .env.example
├── .gitignore
└── requirements.txt
```

**requirements.txt**

```text
psycopg[binary]
python-dotenv
```

**.gitignore**

```gitignore
.env
.venv/
__pycache__/
.ipynb_checkpoints/
```
