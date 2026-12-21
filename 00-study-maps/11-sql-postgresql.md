

# SQL for Applied AI & Backend Engineering — Intermediate to Advanced Study Map

This study map covers SQL beyond basic queries and CRUD operations, focusing on analytical querying, relational modeling, query performance, transactions, and database patterns used in backend and AI-enabled applications. It is structured as a clean reference roadmap for learners building production-ready systems.

---

## 1. Joins, Set Operations & Subqueries

* **Relational Joins:** `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`, `CROSS JOIN`, and self-joins, along with handling duplicate rows from one-to-many relationships.
* **Set Operators:** `UNION` vs. `UNION ALL`, `INTERSECT`, and `EXCEPT` (`MINUS`), including column count, type compatibility, and deduplication behavior.
* **Subqueries & CTEs:** Scalar, single-row, and multi-row subqueries (`IN`, `NOT IN`, `EXISTS`, `NOT EXISTS`), correlated subqueries, Common Table Expressions (`WITH`), and recursive CTEs for hierarchical or graph-like data.

---

## 2. Aggregations & Window Functions

* **Grouped Aggregations:** `GROUP BY`, `HAVING` vs. `WHERE`, `COUNT(DISTINCT ...)`, conditional aggregation (`CASE WHEN` inside aggregates), and `GROUPING SETS` / `ROLLUP` / `CUBE`.
* **Window Function Fundamentals:** `OVER (PARTITION BY ... ORDER BY ...)` and how window functions compute metrics without collapsing rows.
* **Ranking & Offset Functions:** `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `NTILE()`, `LAG()`, `LEAD()`, `FIRST_VALUE()`, and `LAST_VALUE()`.
* **Frame Specifications:** Understanding `ROWS` vs. `RANGE` frames (such as `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` or rolling windows) and tie-breaking in `ORDER BY`.

---

## 3. Data Modeling, Constraints & Normalization

* **Normalization & Denormalization:** First, second, and third normal forms (1NF, 2NF, 3NF), foreign keys, junction tables for many-to-many relationships, and deliberate denormalization for read performance or analytics.
* **Integrity Constraints:** `PRIMARY KEY`, `FOREIGN KEY` actions (`ON DELETE CASCADE`, `RESTRICT`, `SET NULL`), `UNIQUE`, `NOT NULL`, and `CHECK` constraints.
* **Data Types & JSON/Semi-Structured Data:** Choosing accurate types for money/decimals (`NUMERIC`/`DECIMAL`), timestamps with time zones (`TIMESTAMPTZ`), arrays, UUIDs, and JSON/JSONB querying/indexing patterns.

---

## 4. Indexing & Query Performance

* **Execution Plans:** Reading query plans (`EXPLAIN` / `EXPLAIN ANALYZE`), sequential scans vs. index scans/index-only scans, nested loops vs. hash joins vs. merge joins, and spotting row-estimate mismatches.
* **Index Types & Design:** B-tree indexes, composite indexes and column ordering (left-prefix rule), partial indexes, expression indexes, and covering indexes.
* **Query Tuning:** Avoiding non-SARGable predicates (wrapping indexed columns in functions), `SELECT *` overhead, over-fetching (`LIMIT` and pagination strategies like keyset vs. offset), and index write/maintenance trade-offs.

---

## 5. Transactions, Concurrency & Locking

* **ACID & Isolation Levels:** Atomicity, Consistency, Isolation, Durability; Read Uncommitted, Read Committed, Repeatable Read, and Serializable isolation levels.
* **Concurrency Anomalies:** Dirty reads, non-repeatable reads, phantom reads, and write skew/lost updates.
* **Locking & Upserts:** Row-level vs. table-level locks, deadlocks and prevention, `SELECT ... FOR UPDATE` / `SKIP LOCKED` (e.g., job/task queues), and atomic upserts (`INSERT ... ON CONFLICT`).

---

## 6. Views, Stored Logic & Database Operations

* **Views & Materialized Views:** Standard views for query encapsulation and materialized views with scheduled refreshes for heavy aggregations.
* **Functions, Procedures & Triggers:** User-defined SQL/procedural functions, stored procedures, and triggers for auditing or derived invariants.
* **Migrations & Backup/Restore Basics:** Schema migrations, safe column additions/backfills, and backups/dumps.

---

## 7. Applied AI & Analytics SQL Patterns

* **Analytical & Funnel Queries:** Cohort retention, sessionization, time-series rolling metrics, top-N per group with `ROW_NUMBER()`, and handling `NULL`s cleanly.
* **Application & AI Metadata Storage:** Modeling users, sessions, conversation turns, document chunks, ingestion jobs, evaluation runs, and cost/latency telemetry alongside relational entities.
* **Vector & Hybrid Search Basics:** Understanding pgvector / similarity search concepts, metadata pre-filtering vs. post-filtering, and combining structured filters with semantic retrieval.

---

## Practical Tips & Best Practices

* **Always Inspect `EXPLAIN ANALYZE` Before Tuning:** Measure actual execution time, row counts, and scan types rather than guessing which index or rewrite will help.
* **Watch Out for `NULL` Traps in `NOT IN` and Joins:** A single `NULL` inside a `NOT IN` subquery list can cause zero rows to match; prefer `NOT EXISTS` or filter out `NULL`s explicitly.
* **Deduplicate Before Joining One-to-Many Tables:** Joining multiple one-to-many tables directly can multiply rows and inflate `SUM()` or `COUNT()` aggregates.
* **Use `UNION ALL` When Duplicates Are Expected or Impossible:** Avoid the sorting/hashing overhead of `UNION` unless deduplication is actually required.
* **Design Composite Indexes Around Equality, Range, and Sort Columns:** Put exact-match filter columns first, range conditions next, and `ORDER BY` columns thoughtfully to minimize sorting and scans.
* **Keep Transactions Short and Deterministic:** Never hold open database transactions across slow external network or LLM API calls, and acquire locks in a consistent order to prevent deadlocks.
* **Use `TIMESTAMPTZ` for Event Timestamps:** Store timestamps in UTC or timezone-aware types so logs, metrics, and schedules remain consistent across regions.
* **Test Edge Cases in SQL Queries:** Always check empty result sets, `NULL` values, ties in ranking functions, and boundary dates when validating queries.