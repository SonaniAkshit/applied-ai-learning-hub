# 33. Database Security, Roles, Permissions and RLS

**Module 04 — Production Database Engineering**

## 1. Database Security

Database security protects data from unauthorized access, modification and deletion.

| Concept | Purpose |
|---|---|
| Authentication | Verify identity |
| Authorization | Control access |
| Encryption | Protect data |
| Auditing | Track database activities |
| Row-Level Security | Restrict access to individual rows |

**AI engineering example:** User A must never access User B's private chatbot conversations.

## 2. Roles and Users

PostgreSQL uses roles to manage users and permissions.

### Create Role

```sql
CREATE ROLE ai_reader;
```

### Create User

```sql
CREATE USER ai_developer
WITH PASSWORD 'replace_with_secure_password';
```

### Assign Role

```sql
GRANT ai_reader TO ai_developer;
```

### View Roles

```sql
SELECT rolname, rolsuper, rolcanlogin
FROM pg_roles;
```

### ROLE vs USER

| Role | User |
|---|---|
| Cannot log in by default | Can log in by default |
| Useful for grouping permissions | Useful for authentication |
| `CREATE ROLE` | `CREATE USER` |

## 3. Role Attributes

| Attribute | Purpose |
|---|---|
| LOGIN | Allows login |
| NOLOGIN | Prevents login |
| SUPERUSER | Unrestricted database privileges |
| CREATEDB | Allows database creation |
| CREATEROLE | Allows role management |
| BYPASSRLS | Bypasses row-level security |

```sql
ALTER ROLE ai_reader NOLOGIN;
```

Avoid granting `SUPERUSER` or `BYPASSRLS` to application accounts.

## 4. GRANT — Give Permissions

```sql
GRANT CONNECT
ON DATABASE ai_engineering
TO ai_reader;
```

```sql
GRANT USAGE
ON SCHEMA public
TO ai_reader;
```

```sql
GRANT SELECT
ON TABLE ai_requests
TO ai_reader;
```

### Grant Multiple Permissions

```sql
GRANT SELECT, INSERT, UPDATE
ON ai_requests
TO ai_developer;
```

### Grant Access to Existing Tables

```sql
GRANT SELECT
ON ALL TABLES IN SCHEMA public
TO ai_reader;
```

## 5. REVOKE — Remove Permissions

```sql
REVOKE UPDATE
ON ai_requests
FROM ai_developer;
```

```sql
REVOKE DELETE
ON ai_requests
FROM ai_developer;
```

Permissions inherited from other roles may still provide access.

## 6. Types of Permissions

| Permission | Operation |
|---|---|
| SELECT | Read records |
| INSERT | Add records |
| UPDATE | Modify records |
| DELETE | Delete records |
| TRUNCATE | Remove all records |
| REFERENCES | Create foreign key references |
| EXECUTE | Execute functions or procedures |
| USAGE | Access objects within a schema |

## 7. Check User Permissions

```sql
SELECT *
FROM information_schema.role_table_grants
WHERE grantee = 'ai_reader';
```

```sql
SELECT has_table_privilege(
    'ai_reader',
    'ai_requests',
    'SELECT'
);
```

## 8. Principle of Least Privilege

Give each user only the permissions required to perform their work.

| Role | Permissions |
|---|---|
| Data Analyst | SELECT |
| AI Application | SELECT, INSERT, UPDATE |
| Reporting Service | SELECT |
| Migration Service | Required schema modification privileges |
| Database Administrator | Administrative privileges |

## 9. Row-Level Security (RLS)

RLS controls which individual rows a user can read, insert, update or delete.

**Real-world applications**

- Private chatbot conversations.
- Multi-tenant SaaS applications.
- User-specific documents.
- Private RAG knowledge bases.
- Organization-level data isolation.

## 10. Practical — Secure Chatbot Conversations

Run the following setup using a PostgreSQL administrator account in a practice database.

### Step 1 — Create Users

```sql
CREATE ROLE chat_user1;
CREATE ROLE chat_user2;
```

### Step 2 — Create Table

```sql
CREATE TABLE chat_history (
    id INT PRIMARY KEY,
    username TEXT DEFAULT CURRENT_USER NOT NULL,
    message TEXT NOT NULL
);
```

### Step 3 — Insert Records

```sql
INSERT INTO chat_history
VALUES
(1, 'chat_user1', 'Explain Python'),
(2, 'chat_user2', 'Explain SQL'),
(3, 'chat_user1', 'What is RAG?');
```

### Step 4 — Grant Permissions

```sql
GRANT USAGE ON SCHEMA public
TO chat_user1, chat_user2;

GRANT SELECT, INSERT, UPDATE, DELETE
ON chat_history
TO chat_user1, chat_user2;
```

### Step 5 — Enable RLS

```sql
ALTER TABLE chat_history
ENABLE ROW LEVEL SECURITY;
```

Once RLS is enabled, ordinary users receive no row access unless an applicable policy permits it. [postgresql.org](https://www.postgresql.org/docs/current/ddl-rowsecurity.html?utm_source=chatgpt.com)

### Step 6 — Create Security Policy

```sql
CREATE POLICY own_chat_policy
ON chat_history
FOR ALL
TO chat_user1, chat_user2
USING (username = CURRENT_USER)
WITH CHECK (username = CURRENT_USER);
```

| Clause | Purpose |
|---|---|
| USING | Controls access to existing rows |
| WITH CHECK | Validates inserted or updated rows |
| CURRENT_USER | Returns the current effective database role |

### Step 7 — Test User 1

```sql
SET ROLE chat_user1;

SELECT * FROM chat_history;
```

Expected output:

| id | username | message |
|---|---|---|
| 1 | chat_user1 | Explain Python |
| 3 | chat_user1 | What is RAG? |

```sql
RESET ROLE;
```

### Step 8 — Test User 2

```sql
SET ROLE chat_user2;

SELECT * FROM chat_history;
```

Expected output:

| id | username | message |
|---|---|---|
| 2 | chat_user2 | Explain SQL |

### Step 9 — Test Unauthorized Modification

```sql
UPDATE chat_history
SET message = 'Modified'
WHERE id = 1;
```

Expected output:

```text
UPDATE 0
```

User 2 cannot modify User 1's conversation.

```sql
RESET ROLE;
```

**Important:** Superusers and `BYPASSRLS` roles bypass RLS. Table owners normally bypass it too. Always test using restricted roles. [postgresql.org](https://www.postgresql.org/docs/current/ddl-rowsecurity.html?utm_source=chatgpt.com)

## 11. Manage RLS Policies

### View Policies

```sql
SELECT *
FROM pg_policies
WHERE tablename = 'chat_history';
```

### Force RLS for Table Owner

```sql
ALTER TABLE chat_history
FORCE ROW LEVEL SECURITY;
```

### Remove Policy

```sql
DROP POLICY own_chat_policy
ON chat_history;
```

### Disable RLS

```sql
ALTER TABLE chat_history
DISABLE ROW LEVEL SECURITY;
```

Run the last two examples only when intentionally removing the practice security configuration.

## 12. SQL Injection Prevention with Python

Always use parameterized queries for user-provided values.

### Incorrect

```python
query = f"SELECT * FROM users WHERE email = '{email}'"
cursor.execute(query)
```

### Correct

```python
cursor.execute(
    "SELECT * FROM users WHERE email = %s",
    (email,)
)

result = cursor.fetchone()
```

This separates user-provided values from SQL instructions.

## 13. Production Security Best Practices

- Use environment variables or secret managers.
- Never upload passwords or `.env` files to GitHub.
- Use parameterized queries.
- Enable TLS for network connections.
- Apply least privilege.
- Use separate development and production databases.
- Monitor database activity.
- Test authorization policies.
- Maintain encrypted backups.
- Never give an AI agent unrestricted database privileges.

**Important for AI applications:** When multiple application users share one pooled database role, `CURRENT_USER` alone cannot distinguish them. Production multi-tenant applications need a trusted, transaction-scoped user identity mechanism or another suitable authorization design.

## 14. Practice Problems

### Easy

1. Create a read-only role.
2. Create a database user.
3. Grant SELECT permission.
4. Revoke UPDATE permission.
5. Display all database roles.

### Intermediate

6. Create separate roles for developers and analysts.
7. Create a private chatbot history table.
8. Enable Row-Level Security.
9. Restrict users to their own conversations.
10. Test unauthorized INSERT and UPDATE operations.

### Advanced

11. Design a multi-tenant document management database.
12. Implement organization-level RLS.
13. Create a read-only database account for an AI SQL agent.
14. Implement secure parameterized queries using Psycopg.
15. Design a RAG database where users can retrieve only authorized documents.
16. Test whether connection pooling accidentally exposes another user's data.

## 15. Interview Questions

- What is authentication vs authorization?
- What is the difference between USER and ROLE?
- What is the principle of least privilege?
- What are GRANT and REVOKE?
- What is Row-Level Security?
- What is the difference between USING and WITH CHECK?
- Can a superuser bypass RLS?
- How do parameterized queries prevent SQL injection?
- How would you secure a multi-tenant AI application?
- How would you prevent an AI agent from accessing unauthorized data?

**Notes:** `33-database-security-roles-rls.md`

**SQL Practice:** `33-database-security-practice.sql`

**Python Practice:** `33-secure-database-queries.ipynb`