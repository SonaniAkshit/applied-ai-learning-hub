# 02. PostgreSQL Installation and pgAdmin Setup

## 1. Required Software

| Software | Purpose |
|---|---|
| PostgreSQL | Database server |
| pgAdmin 4 | Graphical database management |
| psql | Command-line SQL client |
| Stack Builder | Optional extensions and drivers |

We'll use **PostgreSQL + pgAdmin 4 on Windows 11** for our SQL practice.

---

## 2. PostgreSQL Installation

### Step 1. Download PostgreSQL

**Official download:** [PostgreSQL for Windows](https://www.postgresql.org/download/windows/)

- Click **Download the installer**.
- Select the latest stable PostgreSQL version.
- Choose Windows x86-64.
- Download and execute the installer.

The Windows installer includes PostgreSQL Server, pgAdmin and Stack Builder. [postgresql.org](https://www.postgresql.org/download/windows/?utm_source=chatgpt.com)

### Step 2. Installation Directory

Keep the default installation directory.

```text
C:\Program Files\PostgreSQL\<version>\
```

### Step 3. Select Components

| Component | Selection |
|---|---|
| PostgreSQL Server | ✅ Required |
| pgAdmin 4 | ✅ Required for our workflow |
| Command Line Tools | ✅ Recommended |
| Stack Builder | Optional |

### Step 4. Data Directory

Keep the default data directory.

PostgreSQL stores its database files here.

### Step 5. Set Password

Create a strong password for the `postgres` administrative user.

Save it securely. You will need it when connecting through pgAdmin and psql.

### Step 6. Port Configuration

```text
5432
```

Keep the default port unless another application is already using it.

### Step 7. Advanced Options

Select the default locale and continue installation.

The default PostgreSQL port is 5432, and the installer uses the operating system locale by default. [EDB Docs](https://www.enterprisedb.com/docs/supported-open-source/postgresql/installing/windows/?utm_source=chatgpt.com)

### Step 8. Finish Installation

Uncheck **Launch Stack Builder** if prompted. We don't need additional extensions for this lesson.

---

# 3. pgAdmin Setup

## 3.1 Open pgAdmin

1. Open Windows Start Menu.
2. Search for **pgAdmin 4**.
3. Launch the application.
4. Set a pgAdmin master password if prompted.
5. Expand **Servers** in the left sidebar.
6. Select your PostgreSQL server.
7. Enter the PostgreSQL password created during installation.

### Connection Details

| Property | Value |
|---|---|
| Server name | Local PostgreSQL |
| Host | `localhost` |
| Port | `5432` |
| Maintenance database | `postgres` |
| Username | `postgres` |
| Password | Your installation password |

If the server is missing, right-click **Servers → Register → Server**, then enter these connection details.

**Note:** The pgAdmin master password and PostgreSQL database password serve different purposes.

---

# 4. Create Your First Database

We'll use a dedicated database throughout our SQL learning.

**Database name:** `ai_engineering`

### Method 1. Using pgAdmin GUI

1. Expand **Servers → PostgreSQL**.
2. Right-click **Databases**.
3. Select **Create → Database**.
4. Enter `ai_engineering`.
5. Select `postgres` as owner for local practice.
6. Click **Save**.

### Method 2. Using SQL

Alternatively, open Query Tool on the existing `postgres` database and execute:

```sql
CREATE DATABASE ai_engineering;
```

Use either method once.

### Expected Structure

```text
Servers
    └── PostgreSQL
         └── Databases
              ├── postgres
              └── ai_engineering
                   └── Schemas
                        └── public
                             ├── Tables
                             ├── Views
                             ├── Functions
                             └── Sequences
```

---

# 5. Using Query Tool

1. Right-click `ai_engineering`.
2. Select **Query Tool**.
3. Write your SQL queries.
4. Execute using the toolbar or keyboard shortcut.

### Important Shortcuts

| Shortcut | Purpose |
|---|---|
| `F5` | Execute script |
| `Alt + F5` | Execute current query |
| `F7` | Explain query |
| `Shift + F7` | Explain Analyze | :chatgpt-content-reference{index="2"}


---

# 6. Verify PostgreSQL Installation

## 6.1 Check PostgreSQL Version

```sql
SELECT version();
```

## 6.2 Check Current Database

```sql
SELECT current_database();
```

**Expected output**

```text
ai_engineering
```

## 6.3 Check Current User

```sql
SELECT current_user;
```

```text
postgres
```

## 6.4 Check Current Schema

```sql
SELECT current_schema();
```

```text
public
```

## 6.5 Check Server Port

```sql
SHOW port;
```

```text
5432
```

## 6.6 Check Date and Time

```sql
SELECT CURRENT_DATE, CURRENT_TIMESTAMP;
```

## 6.7 Check Database Timezone

```sql
SHOW timezone;
```

## 6.8 Complete Connection Verification

```sql
SELECT
    current_database() AS database_name,
    current_user AS username,
    current_schema() AS schema_name,
    inet_server_port() AS port,
    CURRENT_TIMESTAMP AS connected_at;
```

---

# 7. First Practical SQL Program

## Create Table

```sql
CREATE TABLE ai_models (
    model_id INT PRIMARY KEY,
    model_name VARCHAR(100) NOT NULL,
    accuracy NUMERIC(5,2),
    latency_ms INT,
    is_active BOOLEAN DEFAULT TRUE
);
```

## Insert Sample Data

The following values are fictional practice metrics.

```sql
INSERT INTO ai_models
    (model_id, model_name, accuracy, latency_ms)
VALUES
    (1, 'Model_A', 95.50, 120),
    (2, 'Model_B', 92.30, 180),
    (3, 'Model_C', 89.70, 250);
```

## Retrieve Data

```sql
SELECT *
FROM ai_models
ORDER BY model_id;
```

**Expected output**

| model_id | model_name | accuracy | latency_ms | is_active |
|---:|---|---:|---:|---|
| 1 | Model_A | 95.50 | 120 | true |
| 2 | Model_B | 92.30 | 180 | true |
| 3 | Model_C | 89.70 | 250 | true |

## Filter High-Accuracy Models

```sql
SELECT model_name, accuracy
FROM ai_models
WHERE accuracy >= 90
ORDER BY accuracy DESC;
```

| model_name | accuracy |
|---|---:|
| Model_A | 95.50 |
| Model_B | 92.30 |

---

# 8. PostgreSQL Command Line (psql)

Open **SQL Shell (psql)** from the Windows Start Menu.

Enter the following connection details.

```text
Server: localhost
Database: ai_engineering
Port: 5432
Username: postgres
Password: Your password
```

### Important psql Commands

| Command | Purpose |
|---|---|
| `\l` | List databases |
| `\c ai_engineering` | Connect to database |
| `\dt` | List visible tables |
| `\d ai_models` | Describe table |
| `\dn` | List schemas |
| `\du` | List roles |
| `\conninfo` | Show connection information |
| `\q` | Exit psql |

These backslash commands are specific to psql. Use standard SQL queries inside pgAdmin Query Tool.

### Verify Through PowerShell

```powershell
psql --version
```

```powershell
psql -U postgres -h localhost -p 5432 -d ai_engineering
```

If `psql` is unrecognized, add the installed PostgreSQL `bin` directory to Windows PATH and reopen PowerShell.

---

# 9. Common Installation Errors

| Error | Solution |
|---|---|
| Connection refused | Check PostgreSQL Windows service |
| Password authentication failed | Verify username and password |
| Port already in use | Choose an available port |
| Server missing in pgAdmin | Register server manually |
| `psql` not recognized | Add PostgreSQL `bin` directory to PATH |
| Database already exists | Connect to the existing database |
| Table not visible | Refresh Tables and verify database/schema |
| Relation does not exist | Check table name and current schema |

### Check PostgreSQL Windows Service

Press `Windows + R` and enter:

```text
services.msc
```

Find the PostgreSQL service and confirm its status is **Running**.

---

# 10. Production Best Practices

- Use lowercase `snake_case` naming conventions.
- Create separate databases for independent projects.
- Use dedicated, limited-privilege database users for applications.
- Avoid using the `postgres` superuser in production applications.
- Keep database passwords outside source code.
- Never commit credentials to GitHub.
- Save SQL queries in `.sql` files.

---

# 11. Practice Problems

### 🟢 Beginner

1. Install PostgreSQL and pgAdmin.
2. Create the `ai_engineering` database.
3. Display the PostgreSQL version.
4. Display the current database, username and schema.
5. Display the current timestamp and server port.
6. Create the `ai_models` table.
7. Insert five additional model records.

### 🟡 Intermediate

8. Retrieve models with accuracy above 93%.
9. Retrieve models with latency below 200 milliseconds.
10. Retrieve models sorted by highest accuracy.
11. Display only model names and latency.
12. Connect to the same database using psql.
13. List all visible tables using psql.

### Practical Challenge

Create another table named `llm_requests`.

| Column | Data Type |
|---|---|
| request_id | INT, Primary Key |
| model_name | VARCHAR(100) |
| input_tokens | INT |
| output_tokens | INT |
| response_time_ms | INT |
| success | BOOLEAN |

Insert 10 sample records and retrieve:

- All successful requests.
- All failed requests.
- Requests using more than 1,000 input tokens.
- Requests taking longer than 500 milliseconds.

---

# 12. Interview Questions

1. What is the difference between PostgreSQL and pgAdmin?
2. What is the default PostgreSQL port?
3. What is psql?
4. What is the purpose of the `postgres` user?
5. What is localhost?
6. What is the default public schema?
7. What happens when you close pgAdmin?
8. Why should applications avoid using a database superuser?

---

**Practice:** `02-postgresql-setup-practice.sql`
