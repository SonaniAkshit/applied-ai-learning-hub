# 09. Multithreading and Multiprocessing Basics

## 1. Introduction

Multithreading and multiprocessing allow Python to execute multiple tasks concurrently, improving application performance when used appropriately.

**AI use cases:**

- Concurrent LLM API requests
- Parallel document processing
- Dataset preprocessing
- Batch inference
- Web scraping
- Embedding generation
- File downloading

---

# 2. Core Concepts

| Concept | Meaning |
|---|---|
| Process | Independent running instance of a program |
| Thread | Execution unit within a process |
| Concurrency | Managing multiple tasks during overlapping periods |
| Parallelism | Executing multiple tasks simultaneously |
| CPU-bound | Tasks primarily limited by computation |
| I/O-bound | Tasks primarily limited by waiting for external operations |

### Sequential vs Concurrent vs Parallel

```text
Sequential Execution
Task A → Task B → Task C

Concurrent Execution
Task A → Task B → Task A → Task C → Task B

Parallel Execution
CPU 1 → Task A
CPU 2 → Task B
CPU 3 → Task C
```

---

# 3. Multithreading

Multithreading allows multiple threads to execute within a single process while sharing memory.

**Best for:** I/O-bound operations.

### Examples

- API requests
- Database queries
- Network operations
- File downloads
- Multiple LLM requests

## 3.1 Basic Multithreading

```python
import threading
import time


def task(name):
    print(f"{name} started")
    time.sleep(2)
    print(f"{name} completed")


t1 = threading.Thread(target=task, args=("Task 1",))
t2 = threading.Thread(target=task, args=("Task 2",))

t1.start()
t2.start()

t1.join()
t2.join()

print("All tasks completed")
```

**Possible output**

```text
Task 1 started
Task 2 started
Task 1 completed
Task 2 completed
All tasks completed
```

### Important Methods

| Method | Purpose |
|---|---|
| `Thread()` | Create a thread |
| `start()` | Start execution |
| `join()` | Wait for completion |
| `is_alive()` | Check whether thread is running |
| `current_thread()` | Get current thread |
| `active_count()` | Count active threads |

Thread execution order is not guaranteed.

---

# 4. Sequential vs Multithreading Performance

## 4.1 Sequential Execution

```python
import time


def fetch_data(task_id):
    time.sleep(1)
    return f"Task {task_id} completed"


start = time.perf_counter()

results = [fetch_data(i) for i in range(5)]

print(time.perf_counter() - start)
```

**Expected time:** Approximately 5 seconds.

## 4.2 ThreadPoolExecutor

`ThreadPoolExecutor` manages a pool of reusable worker threads.

```python
from concurrent.futures import ThreadPoolExecutor
import time

start = time.perf_counter()

with ThreadPoolExecutor(max_workers=5) as executor:

    results = list(
        executor.map(fetch_data, range(5))
    )

print(results)
print(time.perf_counter() - start)
```

**Expected time:** Approximately 1 second.

| Execution | Approximate Time |
|---|---:|
| Sequential | 5 seconds |
| Multithreading | 1 second |

This example simulates network waiting. Actual performance depends on the workload and external service limits.

---

# 5. ThreadPoolExecutor Methods

| Method | Purpose |
|---|---|
| `submit()` | Submit a single task |
| `map()` | Apply a function to multiple inputs |
| `result()` | Retrieve a task's result |
| `as_completed()` | Process tasks as they finish |
| `shutdown()` | Release executor resources |

## 5.1 Using `submit()`

```python
from concurrent.futures import ThreadPoolExecutor


def square(x):
    return x ** 2


with ThreadPoolExecutor(max_workers=3) as executor:

    future = executor.submit(square, 5)

    print(future.result())
```

```text
25
```

A **Future** represents the result of an asynchronous operation.

## 5.2 Using `as_completed()`

```python
from concurrent.futures import (
    ThreadPoolExecutor,
    as_completed
)

with ThreadPoolExecutor(max_workers=3) as executor:

    futures = [
        executor.submit(square, i)
        for i in range(5)
    ]

    for future in as_completed(futures):
        print(future.result())
```

### `map()` vs `submit()`

| `map()` | `submit()` |
|---|---|
| Returns results in input order | Returns a Future |
| Simple batch operations | Individual task management |
| Less control | More control |
| Convenient for uniform tasks | Useful for individual error handling |

---

# 6. GIL (Global Interpreter Lock)

The GIL is a mechanism in standard GIL-enabled CPython that allows only one thread to execute Python bytecode at a time within an interpreter.

```text
Single Python Process
         |
        GIL
         |
Thread 1 ─┐
Thread 2 ─┼── Python bytecode execution
Thread 3 ─┘
```

### Effect of GIL

- Threads work well for I/O-bound tasks.
- Pure Python CPU-heavy tasks generally gain little from threads.
- Multiple processes can utilize multiple CPU cores.
- Libraries such as NumPy may release the GIL during certain operations.

Optional free-threaded CPython builds have been available since Python 3.13 and can disable the GIL. [Python 3.15.3 documentation](https://docs.python.org/3/library/threading.html?utm_source=chatgpt.com)

---

# 7. Multiprocessing

Multiprocessing allows multiple independent Python processes to execute tasks, potentially utilizing multiple CPU cores.

**Best for:** CPU-bound Python operations.

### AI Use Cases

- CPU-intensive text preprocessing
- Image processing
- Feature engineering
- Dataset transformations
- Independent model evaluations
- Synthetic data generation

## 7.1 Checking CPU Count

```python
import os

print(os.cpu_count())
```

Returns the detected logical CPU count, which may exceed the CPUs available to your application.

## 7.2 Basic Multiprocessing

```python
from multiprocessing import Process


def task(name):
    print(f"{name} executed")


if __name__ == "__main__":

    p1 = Process(target=task, args=("Process 1",))
    p2 = Process(target=task, args=("Process 2",))

    p1.start()
    p2.start()

    p1.join()
    p2.join()
```

### Why Use `if __name__ == "__main__"`?

This prevents child processes from repeatedly executing the main process creation code when importing the script.

It is particularly important on Windows.

**Jupyter Notebook warning:** Multiprocessing workers defined directly inside notebook cells can fail because child processes need importable functions. Use a separate Python script for reliable execution. [Python 3.15.3 documentation](https://docs.python.org/3/library/concurrent.futures.html?utm_source=chatgpt.com)

---

# 8. ProcessPoolExecutor

`ProcessPoolExecutor` manages multiple worker processes automatically.

### Notebook Cell 1: Create Python Script

```python
%%writefile cpu_worker.py

from concurrent.futures import ProcessPoolExecutor
from time import perf_counter


def calculate(n):
    return sum(i ** 2 for i in range(n))


if __name__ == "__main__":

    numbers = [2_000_000] * 4

    # Sequential execution
    start = perf_counter()

    sequential = [calculate(n) for n in numbers]

    print("Sequential:", perf_counter() - start)

    # Parallel execution
    start = perf_counter()

    with ProcessPoolExecutor(max_workers=4) as executor:
        parallel = list(executor.map(calculate, numbers))

    print("Multiprocessing:", perf_counter() - start)

    assert sequential == parallel
```

### Notebook Cell 2: Execute Script

```python
import subprocess
import sys

subprocess.run(
    [sys.executable, "cpu_worker.py"],
    check=True
)
```

Multiprocessing may be slower for small tasks because of process startup, serialization and communication overhead.

**Always benchmark before choosing a concurrency strategy.**

---

# 9. Multithreading vs Multiprocessing

| Feature | Multithreading | Multiprocessing |
|---|---|---|
| Execution unit | Thread | Process |
| Memory | Shared | Separate by default |
| GIL limitation | Yes, in standard CPython | Separate interpreter locks |
| CPU parallelism | Limited for Python bytecode | Supported |
| Memory consumption | Generally lower | Generally higher |
| Startup cost | Lower | Higher |
| Communication | Shared objects | IPC or shared memory |
| Best for | I/O-bound tasks | CPU-bound tasks |
| Python module | `threading` | `multiprocessing` |
| Executor | `ThreadPoolExecutor` | `ProcessPoolExecutor` |

---

# 10. Race Conditions

A race condition occurs when the result depends on the timing of concurrent operations accessing shared data.

### Unsafe Shared State

```python
counter = 0


def increment():
    global counter

    for _ in range(100000):
        counter += 1
```

Multiple threads updating shared state without proper synchronization can produce incorrect results.

## 10.1 Using Lock

A lock allows only one thread at a time to enter a protected section of code.

```python
import threading
from concurrent.futures import ThreadPoolExecutor

counter = 0
lock = threading.Lock()


def increment():
    global counter

    for _ in range(10000):
        with lock:
            counter += 1


with ThreadPoolExecutor(max_workers=5) as executor:

    futures = [
        executor.submit(increment)
        for _ in range(5)
    ]

    for future in futures:
        future.result()

print(counter)
```

```text
50000
```

### Synchronization Tools

| Tool | Purpose |
|---|---|
| `Lock` | Protect shared resources |
| `RLock` | Allow repeated acquisition by the same thread |
| `Semaphore` | Limit simultaneous resource access |
| `Event` | Signal between threads |
| `Queue` | Safely exchange data between threads |

---

# 11. Semaphore

A semaphore limits how many workers can access a resource simultaneously.

**AI use case:** Limit concurrent LLM API requests.

```python
import threading
import time
from concurrent.futures import ThreadPoolExecutor

semaphore = threading.Semaphore(2)


def call_api(task_id):

    with semaphore:

        print(f"Request {task_id} started")

        time.sleep(1)

        return f"Request {task_id} completed"


with ThreadPoolExecutor(max_workers=5) as executor:

    results = list(executor.map(call_api, range(5)))
```

Five workers are available, but only two can enter the protected operation simultaneously.

**Important:** A semaphore limits concurrency. Requests-per-minute and tokens-per-minute limits require additional rate-limiting logic.

---

# 12. Thread-Safe Queue

A queue allows workers to exchange data safely.

```python
from queue import Queue

queue = Queue()

queue.put("Document 1")
queue.put("Document 2")
queue.put("Document 3")

print(queue.get())  # Document 1
print(queue.get())  # Document 2
```

### Producer-Consumer Architecture

```text
Document Loader
       ↓
   Task Queue
       ↓
 ┌─────┼─────┐
Worker Worker Worker
 └─────┼─────┘
       ↓
Result Queue
       ↓
Database
```

Useful for document ingestion, background tasks and embedding pipelines.

---

# 13. Deadlock

A deadlock occurs when workers wait indefinitely for resources held by each other.

```text
Thread A holds Lock 1 → Waiting for Lock 2
Thread B holds Lock 2 → Waiting for Lock 1
```

### Prevention

- Acquire locks in a consistent order.
- Keep locked sections small.
- Use context managers.
- Avoid unnecessary nested locks.
- Avoid waiting on dependent futures inside an exhausted worker pool.

---

# 14. Practical AI Implementation

## Example 1. Concurrent LLM Requests

Simulate multiple independent LLM requests.

```python
import time

from concurrent.futures import (
    ThreadPoolExecutor,
    as_completed
)


def call_llm(prompt: str) -> dict:

    if not prompt.strip():
        raise ValueError("Empty prompt")

    time.sleep(1)

    return {
        "prompt": prompt,
        "response": f"Generated answer for {prompt}"
    }
```

```python
prompts = [
    "Explain AI",
    "Explain ML",
    "Explain NLP",
    "",
    "Explain RAG"
]

results = []
errors = []

with ThreadPoolExecutor(max_workers=3) as executor:

    futures = {
        executor.submit(call_llm, prompt): index
        for index, prompt in enumerate(prompts)
    }

    for future in as_completed(futures):

        request_id = futures[future]

        try:
            results.append(future.result())

        except ValueError as error:
            errors.append({
                "id": request_id,
                "error": str(error)
            })
```

```python
print("Successful:", len(results))
print("Failed:", len(errors))
```

```text
Successful: 4
Failed: 1
```

### Concepts Applied

- Concurrent execution
- Worker pools
- Future objects
- Exception handling
- Independent request processing

---

## Example 2. Parallel Document Processing

### Notebook Cell 1

```python
%%writefile document_processor.py

from concurrent.futures import ProcessPoolExecutor
from collections import Counter


def process_document(text):

    words = text.lower().split()

    return {
        "word_count": len(words),
        "unique_words": len(set(words)),
        "frequency": dict(Counter(words))
    }


if __name__ == "__main__":

    documents = [
        "AI is powerful AI is useful",
        "Python is useful for AI",
        "Machine learning uses data"
    ]

    with ProcessPoolExecutor(max_workers=2) as executor:

        results = list(
            executor.map(process_document, documents)
        )

    for result in results:
        print(result)
```

### Notebook Cell 2

```python
import subprocess
import sys

subprocess.run(
    [sys.executable, "document_processor.py"],
    check=True
)
```

These sample documents are intentionally small for learning. Multiprocessing overhead will likely outweigh the computation benefit here.

---

# 15. When to Use What in AI Engineering

| Task | Recommended Starting Approach |
|---|---|
| Multiple LLM API calls | Threading or AsyncIO |
| Downloading documents | Threading or AsyncIO |
| Database requests | Threading or AsyncIO |
| CPU-heavy Python preprocessing | Multiprocessing |
| Independent CPU model evaluations | Multiprocessing |
| Large JSONL dataset reading | Generators |
| GPU inference | Batching or dedicated inference server |
| FastAPI async endpoints | AsyncIO |
| CPU-heavy feature engineering | Vectorization or multiprocessing |
| Background distributed jobs | Task queues |

**Important:** Avoid blindly creating multiple processes for large AI models. Each process may load a separate model copy and exhaust RAM or GPU memory.

---

# 16. Common Mistakes

| Mistake | Better Approach |
|---|---|
| Using threads for CPU-heavy Python loops | Benchmark multiprocessing |
| Creating unlimited threads | Use bounded worker pools |
| Calling `join()` immediately after every `start()` | Start workers before waiting |
| Ignoring future exceptions | Call `future.result()` |
| Modifying shared data without synchronization | Use locks or queues |
| Using lambda as a process worker | Use an importable named function |
| Missing main guard | Use `if __name__ == "__main__"` |
| Assuming more workers mean higher speed | Benchmark different worker counts |
| Ignoring API limits | Limit concurrency and request rate |
| Assuming a Future timeout stops execution | Configure operation-level timeouts |

---

# 17. Practice Problems

## 🟢 Beginner

1. Create two threads that print different messages.
2. Execute five simulated API requests sequentially and concurrently.
3. Measure execution time using `perf_counter()`.
4. Create a thread pool that calculates squares of 10 numbers.
5. Retrieve results using `submit()` and `result()`.
6. Process tasks using `as_completed()`.
7. Create two independent processes.
8. Display the current thread name and process ID.

## 🟡 Intermediate

### Problem 9. Concurrent File Reader

Create five text files.

Use `ThreadPoolExecutor` to calculate:

- Filename
- Word count
- Character count
- Line count
- Processing time

Handle missing files independently.

### Problem 10. Thread-Safe Token Counter

```python
token_usage = [
    100, 250, 300, 450, 120,
    320, 150, 200, 180, 400
]
```

Use multiple threads to update a shared token counter.

Requirements:

- Use `threading.Lock()`.
- Prevent incorrect shared updates.
- Compare the result with `sum(token_usage)`.

### Problem 11. API Concurrency Limiter

Simulate 20 API requests.

```python
total_requests = 20
max_workers = 10
concurrency_limit = 3
```

Requirements:

- Use a semaphore.
- Allow only three simultaneous API operations.
- Measure total execution time.
- Track successful and failed requests.

### Problem 12. Parallel CPU Processing

```python
numbers = [
    1_000_000,
    2_000_000,
    3_000_000,
    4_000_000
]
```

Calculate the sum of squares for each number using:

- Sequential execution
- ThreadPoolExecutor
- ProcessPoolExecutor

Compare execution times and verify identical results.

---

## 🔴 Advanced

### Problem 13. Concurrent Document Pipeline

Build a pipeline that:

- Reads multiple documents using threads.
- Performs CPU-heavy preprocessing using processes.
- Extracts word frequencies.
- Saves processed results into JSONL.
- Handles individual document failures.

### Problem 14. Concurrent API Retry System

Simulate 50 LLM requests with temporary failures.

Implement:

- Maximum five concurrent requests
- Three attempts per request
- Exponential backoff
- Error logging
- Success rate calculation
- Average response latency
- Failed request tracking

### Problem 15. Producer-Consumer System

Use `queue.Queue` and worker threads.

```text
Producer → Queue → Three Workers → Results
```

Requirements:

- Produce 100 tasks.
- Use a bounded queue.
- Process every task exactly once during normal execution.
- Stop workers cleanly.
- Report successful and failed tasks.
- Avoid deadlocks.

---

# 18. Mini Project: Concurrent AI Request Processing System

Build a simulated AI inference service using your previous Python topics.

### Input

```python
requests = [
    {"id": 1, "prompt": "Explain AI"},
    {"id": 2, "prompt": "Explain ML"},
    {"id": 3, "prompt": ""},
    {"id": 4, "prompt": "Explain RAG"}
]
```

### Components

| Component | Responsibility |
|---|---|
| `RequestSchema` | Validate input using Pydantic |
| `MockLLM` | Simulate AI responses |
| `RequestExecutor` | Manage concurrent requests |
| `RetryHandler` | Retry temporary failures |
| `MetricsTracker` | Track performance |
| `ResultWriter` | Save results into JSONL |

### Requirements

- Generate 100 simulated requests.
- Validate requests using Pydantic.
- Process requests using `ThreadPoolExecutor`.
- Limit concurrency to five.
- Simulate temporary API failures.
- Implement retry decorators.
- Protect shared metrics using locks.
- Save responses using a single writer.
- Compare sequential and concurrent performance.
- Write at least 10 test cases.

### Expected Report Format

```text
AI REQUEST PERFORMANCE REPORT

Total Requests:
Successful Requests:
Failed Requests:
Total Retries:
Success Rate:
Average Latency:
P95 Latency:
Total Execution Time:
Requests Per Second:
Sequential Execution Time:
Concurrent Execution Time:
Speedup:
```

### Performance Formulas

\[
\text{Throughput} =
\frac{\text{Completed Requests}}{\text{Total Time}}
\]

\[
\text{Speedup} =
\frac{\text{Sequential Time}}{\text{Concurrent Time}}
\]

\[
\text{Success Rate} =
\frac{\text{Successful Requests}}{\text{Total Requests}}\times100
\]

---

# 19. Interview Questions

1. What is the difference between a process and a thread?
2. Explain concurrency vs parallelism.
3. What is the GIL?
4. Why are threads suitable for I/O-bound tasks?
5. Why can multiprocessing improve CPU-bound performance?
6. What is a race condition?
7. What is a deadlock?
8. What is the difference between a lock and a semaphore?
9. What is a thread pool?
10. What is a Future object?
11. Explain `map()` vs `submit()`.
12. Why is the main guard important in multiprocessing?
13. Why can multiprocessing consume more memory?
14. How would you process 1,000 LLM API requests efficiently?
15. Why might increasing worker count reduce performance?

---

**Supporting scripts:**

- `cpu_worker.py`
- `document_processor.py`


## Study Priority

| Topic | Priority |
|---|---|
| CPU-bound vs I/O-bound | Very High |
| ThreadPoolExecutor | Very High |
| Concurrent API requests | Very High |
| Futures and exception handling | Very High |
| Performance benchmarking | Very High |
| GIL | High |
| ProcessPoolExecutor | High |
| Race conditions and locks | High |
| Semaphores | High |
| Queues | High |
| Custom process management | Medium |
| Advanced inter-process communication | Low for now |

**Recommended study time:** 3–4 hours plus 2 hours of project practice.

**My recommendation:** For your Applied AI and GenAI Engineering goal, master `ThreadPoolExecutor`, bounded concurrency, exception handling and benchmarking. Understand multiprocessing fundamentals, but avoid spending excessive time on advanced process management at this stage.

Your next high-priority topic should be **AsyncIO, async/await and asynchronous API calls**. These are particularly important for FastAPI, streaming LLM responses and concurrent AI applications.