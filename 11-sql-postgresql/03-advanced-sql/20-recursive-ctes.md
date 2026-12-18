# 20. Recursive CTEs in PostgreSQL

**Module 03 — Advanced SQL**

## 1. What is a Recursive CTE?

A Recursive Common Table Expression is a CTE that references itself to process hierarchical or repetitive data.

It uses the `WITH RECURSIVE` keyword.

**AI use cases:**

- Knowledge graph traversal
- AI agent task dependencies
- Parent-child conversation history
- Hierarchical document retrieval
- Organizational structures
- Generating date sequences

---

# 2. Components of Recursive CTE

| Component | Purpose |
|---|---|
| Anchor Query | Defines the initial result |
| UNION ALL | Combines initial and recursive results |
| Recursive Query | References the CTE itself |
| Termination Condition | Stops recursion |

### Basic Syntax

```sql
WITH RECURSIVE cte_name AS (

    -- Anchor query
    SELECT initial_value

    UNION ALL

    -- Recursive query
    SELECT next_value
    FROM cte_name
    WHERE termination_condition
)

SELECT *
FROM cte_name;
```

---

# 3. Generate Numbers Using Recursion

```sql
WITH RECURSIVE numbers AS (

    SELECT 1 AS n

    UNION ALL

    SELECT n + 1
    FROM numbers
    WHERE n < 5
)

SELECT *
FROM numbers
ORDER BY n;
```

### Execution Flow

```text
Anchor     → 1
Iteration 1 → 2
Iteration 2 → 3
Iteration 3 → 4
Iteration 4 → 5
Condition  → FALSE
Stop
```

### Output

| n |
|---:|
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |

PostgreSQL evaluates recursive CTEs internally through repeated iterations.

---

# 4. Calculate Sum Using Recursive CTE

Calculate the sum of numbers from 1 to 10.

```sql
WITH RECURSIVE numbers AS (

    SELECT 1 AS n

    UNION ALL

    SELECT n + 1
    FROM numbers
    WHERE n < 10
)

SELECT SUM(n) AS total
FROM numbers;
```

```text
55
```

---

# 5. Factorial Using Recursive CTE

```sql
WITH RECURSIVE factorial AS (

    SELECT
        1 AS n,
        1::BIGINT AS result

    UNION ALL

    SELECT
        n + 1,
        result * (n + 1)

    FROM factorial
    WHERE n < 5
)

SELECT *
FROM factorial
ORDER BY n;
```

| n | result |
|---:|---:|
| 1 | 1 |
| 2 | 2 |
| 3 | 6 |
| 4 | 24 |
| 5 | 120 |

---

# 6. Hierarchical Data

Hierarchical data represents parent-child relationships across multiple levels.

### Example: AI Engineering Department

```text
CEO
 ├── CTO
 │    ├── AI Manager
 │    │    ├── AI Engineer
 │    │    └── ML Engineer
 │    └── Backend Engineer
 └── HR Manager
```

## 6.1 Create Practice Dataset

```sql
CREATE TABLE practice.employees (

    employee_id INT PRIMARY KEY,

    employee_name VARCHAR(100),

    designation VARCHAR(100),

    manager_id INT REFERENCES
        practice.employees(employee_id)
);
```

This is a **self-referencing foreign key**.

```sql
INSERT INTO practice.employees
VALUES
    (1, 'Raj',    'CEO',              NULL),
    (2, 'Amit',   'CTO',              1),
    (3, 'Priya',  'HR Manager',       1),
    (4, 'Rahul',  'AI Manager',       2),
    (5, 'Akshit', 'AI Engineer',      4),
    (6, 'Neha',   'ML Engineer',      4),
    (7, 'Karan',  'Backend Engineer', 2);
```

---

## 6.2 Retrieve Complete Employee Hierarchy

```sql
WITH RECURSIVE hierarchy AS (

    -- Anchor query
    SELECT
        employee_id,
        employee_name,
        designation,
        manager_id,
        1 AS level

    FROM practice.employees

    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive query
    SELECT
        e.employee_id,
        e.employee_name,
        e.designation,
        e.manager_id,
        h.level + 1

    FROM practice.employees AS e

    JOIN hierarchy AS h
        ON e.manager_id = h.employee_id
)

SELECT *
FROM hierarchy
ORDER BY level, employee_id;
```

### Expected Output

| ID | Employee | Designation | Manager ID | Level |
|---:|---|---|---:|---:|
| 1 | Raj | CEO | NULL | 1 |
| 2 | Amit | CTO | 1 | 2 |
| 3 | Priya | HR Manager | 1 | 2 |
| 4 | Rahul | AI Manager | 2 | 3 |
| 7 | Karan | Backend Engineer | 2 | 3 |
| 5 | Akshit | AI Engineer | 4 | 4 |
| 6 | Neha | ML Engineer | 4 | 4 |

### Important Condition

```sql
ON e.manager_id = h.employee_id
```

This finds employees reporting to each manager and continues searching for their subordinates.

---

# 7. Find All Employees Under a Manager

Retrieve everyone reporting directly or indirectly to the CTO.

```sql
WITH RECURSIVE subordinates AS (

    SELECT *
    FROM practice.employees
    WHERE employee_id = 2

    UNION ALL

    SELECT e.*

    FROM practice.employees AS e

    JOIN subordinates AS s
        ON e.manager_id = s.employee_id
)

SELECT employee_name, designation

FROM subordinates

WHERE employee_id <> 2

ORDER BY employee_id;
```

### Output

| Employee | Designation |
|---|---|
| Rahul | AI Manager |
| Akshit | AI Engineer |
| Neha | ML Engineer |
| Karan | Backend Engineer |

---

# 8. Find All Managers of an Employee

Traverse the hierarchy upward.

```sql
WITH RECURSIVE managers AS (

    SELECT
        employee_id,
        employee_name,
        manager_id,
        1 AS level

    FROM practice.employees

    WHERE employee_id = 5

    UNION ALL

    SELECT
        e.employee_id,
        e.employee_name,
        e.manager_id,
        m.level + 1

    FROM practice.employees AS e

    JOIN managers AS m
        ON e.employee_id = m.manager_id
)

SELECT *
FROM managers
ORDER BY level;
```

### Output

| Employee | Level |
|---|---:|
| Akshit | 1 |
| Rahul | 2 |
| Amit | 3 |
| Raj | 4 |

```text
AI Engineer → AI Manager → CTO → CEO
```

### Traversal Direction

| Direction | JOIN Condition |
|---|---|
| Top to bottom | `child.manager_id = parent.employee_id` |
| Bottom to top | `parent.employee_id = child.manager_id` |

---

# 9. Building Hierarchical Paths

Generate the complete reporting path for every employee.

```sql
WITH RECURSIVE hierarchy AS (

    SELECT
        employee_id,
        employee_name,
        employee_name::TEXT AS path

    FROM practice.employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.employee_id,
        e.employee_name,

        h.path || ' → ' || e.employee_name

    FROM practice.employees AS e

    JOIN hierarchy AS h
        ON e.manager_id = h.employee_id
)

SELECT employee_name, path
FROM hierarchy
ORDER BY employee_id;
```

### Sample Output

| Employee | Path |
|---|---|
| Raj | Raj |
| Amit | Raj → Amit |
| Rahul | Raj → Amit → Rahul |
| Akshit | Raj → Amit → Rahul → Akshit |
| Neha | Raj → Amit → Rahul → Neha |

**AI use case:** Generate document category paths for hierarchical RAG retrieval.

---

# 10. Generating Date Sequences

Generate dates for an entire week.

```sql
WITH RECURSIVE dates AS (

    SELECT DATE '2026-12-01' AS day

    UNION ALL

    SELECT day + 1

    FROM dates

    WHERE day < DATE '2026-12-07'
)

SELECT *
FROM dates
ORDER BY day;
```

### Output

```text
2026-12-01
2026-12-02
2026-12-03
2026-12-04
2026-12-05
2026-12-06
2026-12-07
```

## PostgreSQL Alternative: generate_series()

For simple number and date sequences, `generate_series()` is usually easier.

```sql
SELECT generate_series(1, 10);
```

```sql
SELECT day::DATE
FROM generate_series(
    TIMESTAMP '2026-12-01',
    TIMESTAMP '2026-12-07',
    INTERVAL '1 day'
) AS dates(day);
```

Useful for generating missing reporting dates in AI monitoring dashboards.

---

# 11. Preventing Infinite Recursion

A recursive query can run indefinitely when it encounters circular relationships.

### Example of Circular Dependency

```text
Task A → Task B → Task C → Task A
```

## Method 1. Limit Recursion Depth

```sql
WHERE h.level < 10
```

This limits how many hierarchy levels are processed.

## Method 2. Track Visited IDs

```sql
WITH RECURSIVE hierarchy AS (

    SELECT
        employee_id,
        employee_name,
        ARRAY[employee_id] AS visited

    FROM practice.employees
    WHERE employee_id = 1

    UNION ALL

    SELECT
        e.employee_id,
        e.employee_name,
        h.visited || e.employee_id

    FROM practice.employees AS e

    JOIN hierarchy AS h
        ON e.manager_id = h.employee_id

    WHERE NOT (e.employee_id = ANY(h.visited))
)

SELECT *
FROM hierarchy;
```

Already visited IDs are excluded from the current traversal path.

PostgreSQL also supports the `CYCLE` clause for recursive cycle detection.

---

# 12. UNION vs UNION ALL in Recursive CTEs

| Feature | UNION | UNION ALL |
|---|---|---|
| Duplicate elimination | Yes | No |
| Processing overhead | Generally higher | Generally lower |
| Preserves repeated paths | Not always | Yes |
| Cycle prevention | Can help with identical rows | Requires explicit handling |
| Common recursive usage | Unique reachability | Hierarchical traversal |

**Important:** `UNION` does not guarantee cycle prevention when recursive rows contain changing values such as depth or path.

---

# 13. Production AI Example — Agent Task Dependencies

Suppose an AI agent breaks a large task into several subtasks.

### Architecture

```text
Generate Research Report
    ├── Collect Documents
    │    ├── Search Documents
    │    └── Extract Content
    ├── Analyze Documents
    │    ├── Generate Embeddings
    │    └── Retrieve Context
    └── Generate Final Report
```

## Step 1. Create Task Table

```sql
CREATE TABLE practice.agent_tasks (

    task_id INT PRIMARY KEY,

    task_name TEXT NOT NULL,

    parent_task_id INT REFERENCES
        practice.agent_tasks(task_id),

    status TEXT NOT NULL,

    execution_time_ms INT
);
```

```sql
INSERT INTO practice.agent_tasks
VALUES
    (1, 'Research Report',       NULL, 'Running',   0),
    (2, 'Collect Documents',     1,    'Completed', 500),
    (3, 'Analyze Documents',     1,    'Running',   800),
    (4, 'Generate Final Report', 1,    'Pending',   0),
    (5, 'Search Documents',      2,    'Completed', 200),
    (6, 'Extract Content',       2,    'Completed', 300),
    (7, 'Generate Embeddings',   3,    'Completed', 450),
    (8, 'Retrieve Context',      3,    'Running',   350);
```

## Step 2. Retrieve Complete Task Hierarchy

```sql
WITH RECURSIVE task_tree AS (

    SELECT
        task_id,
        task_name,
        parent_task_id,
        status,
        1 AS depth,
        ARRAY[task_id] AS path

    FROM practice.agent_tasks

    WHERE parent_task_id IS NULL

    UNION ALL

    SELECT
        t.task_id,
        t.task_name,
        t.parent_task_id,
        t.status,
        tree.depth + 1,
        tree.path || t.task_id

    FROM practice.agent_tasks AS t

    JOIN task_tree AS tree
        ON t.parent_task_id = tree.task_id

    WHERE NOT (t.task_id = ANY(tree.path))
)

SELECT
    REPEAT('    ', depth - 1) || task_name
        AS task_hierarchy,

    status,
    depth

FROM task_tree

ORDER BY path;
```

### Expected Output

```text
Research Report             Running
    Collect Documents       Completed
        Search Documents    Completed
        Extract Content     Completed
    Analyze Documents       Running
        Generate Embeddings Completed
        Retrieve Context    Running
    Generate Final Report   Pending
```

This structure represents parent-child tasks. Workflows with multiple dependencies per task require an additional dependency table.

---

# 14. CTE vs Recursive CTE

| Feature | Normal CTE | Recursive CTE |
|---|---|---|
| Keyword | WITH | WITH RECURSIVE |
| Self-reference | No | Yes |
| Repeated evaluation | Not inherently | Yes |
| Termination condition | Generally unnecessary | Required for finite traversal |
| Main use | Query organization | Hierarchical processing |
| Example | Billing analytics | Knowledge graph traversal |

---

# 15. Common Mistakes

| Mistake | Correct Practice |
|---|---|
| Missing RECURSIVE keyword | Use WITH RECURSIVE |
| Missing termination condition | Define stopping logic |
| Incorrect JOIN direction | Verify parent-child relationships |
| Incompatible anchor and recursive types | Use explicit casting |
| Circular dependencies | Track visited IDs |
| Assuming output traversal order | Use explicit ORDER BY |
| Unnecessary recursive number generation | Use generate_series() |
| Summing parent and child execution durations | Check whether durations overlap |

---

# 16. Practice Problems

## 🟢 Beginner

1. Generate numbers from 1 to 100.
2. Generate even numbers from 2 to 50.
3. Generate odd numbers from 1 to 49.
4. Calculate the sum of the first 100 natural numbers.
5. Calculate the factorial of 7.
6. Generate the multiplication table of 12.
7. Generate the first 10 Fibonacci numbers.
8. Generate the next 30 calendar dates.

## 🟡 Intermediate

Using `practice.employees`:

9. Retrieve the complete employee hierarchy.
10. Find all employees reporting directly or indirectly to the CEO.
11. Find all managers of Akshit.
12. Calculate the maximum hierarchy depth.
13. Count employees at each hierarchy level.
14. Generate the complete reporting path of each employee.
15. Identify employees who have no subordinates.
16. Retrieve employees belonging to the AI Manager's department.

---

## 🔴 Advanced

### Problem 17. Hierarchical Document Retrieval

Create a document category table.

```sql
CREATE TABLE practice.categories (
    category_id INT PRIMARY KEY,
    category_name TEXT,
    parent_id INT REFERENCES
        practice.categories(category_id)
);
```

Build the following hierarchy:

```text
Artificial Intelligence
    ├── Machine Learning
    │    ├── Supervised Learning
    │    └── Unsupervised Learning
    ├── Deep Learning
    │    ├── CNN
    │    └── Transformers
    └── Generative AI
         ├── RAG
         └── AI Agents
```

Retrieve:

- All descendants of Artificial Intelligence.
- All ancestors of RAG.
- Complete category paths.
- Categories without children.
- Maximum category depth.

### Problem 18. AI Agent Task Monitoring

Using `practice.agent_tasks`, calculate:

- Total tasks at each level.
- Completed tasks.
- Pending tasks.
- Running tasks.
- All subtasks of a selected task.
- Tasks without children.
- Completion percentage of leaf tasks.
- Maximum task hierarchy depth.

### Problem 19. Missing API Activity Dates

Generate a calendar containing 30 consecutive dates.

Use a LEFT JOIN with an API request table to identify:

- Dates without requests.
- Daily request counts.
- Daily token consumption.
- Daily API cost.
- Zero-activity days.

### Problem 20. Knowledge Graph Traversal

Create a relationship table containing:

```sql
CREATE TABLE practice.knowledge_edges (
    source_node TEXT,
    target_node TEXT
);
```

Insert relationships such as:

```text
AI → Machine Learning
Machine Learning → Deep Learning
Deep Learning → Transformers
Transformers → LLM
LLM → RAG
RAG → AI Agents
```

Implement:

- Retrieval of all reachable concepts.
- Traversal depth calculation.
- Complete relationship paths.
- Maximum depth restriction.
- Circular dependency prevention.

---

# 17. Interview Questions

1. What is a recursive CTE?
2. What is the difference between CTE and recursive CTE?
3. What is an anchor query?
4. What is a recursive member?
5. How does recursive query termination work?
6. Why is UNION ALL commonly used in recursion?
7. How do you prevent infinite recursion?
8. How do you retrieve an employee-manager hierarchy?
9. What is a self-referencing foreign key?
10. What is the difference between SELF JOIN and recursive CTE?
11. How do you generate a date sequence in PostgreSQL?
12. How would you retrieve all descendants of a document category?
13. How would you detect circular task dependencies?
14. How can recursive queries support knowledge graph applications?

**Notes:** `20-recursive-ctes.md`

**Practice:** `20-recursive-ctes-practice.sql`

**Mini-project:** `20-ai-agent-task-hierarchy.sql`

## Study Priority

| Topic | Priority |
|---|---|
| Recursive CTE syntax | High |
| Anchor and recursive queries | High |
| Hierarchical data traversal | High |
| Parent-child relationships | High |
| Cycle prevention | High |
| Hierarchical document retrieval | High |
| generate_series() | High |
| Knowledge graph traversal | Medium |
| Recursive mathematical calculations | Low |

**My recommendation:** Understand recursive CTEs sufficiently to handle hierarchical data and dependency traversal. For your Applied AI Engineering goal, JOINs, window functions, indexing, query optimization and pgvector deserve more practice time.