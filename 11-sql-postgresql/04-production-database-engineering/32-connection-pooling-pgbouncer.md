# 32. Database Connection Pooling and PgBouncer

**Module 04 — Production Database Engineering**

## 1. What is Connection Pooling?

Connection pooling maintains a collection of reusable database connections instead of establishing a new connection for every request.

**Benefits**

- Reduces connection overhead.
- Improves API response time.
- Controls database resource consumption.
- Supports more concurrent application requests.

**AI engineering example:** An AI application receives 1,000 concurrent requests. A connection pool can allow them to share 20 database connections, with excess requests waiting for availability.

## 2. Without vs With Connection Pooling

| Without Pooling | With Pooling |
|---|---|
| Creates new connections repeatedly | Reuses existing connections |
| Higher connection overhead | Lower connection overhead |
| Higher risk of connection exhaustion | Controlled connection usage |
| Difficult to manage concurrency | Easier to manage concurrency |

## 3. Check PostgreSQL Connections

### Maximum Connections

```sql
SHOW max_connections;
```

### Current Client Connections

```sql
SELECT COUNT(*)
FROM pg_stat_activity
WHERE backend_type = 'client backend';
```

### Monitor Connection States

```sql
SELECT
    datname,
    usename,
    state,
    COUNT(*)
FROM pg_stat_activity
WHERE backend_type = 'client backend'
GROUP BY datname, usename, state;
```

| State | Meaning |
|---|---|
| active | Executing a query |
| idle | Waiting for another query |
| idle in transaction | Transaction remains open while waiting |

## 4. What is PgBouncer?

PgBouncer is a lightweight external connection pooler for PostgreSQL.

It sits between applications and PostgreSQL, managing and reusing database connections.

| Service | Common Port |
|---|---:|
| PostgreSQL | 5432 |
| PgBouncer | 6432 |

## 5. PgBouncer Pooling Modes

| Mode | Connection Released | Use Case |
|---|---|---|
| Session | Client disconnects | Session-dependent applications |
| Transaction | Transaction completes | REST APIs and AI applications |
| Statement | Statement completes | Independent queries |

**Transaction pooling** is a useful starting point for stateless AI APIs.

It does not reliably preserve session-specific state between transactions. Statement pooling disallows multi-statement transactions. [pgbouncer.org](https://www.pgbouncer.org/features.html?utm_source=chatgpt.com)

## 6. PgBouncer Configuration

Example configuration file `pgbouncer.ini` for a local practice environment with PgBouncer already installed.

```ini
[databases]
ai_engineering = host=127.0.0.1 port=5432 dbname=ai_engineering

[pgbouncer]
listen_addr = 127.0.0.1
listen_port = 6432

auth_type = scram-sha-256
auth_file = userlist.txt

pool_mode = transaction
max_client_conn = 100
default_pool_size = 10
reserve_pool_size = 2
```

Configure `userlist.txt` with valid authentication credentials for your environment. Never commit credentials to GitHub.

### Important Parameters

| Parameter | Purpose |
|---|---|
| `pool_mode` | Connection reuse strategy |
| `max_client_conn` | Maximum client connections |
| `default_pool_size` | Normal server connection limit per database-user pool |
| `reserve_pool_size` | Additional connections available after a configured wait |
| `listen_port` | PgBouncer listening port |

Pool limits generally apply separately to each database-user combination. [pgbouncer.org](https://www.pgbouncer.org/config.html?utm_source=chatgpt.com)

## 7. Python Connection Pooling

Application-level pooling can also be implemented using Psycopg.

### Installation

```python
%pip install "psycopg[binary,pool]"
```

### Create Connection Pool

```python
import os
from psycopg_pool import ConnectionPool

pool = ConnectionPool(
    conninfo=os.environ["DATABASE_URL"],
    min_size=2,
    max_size=10,
    timeout=5
)
```

Set the `DATABASE_URL` environment variable before running the notebook.

Example URL format:

```text
postgresql://username:password@localhost:5432/ai_engineering
```

Use port `6432` when connecting through the configured PgBouncer instance.

### Execute Query

```python
def get_user_requests(user_id):
    with pool.connection() as conn:
        with conn.cursor() as cursor:
            cursor.execute(
                """
                SELECT model_name, tokens
                FROM ai_requests
                WHERE user_id = %s
                LIMIT 5
                """,
                (user_id,)
            )
            return cursor.fetchall()

print(get_user_requests(101))
```

The context manager automatically returns the connection to the pool and commits or rolls back the transaction as appropriate.

### Check Pool Statistics

```python
print(pool.get_stats())
```

### Close Pool

```python
pool.close()
```

Run this after completing all notebook exercises.

## 8. Practical — Test Concurrent Requests

Run this before closing the Python pool.

```python
from concurrent.futures import ThreadPoolExecutor
from time import perf_counter

def test_connection(request_id):
    with pool.connection() as conn:
        result = conn.execute(
            "SELECT pg_backend_pid(), pg_sleep(1)"
        ).fetchone()

        return request_id, result[0]

start = perf_counter()

with ThreadPoolExecutor(max_workers=20) as executor:
    results = list(executor.map(
        test_connection, range(20)
    ))

print("Requests:", len(results))
print("Backend IDs:", {r[1] for r in results})
print("Time:", round(perf_counter() - start, 2))
```

### Expected Behaviour

- 20 concurrent requests.
- Maximum 10 application pool connections.
- Remaining requests wait for available connections.
- Approximately two seconds or more with a warmed-up direct PostgreSQL pool.

## 9. Monitoring PgBouncer

Connect to the special `pgbouncer` administration database using an authorized monitoring account.

```sql
SHOW POOLS;
```

```sql
SHOW CLIENTS;
```

```sql
SHOW SERVERS;
```

```sql
SHOW STATS;
```

| Metric | Meaning |
|---|---|
| `cl_waiting` | Clients waiting for connections |
| `sv_active` | Server connections assigned to clients |
| `sv_idle` | Available idle server connections |
| `maxwait` | Longest current client wait |

These commands run in the PgBouncer administration console. [pgbouncer.org](https://www.pgbouncer.org/usage.html?utm_source=chatgpt.com)

## 10. Connection Leak

A connection leak occurs when an application fails to release a borrowed database connection.

### Incorrect

```python
conn = pool.getconn()
conn.execute("SELECT 1")
```

### Correct

```python
with pool.connection() as conn:
    conn.execute("SELECT 1")
```

Connection leaks can eventually exhaust the entire pool.

## 11. Production Best Practices

- Create one shared pool per application process.
- Configure connection timeouts.
- Keep transactions short.
- Monitor waiting requests.
- Store credentials in environment variables or secret managers.
- Avoid unnecessarily large connection pools.
- Release database connections before calling external LLM APIs.

### Important AI Engineering Example

**Incorrect approach**

```python
with pool.connection() as conn:
    data = fetch_data(conn)
    response = call_llm(data)
```

**Better approach**

```python
with pool.connection() as conn:
    data = fetch_data(conn)

response = call_llm(data)
```

An LLM response may take several seconds. Holding a database connection during that time unnecessarily reduces available pool capacity.

## 12. Practice Problems

### Easy

1. Check PostgreSQL's maximum connections.
2. Count active and idle connections.
3. Create a Python pool with five connections.
4. Execute ten queries using the same pool.
5. Display pool statistics.

### Intermediate

6. Simulate 50 concurrent database requests.
7. Compare execution time with and without pooling.
8. Configure a connection timeout.
9. Simulate connection pool exhaustion.
10. Configure PgBouncer transaction pooling.

### Advanced

11. Configure PgBouncer with a pool size of one and observe two competing client transactions.
12. Compare pool sizes of 5, 10 and 20 using the same workload.
13. Implement asynchronous connection pooling using `AsyncConnectionPool`.
14. Calculate maximum application connections for four FastAPI workers, each having a pool size of ten.
15. Design a chatbot backend that releases database connections before generating LLM responses.

## 13. Interview Questions

- What is connection pooling?
- Why is creating database connections expensive?
- What is PgBouncer?
- What are the three PgBouncer pooling modes?
- What is connection pool exhaustion?
- What is a connection leak?
- How do you determine the appropriate pool size?
- What is the difference between application-level and external connection pooling?
- Why should database connections be released before LLM API calls?

**Notes:** `32-connection-pooling-pgbouncer.md`

**SQL Practice:** `32-connection-monitoring.sql`

**Python Practice:** `32-connection-pooling-practice.ipynb`

**Configuration:** `pgbouncer.ini.example`
