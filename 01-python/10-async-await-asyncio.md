# 10. Async and Await (AsyncIO)

## 1. Asynchronous Programming

Asynchronous programming allows a program to work on other tasks while waiting for an operation to complete.

**AI use cases:**

- Concurrent LLM API requests
- FastAPI applications
- Streaming LLM responses
- RAG document retrieval
- AI agent tool execution
- Asynchronous database queries

Python provides the built-in `asyncio` module for asynchronous programming.

---

## 2. Synchronous vs Asynchronous

| Synchronous | Asynchronous |
|---|---|
| Executes operations sequentially | Supports concurrent operations |
| Waiting blocks further execution | Waiting can allow other tasks to run |
| Uses `def` | Uses `async def` |
| Uses `time.sleep()` for blocking delays | Uses `await asyncio.sleep()` |

### Execution Flow

```text
Synchronous

Request A → 2s
Request B → 2s
Request C → 2s

Total ≈ 6 seconds

Asynchronous (concurrent)

Request A ────── 2s
Request B ────── 2s
Request C ────── 2s

Total ≈ 2 seconds
```

---

# 3. Core Concepts

| Concept | Purpose |
|---|---|
| `async def` | Define a coroutine function |
| `await` | Wait for an awaitable operation |
| Coroutine | Object representing asynchronous execution |
| Event loop | Schedules and manages asynchronous tasks |
| Task | Scheduled coroutine |
| Future | Represents an eventual result |
| `asyncio.run()` | Run an async entry point |
| `asyncio.gather()` | Run multiple awaitables concurrently |

## 3.1 Basic Async Function

```python
import asyncio


async def greet():
    await asyncio.sleep(1)
    return "Hello AI"
```

### In Jupyter Notebook

```python
result = await greet()

print(result)
# Hello AI
```

### In a Python Script

```python
if __name__ == "__main__":
    result = asyncio.run(greet())
    print(result)
```

**Important:** Jupyter Notebook normally has an active event loop. Use top-level `await` instead of `asyncio.run()` inside notebook cells.

---

# 4. Coroutine

Calling an async function creates a coroutine object. Its body executes when awaited or scheduled.

```python
async def calculate():
    return 100


result = calculate()

print(type(result))
# <class 'coroutine'>

print(await result)
# 100
```

A coroutine object cannot be awaited a second time after completion.

---

# 5. Sequential vs Concurrent Async Execution

## 5.1 Sequential Await

```python
import asyncio
import time


async def fetch_data(task_id):
    await asyncio.sleep(1)
    return f"Task {task_id} completed"
```

```python
start = time.perf_counter()

result1 = await fetch_data(1)
result2 = await fetch_data(2)
result3 = await fetch_data(3)

print(time.perf_counter() - start)
```

**Expected time:** Approximately 3 seconds.

Using `async` and `await` alone does not automatically make multiple operations concurrent.

## 5.2 Concurrent Execution with Gather

```python
start = time.perf_counter()

results = await asyncio.gather(
    fetch_data(1),
    fetch_data(2),
    fetch_data(3)
)

print(results)
print(time.perf_counter() - start)
```

**Output**

```text
['Task 1 completed', 'Task 2 completed', 'Task 3 completed']
```

**Expected time:** Approximately 1 second.

### Dynamic Task Creation

```python
results = await asyncio.gather(
    *(fetch_data(i) for i in range(5))
)

print(results)
```

`gather()` returns results in the original input order.

---

# 6. AsyncIO Event Loop

The event loop manages coroutine execution, handles I/O events and resumes suspended tasks.

```text
             Event Loop
                 |
       ┌─────────┼─────────┐
       ↓         ↓         ↓
    Task A    Task B    Task C
       ↓         ↓         ↓
    Waiting   Running   Waiting
       ↓         ↓         ↓
       Resume when operation completes
```

AsyncIO uses cooperative scheduling. Tasks allow other tasks to run when they suspend at an await point.

---

# 7. Creating Tasks

## 7.1 `asyncio.create_task()`

Schedules a coroutine to run concurrently.

```python
async def download_file(name):

    print(f"{name} started")

    await asyncio.sleep(2)

    return f"{name} downloaded"
```

```python
task1 = asyncio.create_task(download_file("File A"))
task2 = asyncio.create_task(download_file("File B"))

print("Downloads scheduled")

result1 = await task1
result2 = await task2

print(result1)
print(result2)
```

### Gather vs Create Task

| `gather()` | `create_task()` |
|---|---|
| Manage multiple awaitables together | Schedule an individual coroutine |
| Returns combined results when awaited | Returns a Task object |
| Convenient for batch operations | Useful for individual task control |

## 7.2 `asyncio.as_completed()`

Process results as soon as they become available.

```python
async def predict(name, delay):
    await asyncio.sleep(delay)
    return name
```

```python
tasks = [
    predict("Model A", 3),
    predict("Model B", 1),
    predict("Model C", 2)
]

for task in asyncio.as_completed(tasks):
    result = await task
    print(result)
```

**Expected output**

```text
Model B
Model C
Model A
```

---

# 8. TaskGroup

Available in Python 3.11+.

`TaskGroup` provides structured management of related asynchronous tasks.

```python
async with asyncio.TaskGroup() as group:

    task1 = group.create_task(fetch_data(1))
    task2 = group.create_task(fetch_data(2))
    task3 = group.create_task(fetch_data(3))

print(task1.result())
print(task2.result())
print(task3.result())
```

If a task raises an unhandled exception other than cancellation, the group normally cancels its remaining tasks and reports grouped exceptions.

| `gather()` | `TaskGroup` |
|---|---|
| Convenient result collection | Structured task lifecycle |
| Other tasks generally continue after one fails | Remaining tasks are cancelled on failure |
| Supports independent results | Useful for related operations |

---

# 9. Async Exception Handling

## 9.1 Try and Except

```python
async def call_api():

    await asyncio.sleep(1)

    raise ConnectionError("API unavailable")
```

```python
try:
    result = await call_api()

except ConnectionError as error:
    print(error)
```

```text
API unavailable
```

## 9.2 Handling Multiple Failures

```python
async def process_request(request_id):

    await asyncio.sleep(1)

    if request_id == 2:
        raise ValueError("Invalid request")

    return f"Request {request_id} successful"
```

```python
results = await asyncio.gather(
    process_request(1),
    process_request(2),
    process_request(3),
    return_exceptions=True
)

for result in results:

    if isinstance(result, Exception):
        print("Failed:", result)
    else:
        print(result)
```

```text
Request 1 successful
Failed: Invalid request
Request 3 successful
```

Useful when processing independent AI requests.

---

# 10. Timeout Handling

Timeouts prevent applications from waiting indefinitely for slow operations.

## 10.1 `asyncio.wait_for()`

```python
async def slow_api():

    await asyncio.sleep(5)

    return "Response received"
```

```python
try:
    result = await asyncio.wait_for(
        slow_api(),
        timeout=2
    )

except asyncio.TimeoutError:
    print("Request timed out")
```

```text
Request timed out
```

## 10.2 `asyncio.timeout()`

Python 3.11+.

```python
try:
    async with asyncio.timeout(2):
        result = await slow_api()

except TimeoutError:
    print("Operation exceeded time limit")
```

Timeouts generally request cancellation of the operation. Actual completion can take longer if cleanup is required.

---

# 11. Semaphore and Concurrency Control

A semaphore limits the number of simultaneous operations.

**AI use case:** Prevent excessive concurrent LLM requests.

```python
async def limited_request(request_id, semaphore):

    async with semaphore:

        print(f"Request {request_id} started")

        await asyncio.sleep(1)

        return f"Request {request_id} completed"
```

```python
semaphore = asyncio.Semaphore(3)

results = await asyncio.gather(
    *(
        limited_request(i, semaphore)
        for i in range(10)
    )
)

print(len(results))
# 10
```

Only three requests can execute inside the protected section simultaneously.

**Expected time:** Approximately 4 seconds.

A semaphore controls simultaneous requests. API rate limits such as RPM and TPM require additional logic.

---

# 12. Async HTTP Requests

HTTPX supports synchronous and asynchronous HTTP requests.

### Installation

```python
%pip install httpx
```

### Single Async Request

```python
import httpx


async def fetch_post(post_id: int) -> dict:

    async with httpx.AsyncClient(timeout=10) as client:

        response = await client.get(
            f"https://jsonplaceholder.typicode.com/posts/{post_id}"
        )

        response.raise_for_status()

        return response.json()
```

```python
result = await fetch_post(1)

print(result["title"])
```

### Multiple Concurrent Requests

```python
async def fetch_post(client, post_id):

    response = await client.get(
        f"https://jsonplaceholder.typicode.com/posts/{post_id}"
    )

    response.raise_for_status()

    return response.json()
```

```python
async with httpx.AsyncClient(timeout=10) as client:

    results = await asyncio.gather(
        *(fetch_post(client, i) for i in range(1, 6))
    )

print(len(results))
# 5 on successful requests
```

**Production practice:** Reuse an HTTP client to benefit from connection pooling.

---

# 13. Async Generators and Async For

Async generators produce values incrementally while supporting asynchronous operations.

## 13.1 Async Generator

```python
async def stream_response(text):

    for word in text.split():

        await asyncio.sleep(0.2)

        yield word + " "
```

## 13.2 Async For

```python
async for chunk in stream_response(
    "Welcome to AI Engineering"
):
    print(chunk, end="", flush=True)
```

**Output**

```text
Welcome to AI Engineering
```

This simulates LLM response streaming.

### Normal vs Async Generator

| Normal Generator | Async Generator |
|---|---|
| `def` | `async def` |
| `yield` | `yield` with async support |
| `for` | `async for` |
| `next()` | `await anext()` |
| Local data processing | Asynchronous data streaming |

---

# 14. Async Context Managers

`async with` manages resources requiring asynchronous setup or cleanup.

```python
async with httpx.AsyncClient() as client:

    response = await client.get(
        "https://jsonplaceholder.typicode.com/posts/1"
    )
```

Common applications:

- HTTP clients
- Database connections
- WebSocket connections
- Async locks
- Semaphores
- Task groups

---

# 15. Blocking vs Non-Blocking Code

### Incorrect

```python
async def bad_function():

    time.sleep(3)

    return "Completed"
```

`time.sleep()` blocks the event loop.

### Correct

```python
async def good_function():

    await asyncio.sleep(3)

    return "Completed"
```

## Using `asyncio.to_thread()`

Run blocking synchronous operations in a separate thread.

```python
import asyncio
from pathlib import Path


def read_file(path):
    return Path(path).read_text(encoding="utf-8")
```

```python
content = await asyncio.to_thread(
    read_file,
    "data.txt"
)
```

Useful when working with existing synchronous I/O libraries.

For heavy pure Python CPU calculations, consider multiprocessing.

---

# 16. Async Retry Mechanism

Extend the retry decorator from your previous topic.

```python
import asyncio
from functools import wraps


def async_retry(max_attempts=3):

    if max_attempts < 1:
        raise ValueError("Invalid attempts")

    def decorator(func):

        @wraps(func)
        async def wrapper(*args, **kwargs):

            for attempt in range(max_attempts):

                try:
                    return await func(*args, **kwargs)

                except (TimeoutError, ConnectionError):

                    if attempt == max_attempts - 1:
                        raise

                    await asyncio.sleep(2 ** attempt)

        return wrapper

    return decorator
```

### Testing

```python
attempts = iter([False, False, True])


@async_retry(max_attempts=3)
async def mock_llm():

    if not next(attempts):
        raise TimeoutError("Temporary failure")

    return "Successful response"
```

```python
result = await mock_llm()

print(result)
# Successful response
```

For real API clients, handle their specific retryable exceptions and include jitter and request timeouts.

---

# 17. Task Cancellation

Cancellation allows applications to stop unnecessary asynchronous work.

```python
async def long_task():

    try:
        await asyncio.sleep(10)

    except asyncio.CancelledError:

        print("Task cancelled")

        raise
```

```python
task = asyncio.create_task(long_task())

await asyncio.sleep(1)

task.cancel()

try:
    await task

except asyncio.CancelledError:
    print("Cancellation handled")
```

**AI use cases:**

- User stops response generation.
- Client disconnects.
- Request exceeds timeout.
- A dependent operation fails.

---

# 18. AsyncIO vs Multithreading vs Multiprocessing

| Feature | AsyncIO | Multithreading | Multiprocessing |
|---|---|---|---|
| Execution model | Coroutines | Threads | Processes |
| Scheduling | Cooperative | OS threads | OS processes |
| Memory overhead | Generally low | Moderate | Higher |
| I/O operations | Excellent | Good | Possible |
| Pure Python CPU tasks | Poor fit | Limited by GIL | Good fit |
| Main use | Async APIs | Blocking I/O | CPU parallelism |

### AI Engineering Decision Table

| Task | Recommended Approach |
|---|---|
| Concurrent async LLM calls | AsyncIO |
| FastAPI async endpoints | AsyncIO |
| Streaming responses | Async generators |
| Async vector database queries | AsyncIO |
| Blocking API SDK | Thread pool or `to_thread()` |
| CPU-heavy preprocessing | Multiprocessing |
| GPU model inference | Batching or inference server |
| Large dataset reading | Generators |
| Multiple independent agent tools | AsyncIO |

---

# 19. Common Mistakes

| Mistake | Correct Approach |
|---|---|
| Forgetting `await` | Await or schedule the coroutine |
| Calling `asyncio.run()` inside Jupyter | Use top-level `await` |
| Using `time.sleep()` | Use `await asyncio.sleep()` |
| Using blocking HTTP requests | Use an asynchronous HTTP client |
| Sequentially awaiting independent requests | Use `gather()` or `TaskGroup` |
| Creating unlimited tasks | Use bounded queues and workers |
| Ignoring request timeouts | Configure explicit timeouts |
| Ignoring cancellation | Clean up and propagate cancellation |
| Creating a client for every request | Reuse the client |
| Assuming async speeds up CPU calculations | Use appropriate CPU parallelism |

---

# 20. Practice Problems

## 🟢 Beginner

1. Create an async function that returns a message after two seconds.
2. Execute three async functions sequentially.
3. Execute the same functions concurrently using `gather()`.
4. Compare execution times.
5. Create five tasks using `create_task()`.
6. Process results using `as_completed()`.
7. Create an async function that raises and handles a `ValueError`.
8. Implement a two-second timeout for a five-second operation.

## 🟡 Intermediate

### Problem 9. Concurrent API Fetcher

Fetch 10 posts using HTTPX and the following endpoint.

```python
url = "https://jsonplaceholder.typicode.com/posts/"
```

Requirements:

- Reuse a single HTTP client.
- Execute requests concurrently.
- Extract IDs and titles.
- Handle network failures.
- Measure total execution time.

### Problem 10. Concurrency Limiter

```python
total_requests = 20
max_concurrent = 4
request_duration = 1
```

Use `asyncio.Semaphore` to limit concurrency.

Measure:

- Total execution time
- Maximum simultaneous requests
- Successful requests
- Failed requests

### Problem 11. Async LLM Streaming

```python
response = "Artificial intelligence is transforming software engineering"
```

Create an async generator that:

- Returns one word every 0.2 seconds.
- Displays output incrementally.
- Counts generated words.
- Measures time to first word.
- Measures total generation time.

### Problem 12. Async Retry System

Simulate an API that fails twice before succeeding.

Requirements:

- Maximum three attempts
- Exponential backoff
- Timeout handling
- Retry logging
- Final failure handling

---

## 🔴 Advanced

### Problem 13. Concurrent RAG Retrieval

Simulate three independent retrieval sources.

```python
vector_database_delay = 0.8
keyword_search_delay = 0.5
web_search_delay = 1.2
```

Implement:

```python
async def vector_search(query):
    pass

async def keyword_search(query):
    pass

async def web_search(query):
    pass
```

Requirements:

- Execute searches concurrently.
- Merge results.
- Remove duplicates.
- Rank documents by comparable scores.
- Return the top five documents.
- Handle individual source failures.

### Problem 14. Async Producer-Consumer

Use `asyncio.Queue`.

```text
Request Producer
       ↓
 Bounded Async Queue
       ↓
 Three Async Workers
       ↓
   Result Storage
```

Requirements:

- Generate 100 requests.
- Set queue capacity to 10.
- Use three workers.
- Process requests independently.
- Handle failures.
- Shut down workers cleanly.

### Problem 15. Concurrent Model Evaluation

```python
models = ["Model_A", "Model_B", "Model_C"]

prompts = [
    "Explain AI",
    "Explain ML",
    "Explain RAG",
    "Explain transformers"
]
```

Simulate all 12 model-prompt combinations.

Calculate:

- Average latency per model
- Success rate per model
- Total execution time
- Fastest model
- Failed requests
- Estimated execution cost

---

# 21. Mini Project: Asynchronous LLM Gateway

Build a simulated LLM request processing system combining your previous Python topics.

### Architecture

```text
Incoming Requests
        ↓
Pydantic Validation
        ↓
Async Request Queue
        ↓
Concurrency Limiter
        ↓
Simulated LLM API
        ↓
Timeout + Retry Handling
        ↓
Response Validation
        ↓
JSONL Storage + Metrics
```

### Required Components

| Component | Responsibility |
|---|---|
| `LLMRequest` | Validate incoming requests |
| `LLMResponse` | Validate generated responses |
| `MockLLMClient` | Simulate async inference |
| `AsyncRetry` | Handle temporary failures |
| `RequestManager` | Manage concurrency |
| `MetricsTracker` | Calculate performance |
| `ResultWriter` | Save results |

### Requirements

- Generate 100 simulated requests.
- Validate requests using Pydantic.
- Limit simultaneous requests to five.
- Set individual request timeouts.
- Implement three maximum attempts.
- Simulate temporary failures.
- Support task cancellation.
- Store successful and failed requests separately.
- Compare sequential and async execution.
- Write at least 10 test cases.

### Expected Performance Report

```text
ASYNC LLM PERFORMANCE REPORT

Total Requests:
Successful Requests:
Failed Requests:
Timeouts:
Total Retries:
Average Latency:
P95 Latency:
Requests Per Second:
Sequential Execution Time:
Async Execution Time:
Speedup:
Estimated API Cost:
```

---

# 22. Interview Questions

1. What is asynchronous programming?
2. What is the difference between `async` and `await`?
3. What is an event loop?
4. What is a coroutine?
5. What is the difference between a coroutine, Task and Future?
6. Does `await` block the entire application?
7. What is the difference between `gather()` and `create_task()`?
8. What is the difference between `gather()` and `TaskGroup`?
9. Why should you avoid `time.sleep()` inside async functions?
10. What is an asynchronous generator?
11. How does `asyncio.Semaphore` work?
12. How do you handle timeouts and cancellation?
13. When should you use `asyncio.to_thread()`?
14. How would you process 1,000 concurrent LLM requests safely?
15. Why doesn't AsyncIO automatically improve CPU-bound performance?

## Study Priority

| Topic | Priority |
|---|---|
| Async and await | Very High |
| Event loop | Very High |
| Concurrent API requests | Very High |
| Async HTTPX | Very High |
| Gather and TaskGroup | Very High |
| Semaphore | Very High |
| Timeout and retry handling | Very High |
| Async generators and streaming | Very High |
| Task cancellation | High |
| Async queues | High |
| Event loop internals | Low for now |

**Recommended study time:** 4–5 hours plus 3 hours for the mini-project.

**My recommendation:** For your Applied AI and GenAI Engineering goal, prioritize AsyncIO over advanced multiprocessing. You should be able to independently build a system that handles concurrent LLM requests, streaming, timeouts, retries and partial failures without blocking the application.

These skills will directly support your upcoming FastAPI, RAG and Agentic AI projects.