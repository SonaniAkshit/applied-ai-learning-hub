# 12. Logging, Debugging, Pytest and HTTPX

## 1. Quick Overview

| Topic | Purpose | AI Engineering Use Case |
|---|---|---|
| Logging | Record application events | Monitor inference and API failures |
| Debugging | Identify and resolve bugs | Investigate incorrect predictions |
| Pytest | Automate software testing | Validate AI application behaviour |
| HTTPX | Communicate with HTTP APIs | Integrate LLMs and external services |

### Installation

Run inside your Jupyter Notebook.

```python
%pip install pytest pytest-cov httpx
```

Logging and debugging tools are included with Python.

---

# PART 1. Logging

## 2. What is Logging?

Logging records application events, errors and performance information during execution.

### Print vs Logging

| `print()` | `logging` |
|---|---|
| Simple output | Configurable event recording |
| No built-in severity levels | Multiple severity levels |
| Manual formatting | Automatic formatting |
| Useful during experimentation | Suitable for production monitoring |

## 2.1 Logging Levels

| Level | Value | Purpose |
|---|---:|---|
| DEBUG | 10 | Detailed debugging information |
| INFO | 20 | Normal application events |
| WARNING | 30 | Potential problems |
| ERROR | 40 | Failed operations |
| CRITICAL | 50 | Severe application failures |

## 2.2 Basic Logging

```python
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s - %(levelname)s - %(message)s",
    force=True
)

logger = logging.getLogger(__name__)

logger.debug("Processing input")
logger.info("Model loaded successfully")
logger.warning("High latency detected")
logger.error("Prediction failed")
logger.critical("Application unavailable")
```

`force=True` helps reset existing logging configuration during notebook practice. Avoid unnecessarily resetting application-wide logging in reusable modules.

## 2.3 Logging to a File

```python
logging.basicConfig(
    filename="app.log",
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s",
    encoding="utf-8",
    force=True
)

logger.info("Application started")
```

## 2.4 Logging Exceptions

```python
try:
    result = 10 / 0

except ZeroDivisionError:
    logger.exception("Calculation failed")
```

`logger.exception()` automatically records the traceback inside an exception handler.

## 2.5 AI Inference Monitoring

```python
from time import perf_counter


def predict(text: str) -> str:

    start = perf_counter()

    result = text.lower()

    latency = (perf_counter() - start) * 1000

    logger.info(
        "Prediction completed | latency_ms=%.3f",
        latency
    )

    return result
```

### What to Log in AI Applications

- Request ID
- Model name and version
- Response status
- Inference latency
- Token usage
- Estimated API cost
- Retry count
- Error type

Avoid logging API keys, passwords, sensitive prompts and private documents.

## 2.6 Important Logging Components

| Component | Responsibility |
|---|---|
| Logger | Generate log records |
| Handler | Decide where logs are sent |
| Formatter | Define log appearance |
| Filter | Control which records are processed |
| `StreamHandler` | Console logging |
| `FileHandler` | File logging |
| `RotatingFileHandler` | Limit log file size through rotation |

---

# PART 2. Debugging

## 3. What is Debugging?

Debugging is the process of identifying, investigating and fixing errors in a program.

### Types of Bugs

| Type | Example |
|---|---|
| Syntax error | Missing colon |
| Runtime error | Division by zero |
| Logical error | Incorrect accuracy calculation |
| Data error | Missing JSON field |
| Performance issue | Slow inference |
| Concurrency issue | Race condition |

## 3.1 Reading a Traceback

```python
def calculate_accuracy(correct, total):
    return correct / total


calculate_accuracy(90, 0)
```

```text
Traceback (most recent call last):
  ...
  return correct / total

ZeroDivisionError: division by zero
```

### How to Investigate

1. Read the final exception message.
2. Identify the failing line.
3. Inspect the input values.
4. Find the root cause.
5. Fix the problem.
6. Add a test to prevent recurrence.

## 3.2 Breakpoint

`breakpoint()` pauses program execution and opens the Python debugger.

```python
def calculate_accuracy(correct, total):

    breakpoint()

    return correct / total


calculate_accuracy(90, 100)
```

### Debugger Commands

| Command | Purpose |
|---|---|
| `n` | Execute next line |
| `s` | Step inside a function |
| `c` | Continue execution |
| `p variable` | Print variable |
| `pp variable` | Pretty-print variable |
| `l` | Display surrounding code |
| `w` | Show call stack |
| `r` | Continue until function returns |
| `q` | Quit debugger |

## 3.3 Jupyter Debugging

After an exception occurs, run:

```python
%debug
```

Automatically enter debugging mode after exceptions:

```python
%pdb on
```

Disable it:

```python
%pdb off
```

## 3.4 Performance Debugging

```python
%time sum(range(1000000))
```

```python
%timeit sum(range(1000000))
```

| Command | Purpose |
|---|---|
| `%time` | Measure a single execution |
| `%timeit` | Benchmark repeated executions |
| `%%time` | Measure complete notebook cell |
| `%debug` | Investigate previous exception |
| `%pdb` | Configure automatic debugging |

---

# PART 3. Pytest

## 4. What is Pytest?

Pytest is a Python testing framework used to automatically verify application behaviour.

**AI use cases:**

- Testing preprocessing functions
- Validating model inputs
- Checking API responses
- Testing error handling
- Preventing regressions
- Testing RAG retrieval logic

### Types of Testing

| Type | Purpose |
|---|---|
| Unit testing | Test individual functions |
| Integration testing | Test connected components |
| End-to-end testing | Test complete application workflow |
| Regression testing | Ensure existing functionality still works |
| Performance testing | Measure latency and throughput |

## 4.1 Basic Pytest Example

Pytest works best with `.py` files. You can create these directly from Jupyter using `%%writefile`.

### Cell 1: Create Application File

```python
%%writefile calculator.py

def add(a, b):
    return a + b


def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")

    return a / b
```

### Cell 2: Create Test File

```python
%%writefile test_calculator.py

from calculator import add, divide


def test_add():
    assert add(2, 3) == 5


def test_divide():
    assert divide(10, 2) == 5
```

### Cell 3: Execute Tests

```python
import sys

!{sys.executable} -m pytest test_calculator.py -v
```

**Expected output**

```text
test_add PASSED
test_divide PASSED

2 passed
```

### Pytest Naming Conventions

- Test files should use `test_*.py` or `*_test.py`.
- Test functions should start with `test_`.
- Test classes should start with `Test`.

---

## 5. Assertions

Assertions verify expected behaviour.

```python
assert 10 + 5 == 15
assert 10 > 5
assert "AI" in "AI Engineering"
assert [1, 2] == [1, 2]
assert None is None
```

### Floating-Point Comparison

```python
import pytest

assert 0.1 + 0.2 == pytest.approx(0.3)
```

Use `pytest.approx()` when comparing numerical results affected by floating-point precision.

---

## 6. Testing Exceptions

```python
import pytest

from calculator import divide


def test_divide_by_zero():

    with pytest.raises(ValueError):
        divide(10, 0)
```

### Checking the Error Message

```python
def test_error_message():

    with pytest.raises(
        ValueError,
        match="Cannot divide by zero"
    ):
        divide(10, 0)
```

---

## 7. Parameterized Testing

`@pytest.mark.parametrize` runs the same test with multiple inputs.

```python
import pytest


def classify(score):
    return "Positive" if score >= 0.5 else "Negative"


@pytest.mark.parametrize(
    "score, expected",
    [
        (0.90, "Positive"),
        (0.50, "Positive"),
        (0.49, "Negative"),
        (0.00, "Negative")
    ]
)
def test_classify(score, expected):

    assert classify(score) == expected
```

**Expected result:** Four test cases.

---

## 8. Pytest Fixtures

Fixtures provide reusable test data and setup logic.

```python
import pytest


@pytest.fixture
def sample_scores():

    return [0.85, 0.90, 0.95]


def test_max_score(sample_scores):

    assert max(sample_scores) == 0.95


def test_score_count(sample_scores):

    assert len(sample_scores) == 3
```

### Important Built-in Fixtures

| Fixture | Purpose |
|---|---|
| `tmp_path` | Temporary test directory |
| `monkeypatch` | Temporarily modify dependencies or variables |
| `capsys` | Capture printed output |
| `caplog` | Capture logging records |

### Testing File Handling

```python
def test_file_creation(tmp_path):

    file = tmp_path / "data.txt"

    file.write_text("AI Engineering", encoding="utf-8")

    assert file.exists()

    assert file.read_text(
        encoding="utf-8"
    ) == "AI Engineering"
```

---

## 9. Mocking

Mocking replaces external dependencies with controlled fake behaviour during tests.

**AI use cases:**

- Avoid paid LLM API calls during testing.
- Simulate network failures.
- Test rate-limit handling.
- Produce predictable model responses.

```python
from unittest.mock import Mock


def test_llm_response():

    mock_llm = Mock()

    mock_llm.generate.return_value = "Hello AI"

    result = mock_llm.generate("Hello")

    assert result == "Hello AI"

    mock_llm.generate.assert_called_once_with("Hello")
```

---

## 10. Important Pytest Commands

Run these commands in your activated terminal.

| Command | Purpose |
|---|---|
| `pytest` | Run discovered tests |
| `pytest -v` | Detailed output |
| `pytest -q` | Short output |
| `pytest -s` | Display print output |
| `pytest -x` | Stop at first failure |
| `pytest --lf` | Run previously failed tests |
| `pytest -k "predict"` | Select matching tests |
| `pytest --pdb` | Debug failed tests |
| `pytest --cov=src` | Measure code coverage with pytest-cov |
| `pytest --cov=src --cov-report=html` | Generate HTML coverage report |

For debugging the first failure:

```powershell
python -m pytest -x --pdb
```

Pytest supports automatically entering the debugger when a test fails. [pytest documentation](https://docs.pytest.org/en/stable/how-to/failures.html?utm_source=chatgpt.com)

**Important:** High code coverage does not guarantee correct AI behaviour. Model quality requires separate evaluation datasets and metrics.

---

# PART 4. HTTPX

## 11. What is HTTPX?

HTTPX is a Python HTTP client supporting synchronous and asynchronous API requests.

**AI use cases:**

- LLM API integration
- Embedding API requests
- Vector database communication
- External AI agent tools
- Microservice communication

## 11.1 HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Submit data |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

## 11.2 HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

---

# 12. Synchronous HTTP Requests

## 12.1 GET Request

```python
import httpx

url = "https://jsonplaceholder.typicode.com/posts/1"

response = httpx.get(url, timeout=10)

response.raise_for_status()

print(response.status_code)
print(response.json())
```

## 12.2 POST Request

```python
import httpx

url = "https://jsonplaceholder.typicode.com/posts"

payload = {
    "title": "AI Engineering",
    "body": "Learning HTTPX",
    "userId": 1
}

response = httpx.post(
    url,
    json=payload,
    timeout=10
)

response.raise_for_status()

print(response.json())
```

JSONPlaceholder is used here as a simulated API for practice.

## 12.3 Query Parameters

```python
params = {"userId": 1}

response = httpx.get(
    "https://jsonplaceholder.typicode.com/posts",
    params=params,
    timeout=10
)

response.raise_for_status()

print(response.json())
```

### Important Response Attributes

| Attribute | Purpose |
|---|---|
| `response.status_code` | HTTP status |
| `response.json()` | Parse JSON |
| `response.text` | Text response |
| `response.content` | Binary response |
| `response.headers` | Response headers |
| `response.elapsed` | Request duration |
| `response.raise_for_status()` | Raise an exception for non-success responses |

---

# 13. HTTPX Client and Connection Pooling

Reuse a client when making multiple requests to benefit from connection reuse.

```python
import httpx

with httpx.Client(
    base_url="https://jsonplaceholder.typicode.com",
    timeout=10
) as client:

    response1 = client.get("/posts/1")
    response2 = client.get("/posts/2")

    response1.raise_for_status()
    response2.raise_for_status()

    print(response1.json())
    print(response2.json())
```

---

# 14. Asynchronous HTTPX

Combine your previous AsyncIO knowledge with HTTPX.

```python
import asyncio
import httpx


async def fetch_post(client, post_id):

    response = await client.get(
        f"/posts/{post_id}"
    )

    response.raise_for_status()

    return response.json()
```

```python
async with httpx.AsyncClient(
    base_url="https://jsonplaceholder.typicode.com",
    timeout=10
) as client:

    results = await asyncio.gather(
        *(fetch_post(client, i) for i in range(1, 6))
    )

print(len(results))
```

**Expected output on successful requests**

```text
5
```

---

# 15. HTTPX Exception Handling

```python
import httpx


def fetch_data(url: str) -> dict:

    try:
        response = httpx.get(url, timeout=5)

        response.raise_for_status()

        return response.json()

    except httpx.TimeoutException:
        logger.warning("Request timed out")
        raise

    except httpx.HTTPStatusError as error:
        logger.error(
            "HTTP status: %s",
            error.response.status_code
        )
        raise

    except httpx.RequestError:
        logger.exception("Network request failed")
        raise

    except ValueError:
        logger.error("Invalid JSON response")
        raise
```

### Important HTTPX Exceptions

| Exception | Reason |
|---|---|
| `HTTPStatusError` | Unsuccessful HTTP status |
| `RequestError` | Request-related failure |
| `TimeoutException` | Operation timeout |
| `ConnectTimeout` | Connection timeout |
| `ReadTimeout` | Response read timeout |
| `WriteTimeout` | Request write timeout |
| `PoolTimeout` | Connection pool timeout |
| `ConnectError` | Connection failure |

---

# 16. Timeout and Connection Limits

```python
timeout = httpx.Timeout(
    connect=5.0,
    read=30.0,
    write=10.0,
    pool=5.0
)

limits = httpx.Limits(
    max_connections=20,
    max_keepalive_connections=10
)
```

```python
async with httpx.AsyncClient(
    timeout=timeout,
    limits=limits
) as client:

    response = await client.get(
        "https://jsonplaceholder.typicode.com/posts/1"
    )

    response.raise_for_status()
```

### Timeout Types

| Timeout | Controls |
|---|---|
| Connect | Establishing a connection |
| Read | Waiting for response data chunks |
| Write | Sending request data chunks |
| Pool | Waiting for an available connection |

These are operation-specific timeouts. Use an overall application deadline when the entire request must complete within a fixed duration.

---

# 17. Streaming Responses

Useful for LLM token streaming and large downloads.

```python
async with httpx.AsyncClient(timeout=30) as client:

    async with client.stream(
        "GET",
        "https://jsonplaceholder.typicode.com/posts"
    ) as response:

        response.raise_for_status()

        async for chunk in response.aiter_text():
            print(chunk, end="")
```

Actual LLM streaming may require parsing provider-specific events such as Server-Sent Events (SSE).

---

# 18. Combined Practical Implementation

## Build and Test an AI API Client

This example combines logging, exception handling, HTTPX, mocking and Pytest.

It runs offline without API keys or paid requests.

### Cell 1. Create AI Client

```python
%%writefile ai_client.py

import logging
import httpx

log = logging.getLogger(__name__)


def predict(client: httpx.Client, text: str) -> str:

    if not text.strip():
        raise ValueError("Empty input")

    try:
        response = client.post(
            "/predict",
            json={"text": text},
            timeout=5
        )

        log.info(
            "prediction status=%s",
            response.status_code
        )

        response.raise_for_status()

    except httpx.TimeoutException:
        log.warning("Prediction timed out")
        raise

    return response.json()["label"]
```

### Cell 2. Create Tests

```python
%%writefile test_ai_client.py

import logging
import httpx
import pytest

from ai_client import predict


@pytest.fixture
def client():

    def handler(request):

        assert request.method == "POST"
        assert request.url.path == "/predict"

        return httpx.Response(
            200,
            json={"label": "positive"}
        )

    with httpx.Client(
        base_url="https://ai.test",
        transport=httpx.MockTransport(handler)
    ) as c:

        yield c


def test_success(client, caplog):

    caplog.set_level(
        logging.INFO,
        logger="ai_client"
    )

    assert predict(client, "Great") == "positive"

    assert "status=200" in caplog.text


@pytest.mark.parametrize("text", ["", "   "])
def test_empty(client, text):

    with pytest.raises(ValueError, match="Empty input"):
        predict(client, text)


def test_timeout(caplog):

    def slow(request):

        raise httpx.ReadTimeout(
            "Too slow",
            request=request
        )

    with httpx.Client(
        base_url="https://ai.test",
        transport=httpx.MockTransport(slow)
    ) as c:

        with pytest.raises(httpx.ReadTimeout):
            predict(c, "Hello")

    assert "timed out" in caplog.text
```

### Cell 3. Run Tests

```python
import sys

!{sys.executable} -m pytest test_ai_client.py -q
```

**Verified result:** I ran these four test cases successfully. The environment also produced one dependency deprecation warning.

```text
.... [100%]
4 passed, 1 warning
```

### Concepts Covered

- HTTP POST requests
- Input validation
- Logging
- Exception handling
- Pytest fixtures
- Parameterized testing
- Mock HTTP responses
- Log verification

HTTPX provides `MockTransport` for controlled HTTP responses, and Pytest provides `caplog` for inspecting log records. [HTTPX](https://www.python-httpx.org/advanced/transports/?utm_source=chatgpt.com)

---

# 19. Practice Problems

## 🟢 Beginner

1. Create a logger using all five logging levels.
2. Save application logs into `application.log`.
3. Log a division-by-zero exception with its traceback.
4. Debug a function containing an incorrect accuracy formula.
5. Create five unit tests for arithmetic functions.
6. Test invalid inputs using `pytest.raises()`.
7. Send an HTTPX GET request and extract the response title.
8. Send a POST request containing JSON data.

## 🟡 Intermediate

### Problem 9. Model Prediction Logger

```python
predictions = [
    {"label": "Positive", "confidence": 0.95},
    {"label": "Negative", "confidence": 0.42},
    {"label": "Positive", "confidence": 1.5}
]
```

Implement:

- INFO for successful predictions.
- WARNING for confidence below 0.50.
- ERROR for invalid confidence.
- Log prediction processing duration.

### Problem 10. Parameterized Model Testing

```python
def classify(score: float) -> str:
    pass
```

Requirements:

- Scores ≥ 0.5 return Positive.
- Scores below 0.5 return Negative.
- Scores outside 0–1 raise `ValueError`.
- Incorrect data types raise `TypeError`.

Test at least eight inputs using `pytest.mark.parametrize`.

### Problem 11. Async API Performance

Fetch 20 posts using HTTPX.

Compare:

- Sequential execution
- Asynchronous execution
- Asynchronous execution with five concurrent requests

Measure latency, success rate and throughput.

### Problem 12. Mock API Testing

Use `httpx.MockTransport` to simulate:

- 200 success
- 400 invalid request
- 401 authentication failure
- 429 rate limit
- 500 server error
- Network timeout
- Invalid JSON

Verify application behaviour using Pytest.

---

## 🔴 Advanced

### Problem 13. Production Logging System

Implement:

- Console logging
- Rotating file logging
- Request IDs
- Execution duration
- Exception tracebacks
- Sensitive information filtering
- Configurable logging levels

### Problem 14. LLM Response Validation Tests

Use Pydantic to validate:

```python
{
    "answer": "Machine learning learns patterns.",
    "confidence": 0.95,
    "tokens": 150
}
```

Write tests for:

- Valid response
- Empty answer
- Missing fields
- Invalid confidence
- Negative token count
- Unexpected fields
- Malformed JSON

### Problem 15. Fault-Tolerant HTTP Client

Build an asynchronous HTTPX client supporting:

- Configurable timeouts
- Connection pooling
- Maximum three attempts
- Exponential backoff
- Retryable error classification
- Request logging
- Response validation
- Mock-based unit tests

---

# 20. Mini Project: Tested AI API Gateway

Combine all 12 Python fundamentals topics into a single project.

### Project Structure

```text
ai-api-gateway/
    ├── src/
    │   ├── __init__.py
    │   ├── client.py
    │   ├── config.py
    │   ├── schemas.py
    │   ├── logging_config.py
    │   └── retry.py
    ├── tests/
    │   ├── test_client.py
    │   ├── test_config.py
    │   ├── test_schemas.py
    │   └── test_retry.py
    ├── .env.example
    ├── .gitignore
    ├── requirements.txt
    ├── requirements-dev.txt
    └── README.md
```

### Requirements

- Validate requests using Pydantic.
- Use `httpx.AsyncClient`.
- Support concurrent requests.
- Enforce concurrency limits.
- Implement timeout and retry handling.
- Record latency and error information.
- Validate structured AI responses.
- Mock external API calls.
- Write at least 20 automated tests.
- Generate a test coverage report.

### Test Scenarios

| Scenario | Expected Behaviour |
|---|---|
| Valid prompt | Successful response |
| Empty prompt | Validation error |
| Invalid API key | Fail without retry |
| Temporary timeout | Retry when safe |
| Temporary rate limit | Respect retry policy |
| Invalid JSON | Parsing failure |
| Missing response fields | Validation failure |
| Server unavailable | Bounded retries |
| All attempts exhausted | Final failure |
| Sensitive input | Excluded from logs |

### Expected Performance Report

```text
AI API GATEWAY REPORT

Total Requests:
Successful Requests:
Failed Requests:
Retry Count:
Timeout Count:
Average Latency:
P95 Latency:
Requests Per Second:
Tests Passed:
Tests Failed:
Code Coverage:
```

**Target:** At least 85% code coverage as a practice goal, with explicit tests for critical failure paths.

---

# 21. Interview Questions

### Logging and Debugging

1. Why is logging preferred over print statements in production?
2. Explain the five logging levels.
3. What is the difference between `logger.error()` and `logger.exception()`?
4. How would you investigate slow LLM inference?
5. How would you prevent sensitive information from appearing in logs?

### Pytest

6. What is unit testing vs integration testing?
7. What is a Pytest fixture?
8. What is parameterized testing?
9. How do you test exceptions?
10. Why should external LLM API calls be mocked during unit tests?
11. What is code coverage?
12. How does software testing differ from AI model evaluation?

### HTTPX

13. What is the difference between synchronous and asynchronous HTTP clients?
14. What is connection pooling?
15. Explain connect, read, write and pool timeouts.
16. What is the purpose of `raise_for_status()`?
17. How would you handle HTTP 429 errors?
18. How would you test an API client without making real API requests?
19. How would you stream LLM responses?
20. How would you design a reliable external API integration?

**Supporting Python files**

```text
01-python-fundamentals/
    ├── 12-logging.ipynb
    ├── 13-debugging.ipynb
    ├── 14-pytest.ipynb
    ├── 15-httpx.ipynb
    └── practice/
        ├── calculator.py
        ├── test_calculator.py
        ├── ai_client.py
        └── test_ai_client.py
```

## Study Priority

| Topic | Priority | Estimated Time |
|---|---|---:|
| Logging | Very High | 1 hour |
| Debugging | Very High | 1 hour |
| Pytest | Very High | 2 hours |
| HTTPX | Very High | 2 hours |
| Combined mini-project | Very High | 4–6 hours |

**Total recommended time:** 10–12 hours, including practical implementation.

**My recommendation:** Treat the AI API Gateway as your Python fundamentals capstone project. Build it using proper `.py` modules and automated tests. Keep Jupyter notebooks for learning and experimentation.

Before moving to FastAPI, you should be able to independently build, validate, debug, monitor and test an asynchronous API client. That is a meaningful milestone toward becoming a production-ready AI Engineer.