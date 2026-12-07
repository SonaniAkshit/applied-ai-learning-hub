# 07. Decorators, Generators and Iterators

## 1. Quick Overview

| Concept | Purpose | AI Use Case |
|---|---|---|
| Iterator | Access elements one at a time | Dataset traversal |
| Generator | Produce values on demand | Large dataset processing |
| Decorator | Extend function behaviour | Logging, caching, retries, monitoring |

---

# 2. Iterators

An iterator is an object that returns one element at a time while maintaining its current position.

### Iterable vs Iterator

| Iterable | Iterator |
|---|---|
| Can be iterated over | Produces the next element |
| Examples include lists, tuples and strings | Examples include generator objects |
| Supports `iter()` | Supports `next()` |
| May support repeated traversal | Usually consumed once |

## 2.1 `iter()` and `next()`

```python
models = ["GPT", "Llama", "Gemini"]

iterator = iter(models)

print(next(iterator))  # GPT
print(next(iterator))  # Llama
print(next(iterator))  # Gemini
```

Calling `next()` again raises `StopIteration`.

```python
print(next(iterator, "Finished"))
# Finished
```

## 2.2 How a For Loop Works

```python
numbers = [10, 20, 30]

for number in numbers:
    print(number)
```

Equivalent simplified implementation:

```python
iterator = iter(numbers)

while True:
    try:
        number = next(iterator)
    except StopIteration:
        break

    print(number)
```

## 2.3 Custom Iterator

An iterator implements two methods.

- `__iter__()` returns the iterator itself.
- `__next__()` returns the next value or raises `StopIteration`.

```python
class Counter:

    def __init__(self, limit):
        self.current = 1
        self.limit = limit

    def __iter__(self):
        return self

    def __next__(self):

        if self.current > self.limit:
            raise StopIteration

        value = self.current
        self.current += 1

        return value
```

```python
counter = Counter(3)

for number in counter:
    print(number)
```

```text
1
2
3
```

---

# 3. Generators

A generator is a simplified way to create an iterator using the `yield` keyword.

It produces values on demand instead of storing all results in memory.

**AI use cases:**

- Large dataset processing
- Batch data loading
- LLM response streaming
- Document chunking
- Real-time data processing

## 3.1 Normal Function vs Generator

### Normal Function

```python
def get_numbers(n):
    result = []

    for i in range(n):
        result.append(i)

    return result
```

### Generator Function

```python
def generate_numbers(n):
    for i in range(n):
        yield i
```

```python
generator = generate_numbers(5)

print(next(generator))  # 0
print(next(generator))  # 1
print(next(generator))  # 2
```

## 3.2 Return vs Yield

| `return` | `yield` |
|---|---|
| Terminates function execution | Pauses function execution |
| Returns a result | Produces a value |
| Function state normally ends | Preserves execution state |
| Often used for complete results | Useful for incremental processing |

### Execution Flow

```text
Function called
      ↓
Generator object created
      ↓
next() → yield value → Pause
      ↓
next() → Resume → yield value
      ↓
Function ends → StopIteration
```

## 3.3 Generator Expression

Similar to list comprehension but uses parentheses.

```python
# List comprehension
squares = [x**2 for x in range(5)]

# Generator expression
generator = (x**2 for x in range(5))

print(list(generator))
# [0, 1, 4, 9, 16]
```

### Memory Comparison

```python
import sys

numbers_list = [x for x in range(100000)]
numbers_gen = (x for x in range(100000))

print(sys.getsizeof(numbers_list))
print(sys.getsizeof(numbers_gen))
```

The generator generally occupies much less memory here. `getsizeof()` measures the object's direct memory usage, excluding referenced objects.

## 3.4 Generator Exhaustion

```python
gen = (x for x in range(3))

print(list(gen))  # [0, 1, 2]
print(list(gen))  # []
```

An exhausted generator must be recreated to repeat processing.

## 3.5 Yield From

Delegates iteration to another iterable.

```python
def combined_data():
    yield from [1, 2, 3]
    yield from [4, 5, 6]

print(list(combined_data()))
# [1, 2, 3, 4, 5, 6]
```

---

# 4. Practical Generator Examples

## 4.1 Large JSONL Dataset Loader

```python
import json


def load_dataset(path):

    with open(path, encoding="utf-8") as file:
        for line in file:
            yield json.loads(line)
```

```python
for record in load_dataset("dataset.jsonl"):
    print(record)
```

Only the current record needs to be processed at a time.

## 4.2 Batch Processing

```python
from itertools import islice


def create_batches(data, batch_size):

    if batch_size <= 0:
        raise ValueError("Invalid batch size")

    iterator = iter(data)

    while batch := list(islice(iterator, batch_size)):
        yield batch
```

```python
data = range(1, 11)

for batch in create_batches(data, 3):
    print(batch)
```

```text
[1, 2, 3]
[4, 5, 6]
[7, 8, 9]
[10]
```

Useful for batch inference and embedding generation.

## 4.3 Simulated LLM Response Streaming

```python
import time


def stream_response(text):

    for word in text.split():
        time.sleep(0.2)
        yield word + " "
```

```python
for chunk in stream_response("AI is changing the world"):
    print(chunk, end="", flush=True)
```

This simulates streaming. Actual LLM APIs return incremental response chunks.

## 4.4 Document Chunking

```python
def chunk_text(text, chunk_size=3):

    if chunk_size <= 0:
        raise ValueError("Invalid chunk size")

    words = text.split()

    for i in range(0, len(words), chunk_size):
        yield " ".join(words[i:i + chunk_size])
```

```python
text = "Python is useful for building AI applications"

print(list(chunk_text(text)))
```

```python
['Python is useful', 'for building AI', 'applications']
```

This is basic word-based chunking. Production RAG applications often require token-aware or semantic chunking.

---

# 5. Decorators

A decorator is a callable that extends or modifies another function's behaviour without directly changing its original implementation.

**AI use cases:**

- Execution time measurement
- Logging
- Rate limiting
- Authentication
- Caching
- Retry mechanisms
- Input validation

## 5.1 Basic Decorator

```python
from functools import wraps


def my_decorator(func):

    @wraps(func)
    def wrapper(*args, **kwargs):

        print("Before execution")

        result = func(*args, **kwargs)

        print("After execution")

        return result

    return wrapper
```

```python
@my_decorator
def greet():
    print("Hello AI")

greet()
```

```text
Before execution
Hello AI
After execution
```

### How Decorators Work

```python
@my_decorator
def greet():
    print("Hello")
```

Equivalent to:

```python
def greet():
    print("Hello")

greet = my_decorator(greet)
```

## 5.2 Why Use `@wraps`?

`functools.wraps` preserves information about the original function.

- Function name
- Docstring
- Annotations
- Access to the original function through `__wrapped__`

```python
print(greet.__name__)
# greet
```

Use `@wraps` when writing function decorators.

---

# 6. Practical Decorator Examples

## 6.1 Execution Time Decorator

Measure model inference latency.

```python
from functools import wraps
from time import perf_counter


def timer(func):

    @wraps(func)
    def wrapper(*args, **kwargs):

        start = perf_counter()

        try:
            return func(*args, **kwargs)

        finally:
            duration = perf_counter() - start
            print(f"{func.__name__}: {duration:.4f}s")

    return wrapper
```

```python
@timer
def inference():
    return sum(range(1000000))

result = inference()
```

The execution time is displayed even if the function fails.

## 6.2 Logging Decorator

```python
import logging
from functools import wraps

logger = logging.getLogger(__name__)


def log_execution(func):

    @wraps(func)
    def wrapper(*args, **kwargs):

        logger.info("Starting %s", func.__name__)

        try:
            result = func(*args, **kwargs)

        except Exception:
            logger.exception("Failed: %s", func.__name__)
            raise

        logger.info("Completed %s", func.__name__)

        return result

    return wrapper
```

```python
@log_execution
def predict(text):
    return text.lower()

predict("HELLO AI")
```

Avoid logging sensitive user inputs and API credentials.

## 6.3 Input Validation Decorator

```python
def validate_prompt(func):

    @wraps(func)
    def wrapper(prompt, *args, **kwargs):

        if not isinstance(prompt, str):
            raise TypeError("Prompt must be a string")

        if not prompt.strip():
            raise ValueError("Empty prompt")

        return func(prompt, *args, **kwargs)

    return wrapper
```

```python
@validate_prompt
def generate(prompt):
    return f"Response to: {prompt}"

print(generate("Explain AI"))
```

```text
Response to: Explain AI
```

## 6.4 Parameterized Decorator

A decorator that accepts configuration arguments.

### Retry Decorator

```python
import time
from functools import wraps


def retry(max_attempts=3):

    if max_attempts < 1:
        raise ValueError("Invalid attempt count")

    def decorator(func):

        @wraps(func)
        def wrapper(*args, **kwargs):

            for attempt in range(max_attempts):

                try:
                    return func(*args, **kwargs)

                except (TimeoutError, ConnectionError):

                    if attempt == max_attempts - 1:
                        raise

                    time.sleep(2 ** attempt)

        return wrapper

    return decorator
```

```python
@retry(max_attempts=3)
def call_api():
    return "Response received"

print(call_api())
```

Retry only temporary failures and operations that are safe to repeat.

---

# 7. Built-in and Standard Library Decorators

| Decorator | Purpose |
|---|---|
| `@staticmethod` | Utility method |
| `@classmethod` | Class-level method |
| `@property` | Controlled attribute access |
| `@abstractmethod` | Define required methods |
| `@dataclass` | Generate standard class methods |
| `@wraps` | Preserve function metadata |
| `@lru_cache` | Cache previous results |
| `@cache` | Unbounded result caching |

## 7.1 Caching with `lru_cache`

Caching stores previously computed results to avoid repeated calculations.

```python
from functools import lru_cache


@lru_cache(maxsize=128)
def expensive_operation(text):

    print("Processing...")

    return text.upper()
```

```python
print(expensive_operation("python"))
print(expensive_operation("python"))
```

```text
Processing...
PYTHON
PYTHON
```

### Cache Information

```python
print(expensive_operation.cache_info())
```

```text
CacheInfo(hits=1, misses=1, maxsize=128, currsize=1)
```

```python
expensive_operation.cache_clear()
```

### Important Limitations

- Arguments must be hashable.
- Cached results consume memory.
- Cache entries can become outdated.
- Avoid caching sensitive information without appropriate isolation.
- Include model version and relevant settings in AI cache keys.
- `lru_cache` does not provide automatic time-based expiration.

---

# 8. Multiple Decorators

A function can have multiple decorators.

```python
@timer
@retry(max_attempts=3)
@validate_prompt
def generate_response(prompt):
    return prompt.upper()
```

Equivalent to:

```python
generate_response = timer(
    retry(max_attempts=3)(
        validate_prompt(generate_response)
    )
)
```

### Execution Order

```text
Timer starts
    ↓
Retry handler
    ↓
Prompt validation
    ↓
Original function
    ↓
Timer ends
```

Decorators are applied from bottom to top. During a call, the outer wrapper executes first.

Changing decorator order can change application behaviour.

---

# 9. Useful Itertools Functions

```python
import itertools
```

| Function | Purpose |
|---|---|
| `islice()` | Extract a portion of an iterable |
| `chain()` | Combine iterables |
| `count()` | Generate sequential numbers |
| `cycle()` | Repeat iterable elements |
| `repeat()` | Repeat a value |
| `groupby()` | Group consecutive matching values |
| `batched()` | Create batches, Python 3.12+ |
| `product()` | Generate Cartesian combinations |

### Combining Datasets

```python
from itertools import chain

data1 = [1, 2, 3]
data2 = [4, 5, 6]

combined = chain(data1, data2)

print(list(combined))
# [1, 2, 3, 4, 5, 6]
```

### Hyperparameter Combinations

```python
from itertools import product

learning_rates = [0.01, 0.001]
batch_sizes = [16, 32]

for combination in product(learning_rates, batch_sizes):
    print(combination)
```

```text
(0.01, 16)
(0.01, 32)
(0.001, 16)
(0.001, 32)
```

---

# 10. Important Production Concepts

## Lazy vs Eager Evaluation

| Eager Evaluation | Lazy Evaluation |
|---|---|
| Computes results immediately | Computes results when required |
| Often uses more memory | Can reduce memory usage |
| List comprehension | Generator expression |
| Suitable for reusable collections | Suitable for streaming |

## Iterator vs Generator

| Iterator | Generator |
|---|---|
| Implements iterator protocol | Automatically implements iterator protocol |
| Can be created using a class | Commonly created using `yield` |
| State may require manual management | State maintained automatically |
| More control over behaviour | Less implementation code |

Every generator object is an iterator, but every iterator is not necessarily a generator.

## Common Mistakes

| Mistake | Better Approach |
|---|---|
| Forgetting `return result` in decorators | Preserve the original return value |
| Forgetting `@wraps` | Preserve function metadata |
| Reusing exhausted generators | Create a new generator |
| Converting large generators into lists | Process incrementally |
| Infinite generators without limits | Use `islice()` or stopping conditions |
| Retrying every exception | Retry temporary failures |
| Caching mutable arguments | Use hashable arguments |
| Timing only generator creation | Measure actual iteration |

**Important:** A standard timing decorator around a generator function measures generator creation. To measure processing time, you must time its consumption.

---

# 11. Practice Problems

## 🟢 Beginner

1. Create an iterator from a list and retrieve elements using `next()`.
2. Create a custom iterator that generates numbers from 1 to 100.
3. Create a generator that produces even numbers.
4. Create a generator that produces squares of numbers.
5. Generate Fibonacci numbers using `yield`.
6. Create a decorator that prints a function's name.
7. Create a decorator that counts function calls.
8. Create a decorator that converts a function's string output into uppercase.

## 🟡 Intermediate

### Problem 9. Dataset Batch Generator

```python
data = range(1, 24)
batch_size = 5
```

Implement:

```python
def batch_generator(data, batch_size):
    pass
```

Requirements:

- Support lists and generators.
- Preserve remaining elements.
- Reject invalid batch sizes.
- Avoid loading the entire dataset.

### Problem 10. Document Chunk Generator

```python
text = "AI engineering involves building deploying and maintaining intelligent applications"
```

Implement:

```python
def chunk_text(text, chunk_size=4, overlap=1):
    pass
```

Generate overlapping word-based chunks.

Validate that:

```python
0 <= overlap < chunk_size
```

Avoid unnecessary final chunks containing only overlapping words.

### Problem 11. Performance Monitoring Decorator

Implement:

```python
@monitor
def predict(text):
    return text.lower()
```

Track:

- Function name
- Execution time
- Total calls
- Successful calls
- Failed calls

### Problem 12. AI Response Cache

Use `@lru_cache` to simulate an expensive AI operation.

Track:

- Cache hits
- Cache misses
- Execution time
- Cache size

Compare repeated calls with and without caching.

---

## 🔴 Advanced

### Problem 13. Streaming JSONL Validator

Create a generator that reads a JSONL dataset.

```python
def stream_valid_records(path):
    pass
```

Requirements:

- Read one record at a time.
- Validate required fields.
- Skip corrupted records.
- Log failed line numbers.
- Yield only valid records.

### Problem 14. Configurable Retry Decorator

```python
@retry(
    max_attempts=3,
    initial_delay=1,
    backoff_factor=2
)
def call_llm():
    pass
```

Implement:

- Configurable attempts
- Exponential backoff
- Random jitter
- Temporary exception handling
- Final exception propagation
- Retry logging

### Problem 15. Lazy Data Processing Pipeline

```python
raw_data = [
    "  HELLO AI ",
    None,
    " Machine Learning ",
    "",
    " PYTHON "
]
```

Create separate generators for:

```python
def remove_invalid(data):
    pass

def clean_text(data):
    pass

def tokenize(data):
    pass

def create_batches(data, batch_size):
    pass
```

Connect all generators without creating intermediate lists of the complete dataset.

---

# 12. Mini Project: Memory-Efficient AI Data Pipeline

Build a streaming data pipeline for processing large AI datasets.

### Architecture

```text
Raw JSONL Dataset
       ↓
Record Generator
       ↓
Validation Generator
       ↓
Text Cleaning Generator
       ↓
Batch Generator
       ↓
Simulated Model Inference
       ↓
JSONL Output
```

### Required Decorators

| Decorator | Responsibility |
|---|---|
| `@timer` | Measure execution time |
| `@log_execution` | Record application events |
| `@retry` | Recover from temporary failures |
| `@validate_input` | Validate model inputs |
| `@lru_cache` | Cache deterministic preprocessing |

### Requirements

- Generate 50,000 sample records.
- Read records incrementally.
- Remove invalid records.
- Normalize text.
- Create batches of 32 records.
- Simulate model inference.
- Save predictions incrementally.
- Track processing failures.
- Measure peak memory using `tracemalloc`.
- Compare list-based and generator-based approaches.
- Write at least 10 test cases.

### Expected Report Format

```text
AI DATA PIPELINE REPORT

Total Records:
Valid Records:
Rejected Records:
Total Batches:
Successful Predictions:
Failed Predictions:
Total Execution Time:
Peak Memory Usage:
Records Per Second:
Cache Hits:
Cache Misses:
```

**Challenge:** Increase the dataset from 50,000 to 500,000 records while keeping peak memory approximately bounded for fixed-size records and batches.

---

# 13. Interview Questions

1. What is the difference between an iterable and an iterator?
2. How do `iter()` and `next()` work?
3. What is `StopIteration`?
4. What is the difference between `yield` and `return`?
5. Why are generators memory-efficient?
6. What happens when a generator is exhausted?
7. What is lazy evaluation?
8. What is the purpose of `yield from`?
9. How does a decorator work internally?
10. Why is `functools.wraps()` important?
11. How do parameterized decorators work?
12. How does decorator execution order affect behaviour?
13. How does `lru_cache` work?
14. How would you process a 20 GB dataset with 4 GB RAM?
15. How would you implement LLM response streaming?

### Predict the Output

```python
# Q1
gen = (x**2 for x in range(3))

print(next(gen))
print(list(gen))
print(list(gen))
```

```python
# Q2
def generate():
    yield 10
    yield 20
    return 30

print(list(generate()))
```

```python
# Q3
def decorator(func):
    def wrapper():
        print("A")
        func()
        print("B")
    return wrapper

@decorator
def test():
    print("C")

test()
```

```python
# Q4
numbers = iter([1, 2, 3])

print(next(numbers))
print(sum(numbers))
```

```python
# Q5
def generate():
    print("Started")
    yield 100

g = generate()

print("Created")
print(next(g))
```

## Study Priority

| Topic | Priority |
|---|---|
| Generators and yield | Very High |
| Decorators | Very High |
| Lazy evaluation | Very High |
| Batch processing | Very High |
| Streaming datasets | Very High |
| Execution monitoring | Very High |
| Caching | High |
| Iterator protocol | High |
| Parameterized decorators | High |
| Itertools | High |
| Custom iterator classes | Medium |

**Recommended study time:** 3–4 hours plus mini-project practice.

**Key takeaway:** Decorators help you implement reusable application behaviour. Generators and iterators help you process large amounts of data efficiently. All three are directly relevant to AI inference services, streaming APIs, RAG pipelines and production monitoring.