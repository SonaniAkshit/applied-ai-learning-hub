# 34. Database Backup, Restore and Recovery

**Module 04 — Production Database Engineering**

## 1. What is Database Backup?

A database backup is a copy of database data and structure used to recover from data loss, corruption or system failure.

**AI engineering use cases**

- Recover accidentally deleted conversations.
- Restore document embeddings.
- Recover training datasets.
- Protect user information.
- Recover after deployment failures.

## 2. Backup vs Restore vs Recovery

| Term | Meaning |
|---|---|
| Backup | Creating a copy of data |
| Restore | Loading data from a backup |
| Recovery | Returning the database to a consistent, usable state |
| Disaster Recovery | Restoring services after a major failure |

## 3. Types of Backups

| Backup Type | Description |
|---|---|
| Full Backup | Copies the complete dataset |
| Incremental Backup | Copies changes since a previous backup |
| Differential Backup | Copies changes since the last full backup |
| Logical Backup | Exports database objects and records |
| Physical Backup | Copies database storage files using a consistent backup method |
| Continuous Archiving | Continuously archives WAL files |

## 4. PostgreSQL Backup Tools

| Tool | Purpose |
|---|---|
| `pg_dump` | Backup a single database |
| `pg_dumpall` | Backup all databases and global objects |
| `pg_restore` | Restore archive-format backups |
| `psql` | Restore plain SQL backups |
| `pg_basebackup` | Create physical backups |

## 5. Backup Using pg_dump

Run the following commands in **PowerShell or Command Prompt**, assuming PostgreSQL command-line tools are available in PATH.

### Plain SQL Backup

```bash
pg_dump -U postgres -d ai_engineering -f backup.sql
```

### Custom Format Backup

```bash
pg_dump -U postgres -Fc -d ai_engineering -f backup.dump
```

### Backup a Specific Table

```bash
pg_dump -U postgres -d ai_engineering -t ai_requests -f requests.sql
```

### Schema-Only Backup

```bash
pg_dump -U postgres -d ai_engineering --schema-only -f schema.sql
```

### Data-Only Backup

```bash
pg_dump -U postgres -d ai_engineering --data-only -f data.sql
```

### Backup All Databases

```bash
pg_dumpall -U postgres -f all_databases.sql
```

`pg_dump` excludes cluster-wide objects such as roles and tablespaces. Use `pg_dumpall` when these are required. [postgresql.org](https://www.postgresql.org/docs/current/app-pgdump.html?utm_source=chatgpt.com)

## 6. Backup File Formats

| Format | Flag | Restore Tool |
|---|---|---|
| Plain SQL | `-Fp` | psql |
| Custom | `-Fc` | pg_restore |
| Directory | `-Fd` | pg_restore |
| TAR | `-Ft` | pg_restore |

Custom format is a good default for learning because it supports compression and selective restoration.

## 7. Restore Database

### Step 1 — Create a Separate Database

Run in pgAdmin Query Tool.

```sql
CREATE DATABASE ai_engineering_restore;
```

### Step 2 — Restore Custom Backup

Run in PowerShell.

```bash
pg_restore -U postgres -d ai_engineering_restore --exit-on-error backup.dump
```

### Alternative — Restore Plain SQL Backup

Use this on an empty database instead of the previous restore command.

```bash
psql -U postgres -d ai_engineering_restore -v ON_ERROR_STOP=1 -f backup.sql
```

### Step 3 — Verify Restored Data

Connect to `ai_engineering_restore` in pgAdmin.

```sql
SELECT COUNT(*)
FROM ai_requests;
```

```sql
SELECT
    COUNT(*) AS total_requests,
    SUM(tokens) AS total_tokens,
    MAX(created_at) AS latest_request
FROM ai_requests;
```

Compare these results with the original database at backup time.

## 8. Backup and Restore Using pgAdmin

### Backup

1. Right-click the database.
2. Select **Backup**.
3. Enter the filename.
4. Select **Custom** format.
5. Click **Backup**.

### Restore

1. Create a new empty database.
2. Right-click the new database.
3. Select **Restore**.
4. Select the backup file.
5. Click **Restore**.
6. Verify the restored records.

## 9. WAL — Write-Ahead Logging

PostgreSQL records database changes in WAL before writing the corresponding modified data pages to storage.

**Uses**

- Crash recovery.
- Transaction durability.
- Replication.
- Point-in-time recovery.

### Check WAL Configuration

```sql
SHOW wal_level;
```

```sql
SHOW archive_mode;
```

```sql
SHOW archive_command;
```

## 10. PITR — Point-in-Time Recovery

PITR allows recovery to a specific point in the past.

### Example

| Time | Event |
|---|---|
| 10:00 AM | Physical base backup completed |
| 10:30 AM | New AI conversations inserted |
| 11:00 AM | Important records accidentally deleted |
| 11:05 AM | Data loss discovered |

With a suitable base backup and uninterrupted WAL archive, the database can be recovered to 10:59 AM.

### Requirements

- Physical base backup.
- Continuous WAL archiving.
- Recovery configuration.
- Recovery target time.

A normal `pg_dump` backup alone cannot provide PITR. [postgresql.org](https://www.postgresql.org/docs/current/continuous-archiving.html?utm_source=chatgpt.com)

## 11. RPO and RTO

Two important disaster recovery metrics.

| Metric | Full Form | Meaning |
|---|---|---|
| RPO | Recovery Point Objective | Maximum acceptable data loss measured in time |
| RTO | Recovery Time Objective | Maximum acceptable service recovery time |

### Example

- **RPO = 5 minutes:** The business can tolerate losing up to five minutes of data.
- **RTO = 30 minutes:** The service should recover within thirty minutes.

## 12. Backup vs Replication

| Backup | Replication |
|---|---|
| Historical copies | Continuously synchronized copies |
| Data recovery | High availability |
| Can recover deleted records | Accidental deletions may propagate |
| Supports historical restoration | Supports failover |

**Important:** Replication cannot replace a backup strategy.

## 13. The 3-2-1 Backup Rule

- **3** copies of data, including the original.
- **2** different storage media.
- **1** copy stored off-site.

## 14. Production Best Practices

- Automate scheduled backups.
- Encrypt sensitive backups.
- Maintain off-site copies.
- Define retention policies.
- Monitor backup failures.
- Regularly test restoration.
- Document disaster recovery procedures.
- Never upload production database backups to GitHub.

### Recommended `.gitignore`

```gitignore
# Database backups
*.dump
*.backup
backups/
backup.sql
all_databases.sql
data.sql
requests.sql

# Credentials
.env
.pgpass
```

## 15. Practice Problems

### Easy

1. Create a plain SQL backup.
2. Create a custom-format backup.
3. Backup only the `ai_requests` table.
4. Export only the database schema.
5. Check the current WAL configuration.

### Intermediate

6. Restore a backup into a new database.
7. Compare original and restored record counts.
8. Compare SQL and custom backup file sizes.
9. Restore a specific table from a custom backup.
10. Measure backup and restoration time.

### Advanced

11. Automate daily backups using Python and `subprocess`.
12. Implement a seven-day backup retention policy in a practice directory.
13. Simulate accidental deletion in a disposable database and recover using a backup.
14. Design a disaster recovery strategy with a five-minute RPO.
15. Design a backup strategy for an AI application containing chat history, embeddings and uploaded documents.

## 16. Interview Questions

- What is the difference between logical and physical backups?
- What is the difference between `pg_dump` and `pg_dumpall`?
- What is WAL?
- What is point-in-time recovery?
- What is the difference between RPO and RTO?
- Why is replication insufficient as a backup strategy?
- How do you verify backup integrity?
- How would you recover accidentally deleted production data?
- How would you automate PostgreSQL backups using Python?

**Notes:** `34-backup-restore-recovery.md`

**SQL Practice:** `34-backup-recovery-practice.sql`

**Python Practice:** `34-automated-backup.ipynb`

**Configuration:** `.gitignore`