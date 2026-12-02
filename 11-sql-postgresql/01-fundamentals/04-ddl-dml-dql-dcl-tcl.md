# 04. DDL, DML, DQL, DCL and TCL

SQL commands are commonly classified into five categories based on their purpose.

## 1. Quick Overview

| Category | Full Form | Purpose | Commands |
|---|---|---|---|
| DDL | Data Definition Language | Define database structure | CREATE, ALTER, DROP, TRUNCATE |
| DML | Data Manipulation Language | Modify records | INSERT, UPDATE, DELETE, MERGE |
| DQL | Data Query Language | Retrieve records | SELECT |
| DCL | Data Control Language | Manage permissions | GRANT, REVOKE |
| TCL | Transaction Control Language | Manage transactions | BEGIN, COMMIT, ROLLBACK, SAVEPOINT |

These are conventional learning categories. Some classifications include SELECT within DML.

---

# 2. DDL — Data Definition Language

DDL commands create, modify and remove database structures.

## 2.1 CREATE

Creates a new database object.

```sql
CREATE SCHEMA IF NOT EXISTS practice;
```

```sql
CREATE TABLE practice.ai_models (
    model_id INT PRIMARY KEY,
    model_name VARCHAR(100) NOT NULL,
    accuracy NUMERIC(5,2),
    latency_ms INT,
    is_active BOOLEAN DEFAULT TRUE
);
```

## 2.2 ALTER

Modifies an existing database object's structure.

### Add Column

```sql
ALTER TABLE practice.ai_models
ADD COLUMN version VARCHAR(20);
```

### Rename Column

```sql
ALTER TABLE practice.ai_models
RENAME COLUMN version TO model_version;
```

### Change Data Type

```sql
ALTER TABLE practice.ai_models
ALTER COLUMN model_version TYPE TEXT;
```

### Drop Column

```sql
ALTER TABLE practice.ai_models
DROP COLUMN model_version;
```

### Rename Table

```sql
ALTER TABLE old_table
RENAME TO new_table;
```

## 2.3 TRUNCATE

Removes all records while preserving table structure.

```sql
TRUNCATE TABLE table_name;
```

Reset associated identity sequences:

```sql
TRUNCATE TABLE table_name RESTART IDENTITY;
```

## 2.4 DROP

Removes a database object, including its definition.

```sql
DROP TABLE IF EXISTS table_name;
```

```sql
DROP SCHEMA IF EXISTS schema_name;
```

**Remember:** PostgreSQL supports rolling back many DDL operations, including `CREATE TABLE`, `DROP TABLE` and `TRUNCATE`, when performed inside an uncommitted transaction. `CREATE DATABASE` and `DROP DATABASE` are exceptions.

---

# 3. DML — Data Manipulation Language

DML commands insert, modify and remove records within tables.

## 3.1 INSERT

### Insert Single Record

```sql
INSERT INTO practice.ai_models
    (model_id, model_name, accuracy, latency_ms)
VALUES
    (1, 'Model_A', 95.50, 120);
```

### Insert Multiple Records

```sql
INSERT INTO practice.ai_models
    (model_id, model_name, accuracy, latency_ms)
VALUES
    (2, 'Model_B', 89.50, 180),
    (3, 'Model_C', 92.00, 150),
    (4, 'Model_D', 85.00, 300),
    (5, 'Model_E', 97.50, 100);
```

## 3.2 UPDATE

Modifies existing records.

```sql
UPDATE practice.ai_models
SET accuracy = 91.50
WHERE model_id = 2;
```

### Update Multiple Columns

```sql
UPDATE practice.ai_models
SET
    accuracy = 93.00,
    latency_ms = 130
WHERE model_id = 3;
```

### Update Multiple Records

```sql
UPDATE practice.ai_models
SET is_active = FALSE
WHERE accuracy < 90;
```

## 3.3 DELETE

Removes selected records.

```sql
DELETE FROM practice.ai_models
WHERE model_id = 4;
```

### RETURNING Clause

PostgreSQL can return affected records directly.

```sql
UPDATE practice.ai_models
SET accuracy = 96.00
WHERE model_id = 1
RETURNING model_id, model_name, accuracy;
```

**Output**

| model_id | model_name | accuracy |
|---:|---|---:|
| 1 | Model_A | 96.00 |

`RETURNING` is useful when building APIs that need the updated or newly created record.

## 3.4 MERGE

Performs conditional inserts, updates or deletions based on matching records.

```sql
MERGE INTO practice.ai_models AS target
USING (
    VALUES (2, 'Model_B', 94.00)
) AS source(id, name, accuracy)

ON target.model_id = source.id

WHEN MATCHED THEN
    UPDATE SET accuracy = source.accuracy

WHEN NOT MATCHED THEN
    INSERT (model_id, model_name, accuracy)
    VALUES (source.id, source.name, source.accuracy);
```

**AI use case:** Synchronizing model evaluation results with an existing model registry.

---

# 4. DQL — Data Query Language

DQL retrieves information from a database using `SELECT`.

## 4.1 Retrieve All Columns

```sql
SELECT *
FROM practice.ai_models;
```

## 4.2 Retrieve Specific Columns

```sql
SELECT model_name, accuracy
FROM practice.ai_models;
```

## 4.3 Filter Records

```sql
SELECT model_name, accuracy
FROM practice.ai_models
WHERE accuracy >= 95;
```

## 4.4 Sort Records

```sql
SELECT model_name, accuracy
FROM practice.ai_models
ORDER BY accuracy DESC;
```

## 4.5 Limit Records

```sql
SELECT model_name, accuracy
FROM practice.ai_models
ORDER BY accuracy DESC
LIMIT 2;
```

## 4.6 Aggregate Data

```sql
SELECT
    COUNT(*) AS total_models,
    AVG(accuracy) AS average_accuracy,
    MAX(accuracy) AS best_accuracy,
    MIN(latency_ms) AS lowest_latency
FROM practice.ai_models;
```

### Important SELECT Clauses

| Clause | Purpose |
|---|---|
| SELECT | Choose columns |
| FROM | Specify table |
| WHERE | Filter rows |
| GROUP BY | Group records |
| HAVING | Filter groups |
| ORDER BY | Sort results |
| LIMIT | Restrict result count |
| OFFSET | Skip records |
| DISTINCT | Remove duplicate result rows |

---

# 5. DCL — Data Control Language

DCL manages database permissions and access control.

## 5.1 Create a Practice Role

```sql
CREATE ROLE ai_reader;
```

This creates a role without login permission by default.

## 5.2 GRANT

Provides privileges to a role.

### Allow Schema Access

```sql
GRANT USAGE ON SCHEMA practice
TO ai_reader;
```

### Provide Read Permission

```sql
GRANT SELECT ON practice.ai_models
TO ai_reader;
```

### Provide Multiple Permissions

```sql
GRANT SELECT, INSERT, UPDATE
ON practice.ai_models
TO ai_reader;
```

## 5.3 REVOKE

Removes previously granted privileges.

```sql
REVOKE INSERT, UPDATE
ON practice.ai_models
FROM ai_reader;
```

### Check Permissions

```sql
SELECT has_table_privilege(
    'ai_reader',
    'practice.ai_models',
    'SELECT'
);
```

**Expected output**

```text
true
```

### Common Database Privileges

| Privilege | Permission |
|---|---|
| SELECT | Read records |
| INSERT | Add records |
| UPDATE | Modify records |
| DELETE | Remove records |
| TRUNCATE | Remove all table records |
| USAGE | Access schema objects by name |
| CREATE | Create permitted objects |
| EXECUTE | Execute functions or procedures |
| CONNECT | Connect to a database |

### Production Example

| Role | Recommended Access |
|---|---|
| Data Analyst | SELECT |
| AI Retrieval Agent | SELECT on approved data |
| Backend Application | Required CRUD permissions |
| Data Ingestion Service | INSERT and required UPDATE |
| Database Administrator | Administrative permissions |

**Principle of least privilege:** Give each application only the permissions required for its responsibilities.

This is particularly important when developing AI agents that generate SQL queries.

---

# 6. TCL — Transaction Control Language

A transaction is a group of database operations treated as a single logical unit.

## 6.1 BEGIN

Starts a transaction.

```sql
BEGIN;
```

## 6.2 COMMIT

Permanently saves transaction changes.

```sql
BEGIN;

UPDATE practice.ai_models
SET accuracy = 98.00
WHERE model_id = 1;

COMMIT;
```

## 6.3 ROLLBACK

Discards uncommitted transaction changes.

```sql
BEGIN;

UPDATE practice.ai_models
SET accuracy = 10.00
WHERE model_id = 1;

ROLLBACK;
```

The previous accuracy remains unchanged.

## 6.4 SAVEPOINT

Creates a recovery point inside a transaction.

```sql
BEGIN;

UPDATE practice.ai_models
SET accuracy = 96.00
WHERE model_id = 1;

SAVEPOINT checkpoint_1;

UPDATE practice.ai_models
SET accuracy = 15.00
WHERE model_id = 2;

ROLLBACK TO SAVEPOINT checkpoint_1;

COMMIT;
```

### Execution Flow

```text
BEGIN
    ↓
Update Model 1 → 96.00
    ↓
SAVEPOINT
    ↓
Update Model 2 → 15.00
    ↓
ROLLBACK TO SAVEPOINT
    ↓
COMMIT
```

The first update is saved. The second update is discarded.

## 6.5 RELEASE SAVEPOINT

Removes a savepoint without rolling back its changes.

```sql
RELEASE SAVEPOINT checkpoint_1;
```

Execute this inside an active transaction containing that savepoint.

PostgreSQL savepoints allow partial rollback while preserving earlier transaction changes. [postgresql.org](https://www.postgresql.org/docs/current/tutorial-transactions.html?utm_source=chatgpt.com)

---

# 7. DELETE vs TRUNCATE vs DROP

**Important interview question.**

| Feature | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Category | DML | DDL | DDL |
| Removes records | Yes | Yes | Yes |
| Removes table structure | No | No | Yes |
| Supports WHERE | Yes | No | No |
| Removes selected rows | Yes | No | No |
| Resets identity | No | Optional | Removes associated objects |
| Performance for removing all rows | Generally slower | Generally faster | Removes entire object |
| Rollback in PostgreSQL transaction | Yes | Yes | Yes, for tables |

```sql
DELETE FROM users WHERE user_id = 1;
```

```sql
TRUNCATE TABLE users;
```

```sql
DROP TABLE users;
```

**Common misconception:** PostgreSQL's `TRUNCATE` can be rolled back before the transaction commits. [postgresql.org](https://www.postgresql.org/docs/current/sql-truncate.html?utm_source=chatgpt.com)

---

# 8. Autocommit

When autocommit is enabled, successful statements outside explicit transaction blocks are committed individually.

```sql
UPDATE practice.ai_models
SET accuracy = 80
WHERE model_id = 1;
```

If this statement has already committed, a later `ROLLBACK` cannot undo it.

### Safer Update Workflow

```sql
BEGIN;

SELECT *
FROM practice.ai_models
WHERE model_id = 1;

UPDATE practice.ai_models
SET accuracy = 99
WHERE model_id = 1
RETURNING *;

ROLLBACK;
```

Use `COMMIT` instead of `ROLLBACK` after verifying changes you intend to retain.

---

# 9. Practical AI Implementation

## AI Credit Management System

Suppose an AI application deducts 10 credits whenever a user generates a response.

Use a temporary table for this exercise. It disappears when the database session ends.

### Step 1. Create Table — DDL

```sql
CREATE TEMP TABLE user_credits (
    user_id INT PRIMARY KEY,
    username VARCHAR(100),
    credits NUMERIC(10,2)
        NOT NULL CHECK (credits >= 0)
);
```

### Step 2. Insert Records — DML

```sql
INSERT INTO user_credits
VALUES
    (1, 'Akshit', 100),
    (2, 'Rahul', 50),
    (3, 'Priya', 5);
```

### Step 3. Retrieve Records — DQL

```sql
SELECT *
FROM user_credits
ORDER BY user_id;
```

| user_id | username | credits |
|---:|---|---:|
| 1 | Akshit | 100.00 |
| 2 | Rahul | 50.00 |
| 3 | Priya | 5.00 |

### Step 4. Deduct Credits — DML + TCL

```sql
BEGIN;

UPDATE user_credits
SET credits = credits - 10
WHERE user_id = 1
  AND credits >= 10
RETURNING *;

COMMIT;
```

**Output**

| user_id | username | credits |
|---:|---|---:|
| 1 | Akshit | 90.00 |

### Step 5. Test Insufficient Credits

```sql
UPDATE user_credits
SET credits = credits - 10
WHERE user_id = 3
  AND credits >= 10
RETURNING *;
```

**Expected result:** Zero rows updated.

The application should detect the empty result and reject the request.

### Step 6. Test Transaction Recovery

```sql
BEGIN;

TRUNCATE TABLE user_credits;

SELECT COUNT(*) FROM user_credits;

ROLLBACK;

SELECT COUNT(*) FROM user_credits;
```

| Operation | Record Count |
|---|---:|
| Before TRUNCATE | 3 |
| After TRUNCATE | 0 |
| After ROLLBACK | 3 |

---

# 10. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| UPDATE without WHERE | Verify target rows first |
| DELETE without WHERE | Add the intended condition |
| Using DROP to clear records | Use DELETE or TRUNCATE as appropriate |
| Expecting rollback after commit | Verify before committing |
| Forgetting schema names | Use schema-qualified tables |
| Granting unnecessary privileges | Follow least privilege |
| Using an administrative account in an AI application | Create a dedicated role |
| Leaving transactions open | Complete with COMMIT or ROLLBACK |

---

# 11. Practice Problems

## 🟢 Beginner

1. Create a schema named `training`.
2. Create a table named `training.students`.
3. Insert ten student records.
4. Add a new column named `email`.
5. Rename the column `name` to `full_name`.
6. Update the marks of one student.
7. Retrieve students scoring above 80.
8. Delete a selected student record.
9. Display the three highest-scoring students.
10. Count the remaining students.

## 🟡 Intermediate

### Problem 11. AI Model Registry

Create a table named `practice.model_registry`.

| Column | Data Type |
|---|---|
| model_id | INT |
| model_name | VARCHAR(100) |
| accuracy | NUMERIC(5,2) |
| latency_ms | INT |
| cost_per_request | NUMERIC(10,6) |
| is_active | BOOLEAN |

Perform the following:

- Insert eight different models.
- Update the accuracy of two models.
- Disable models with accuracy below 85%.
- Retrieve the three highest-accuracy active models.
- Delete models with latency above 1,000 ms.
- Add a `created_at` column.

### Problem 12. Role Management

Create three roles:

```text
ai_analyst
ai_backend
ai_reporting
```

Assign:

- Analyst — SELECT.
- Backend — SELECT, INSERT and UPDATE.
- Reporting — SELECT only.

Revoke UPDATE permission from the backend role and verify effective permissions.

### Problem 13. Transaction Management

Create a table containing five users with 100 credits each.

- Begin a transaction.
- Deduct 20 credits from the first user.
- Create a savepoint.
- Deduct 50 credits from the second user.
- Roll back to the savepoint.
- Commit the transaction.
- Verify all final balances.

---

## 🔴 Advanced

### Problem 14. Credit Transfer System

Transfer 50 credits from User A to User B.

Requirements:

- Check sufficient balance.
- Prevent negative balances.
- Verify both users exist.
- Perform both updates inside one transaction.
- Roll back if either operation fails.
- Maintain the same total credits before and after transfer.

### Problem 15. Transaction Recovery Challenge

Using a temporary table:

1. Insert five records.
2. Begin a transaction.
3. Delete two records.
4. Create a savepoint.
5. Truncate the table.
6. Roll back to the savepoint.
7. Check the record count.
8. Roll back the entire transaction.
9. Verify the original five records.

---

# 12. Interview Questions

1. Explain the five categories of SQL commands.
2. What is the difference between DDL and DML?
3. What is the difference between DELETE, TRUNCATE and DROP?
4. Can TRUNCATE be rolled back in PostgreSQL?
5. What happens when UPDATE is executed without WHERE?
6. What is the purpose of the RETURNING clause?
7. What is the difference between COMMIT and ROLLBACK?
8. What is a SAVEPOINT?
9. What is autocommit?
10. What is the difference between GRANT and REVOKE?
11. What is the purpose of MERGE?
12. How would you restrict an AI agent to read-only database access?
13. Why should credit deduction and usage recording share a transaction?

**Notes:** `04-ddl-dml-dql-dcl-tcl.md`

**Practice:** `04-sql-command-categories-practice.sql`


## Study Priority

| Topic | Priority |
|---|---|
| CREATE and ALTER | Very High |
| INSERT, UPDATE and DELETE | Very High |
| SELECT | Very High |
| DELETE vs TRUNCATE vs DROP | Very High |
| Transactions and rollback | Very High |
| RETURNING | High |
| SAVEPOINT | High |
| GRANT and REVOKE | High |
| MERGE | Medium |
