# 05. Exception Handling

## 1. What is Exception Handling?

An exception is an error that occurs during program execution and interrupts the normal flow of a program.

Exception handling allows applications to manage errors gracefully, recover when possible and report failures clearly.

**AI use cases:** API failures, invalid user inputs, missing datasets, model loading errors, network timeouts and malformed LLM responses.

---

## 2. Types of Errors

| Error Type | Description | Example |
|---|---|---|
| Syntax Error | Invalid Python syntax | Missing `:` |
| Runtime Error | Error during execution | Division by zero |
| Logical Error | Incorrect program logic | Wrong accuracy formula |

### Common Built-in Exceptions

| Exception | Reason |
|---|---|
| `ValueError` | Invalid value |
| `TypeError` | Invalid data type for an operation |
| `ZeroDivisionError` | Division by zero |
| `IndexError` | Invalid sequence index |
| `KeyError` | Missing dictionary key |
| `FileNotFoundError` | File does not exist |
| `NameError` | Undefined variable |
| `AttributeError` | Missing object attribute |
| `ImportError` | Import failure |
| `ModuleNotFoundError` | Module not found |
| `PermissionError` | Insufficient permissions |
| `TimeoutError` | Operation timed out |
| `ConnectionError` | Connection failure |
| `MemoryError` | Memory allocation failure |
| `AssertionError` | Failed assertion |

---

# 3. Exception Handling Keywords

| Keyword | Purpose |
|---|---|
| `try` | Execute potentially failing code |
| `except` | Handle specific exceptions |
| `else` | Execute when `try` succeeds normally |
| `finally` | Execute cleanup code |
| `raise` | Explicitly trigger an exception |
| `assert` | Check assumptions during development |

## 3.1 Try and Except

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
```

**Output**

```text
Cannot divide by zero
```

## 3.2 Handling Multiple Exceptions

```python
try:
    number = int("abc")
    result = 100 / number

except ValueError:
    print("Invalid number")

except ZeroDivisionError:
    print("Number cannot be zero")
```

**Output**

```text
Invalid number
```

### Multiple Exceptions in One Block

```python
try:
    number = int(None)

except (ValueError, TypeError) as error:
    print(error)
```

## 3.3 Accessing Exception Details

```python
try:
    result = 10 / 0

except ZeroDivisionError as error:
    print(type(error).__name__)
    print(error)
```

```text
ZeroDivisionError
division by zero
```

---

# 4. Try, Except, Else and Finally

```python
try:
    number = int("10")
    result = 100 / number

except ValueError:
    print("Invalid input")

except ZeroDivisionError:
    print("Division by zero")

else:
    print("Result:", result)

finally:
    print("Execution completed")
```

**Output**

```text
Result: 10.0
Execution completed
```

### Execution Flow

```text
try
 ├── Success → else
 └── Matching error → except
             ↓
          finally
```

An unhandled exception also runs `finally` during normal exception propagation.

### When to Use

- `try` for risky operations.
- `except` for expected failures.
- `else` for success-dependent operations.
- `finally` for resource cleanup.

---

# 5. Raise Keyword

Used to manually trigger an exception when a condition is invalid.

```python
def validate_score(score: float) -> float:
    if not 0 <= score <= 1:
        raise ValueError("Score must be between 0 and 1")

    return score
```

```python
print(validate_score(0.95))  # 0.95
print(validate_score(1.5))   # ValueError
```

### AI Example: Model Input Validation

```python
def validate_prompt(prompt: str) -> str:

    if not isinstance(prompt, str):
        raise TypeError("Prompt must be a string")

    if not prompt.strip():
        raise ValueError("Prompt cannot be empty")

    return prompt.strip()
```

**Rule:** Use `TypeError` for incorrect types and `ValueError` for unacceptable values of an appropriate type.

---

# 6. Custom Exceptions

Custom exceptions represent application-specific failures.

```python
class InvalidPromptError(Exception):
    pass


class ModelNotFoundError(Exception):
    pass


class TokenLimitError(Exception):
    pass
```

### Practical Example

```python
def validate_tokens(tokens, limit=4096):

    if tokens > limit:
        raise TokenLimitError(
            f"Token limit exceeded: {tokens}/{limit}"
        )

    return True
```

```python
try:
    validate_tokens(5000)

except TokenLimitError as error:
    print(error)
```

```text
Token limit exceeded: 5000/4096
```

### Custom Exception Hierarchy

```python
class AIApplicationError(Exception):
    pass


class ModelError(AIApplicationError):
    pass


class APIError(AIApplicationError):
    pass


class ValidationError(AIApplicationError):
    pass
```

A shared parent exception allows related application errors to be handled together.

---

# 7. Exception Propagation

When a function does not handle an exception, Python passes it to the calling function.

```python
def divide(a, b):
    return a / b


def calculate():
    return divide(10, 0)


try:
    calculate()

except ZeroDivisionError:
    print("Error handled by caller")
```

```text
Error handled by caller
```

Handle exceptions at the level where you can make a meaningful recovery decision.

---

# 8. Exception Chaining

Preserves the original error while providing more meaningful application context.

```python
def load_config(value):
    try:
        return int(value)

    except ValueError as error:
        raise ValidationError(
            "Invalid model configuration"
        ) from error
```

```python
load_config("invalid")
```

The traceback contains both the original `ValueError` and the new `ValidationError`.

### Re-raising an Exception

```python
try:
    result = 10 / 0

except ZeroDivisionError:
    print("Calculation failed")
    raise
```

A bare `raise` re-raises the current exception.

---

# 9. Finally and Context Managers

## Using Finally

```python
file = open("data.txt", "r", encoding="utf-8")

try:
    content = file.read()

finally:
    file.close()
```

## Using Context Manager

```python
try:
    with open("data.txt", "r", encoding="utf-8") as file:
        content = file.read()

except FileNotFoundError:
    print("Dataset not found")
```

The `with` statement automatically handles resource cleanup.

**AI applications:**

- Dataset files
- Model configuration files
- Database resources
- Network clients

---

# 10. Assert Statement

Used to verify assumptions during development and testing.

```python
accuracy = 0.95

assert 0 <= accuracy <= 1
```

```python
accuracy = 1.5

assert 0 <= accuracy <= 1, "Invalid accuracy"
```

```text
AssertionError: Invalid accuracy
```

### Assert vs Raise

| Assert | Raise |
|---|---|
| Testing and debugging | Runtime error handling |
| Checks assumptions | Enforces validation |
| Can be disabled using optimization | Remains active |
| Raises `AssertionError` | Can raise different exceptions |

**Production rule:** Use explicit exceptions for input validation. Python optimization can disable assertions.

---

# 11. Logging Exceptions

Logging helps developers investigate application failures.

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logger = logging.getLogger(__name__)
```

```python
try:
    result = 10 / 0

except ZeroDivisionError:
    logger.exception("Calculation failed")
```

`logger.exception()` records the error message and traceback when called inside an exception handler.

### Logging Levels

| Level | Purpose |
|---|---|
| `DEBUG` | Detailed debugging information |
| `INFO` | Normal application events |
| `WARNING` | Potential problems |
| `ERROR` | Failed operation |
| `CRITICAL` | Severe application failure |

Avoid logging API keys, passwords, sensitive user prompts and personal information.

---

# 12. Retry Mechanism

Retries help recover from temporary failures.

### Retryable vs Non-Retryable Errors

| Error | Retry? |
|---|---|
| Network timeout | Usually yes |
| Temporary connection failure | Usually yes |
| Temporary rate limit (429) | Usually yes |
| Server unavailable (503) | Usually yes |
| Invalid API key (401) | No |
| Invalid input (400) | No |
| Invalid configuration | No |
| Missing local dataset | Usually no |

### Exponential Backoff

Increase the waiting time after each failed attempt.

```text
Attempt 1 → Failure → Wait 1 second
Attempt 2 → Failure → Wait 2 seconds
Attempt 3 → Failure → Wait 4 seconds
Attempt 4 → Final attempt
```

### Implementation

```python
import time


def retry(func, max_attempts=3):

    if max_attempts < 1:
        raise ValueError("At least one attempt required")

    for attempt in range(max_attempts):

        try:
            return func()

        except (TimeoutError, ConnectionError):

            if attempt == max_attempts - 1:
                raise

            delay = 2 ** attempt
            time.sleep(delay)
```

### Testing with a Simulated API

```python
attempts = iter([False, False, True])


def mock_api():
    if not next(attempts):
        raise TimeoutError("API timeout")

    return "Response received"


print(retry(mock_api))
```

```text
Response received
```

**Production considerations:**

- Set request timeouts.
- Limit retry attempts.
- Add random jitter to retry delays.
- Respect server-provided `Retry-After` instructions.
- Avoid duplicate operations and unexpected API charges.
- Catch the specific exceptions raised by your API library.

---

# 13. Practical AI Implementation

## Example 1. Handling Invalid LLM JSON Responses

```python
import json


def parse_response(response: str) -> dict:

    try:
        data = json.loads(response)

    except json.JSONDecodeError as error:
        raise ValueError("Invalid JSON response") from error

    if not isinstance(data, dict):
        raise TypeError("Expected a JSON object")

    if "answer" not in data:
        raise ValueError("Missing answer field")

    return data
```

```python
response = '{"answer": "Machine Learning"}'

print(parse_response(response))
```

```python
{'answer': 'Machine Learning'}
```

## Example 2. Safe Model Loading

```python
from pathlib import Path


def load_model_file(path: str) -> bytes:

    try:
        return Path(path).read_bytes()

    except FileNotFoundError as error:
        raise ModelNotFoundError(
            "Model file does not exist"
        ) from error

    except PermissionError as error:
        raise ModelError(
            "Model file access denied"
        ) from error
```

This example reads raw file bytes. Actual model loading requires the appropriate model framework.

## Example 3. Batch Prediction Error Handling

```python
def process_batch(scores):

    results = []
    errors = []

    for index, score in enumerate(scores):

        try:
            score = float(score)

            if not 0 <= score <= 1:
                raise ValueError("Invalid score")

            results.append(score)

        except (ValueError, TypeError):
            errors.append({
                "index": index,
                "error": "Invalid score"
            })

    return results, errors
```

```python
scores = [0.95, "invalid", 0.80, None, 1.5]

results, errors = process_batch(scores)

print(results)
print(errors)
```

```python
[0.95, 0.8]

[
    {'index': 1, 'error': 'Invalid score'},
    {'index': 3, 'error': 'Invalid score'},
    {'index': 4, 'error': 'Invalid score'}
]
```

One invalid record does not interrupt the entire batch.

---

# 14. Common Mistakes

### Mistake 1. Silently Ignoring Errors

```python
# Bad
try:
    result = 10 / 0
except:
    pass
```

```python
# Better
try:
    result = 10 / 0
except ZeroDivisionError:
    logger.exception("Division failed")
```

### Mistake 2. Catching General Exceptions First

```python
# Incorrect ordering
try:
    int("abc")

except Exception:
    print("General error")

except ValueError:
    print("Invalid value")
```

Always place specific exception handlers before general handlers.

### Mistake 3. Returning From Finally

```python
def example():
    try:
        return 10
    finally:
        return 20
```

The final return overrides the earlier return and can suppress exceptions. Avoid this pattern.

### Production Best Practices

- Catch specific exceptions.
- Keep `try` blocks small.
- Never silently ignore unexpected failures.
- Preserve original tracebacks.
- Validate inputs before processing.
- Retry only temporary failures.
- Use context managers for resources.
- Separate internal error details from user-facing messages.
- Test failure scenarios alongside successful scenarios.

---

# 15. Practice Problems

## 🟢 Beginner

1. Handle division by zero.
2. Convert a string into an integer and handle invalid input.
3. Handle an invalid list index.
4. Handle a missing dictionary key.
5. Handle a missing text file.
6. Create a function that raises `ValueError` for negative numbers.
7. Implement a calculator using `try`, `except`, `else` and `finally`.
8. Create a custom `InvalidAgeError` exception.

## 🟡 Intermediate

### Problem 9. Model Accuracy Validation

```python
def calculate_accuracy(correct, total):
    pass
```

Handle:

- Zero total predictions
- Negative values
- Incorrect data types
- Correct predictions greater than total predictions

### Problem 10. Prompt Validator

```python
def validate_prompt(prompt, max_length=500):
    pass
```

Create custom exceptions for:

- Empty prompt
- Invalid data type
- Character limit exceeded

### Problem 11. JSON Response Parser

```python
responses = [
    '{"answer": "Python"}',
    "Invalid JSON",
    '{"result": "AI"}',
    None,
    '{"answer": null}'
]
```

Separate valid and invalid responses. Record the reason for each failure.

A valid answer must be a non-empty string.

### Problem 12. Dataset Cleaning

```python
data = ["100", "85", None, "abc", "-20", "95"]
```

- Convert valid values into integers.
- Accept only values between 0 and 100.
- Store invalid record indices.
- Calculate the average of valid values.
- Handle a dataset containing no valid values.

## 🔴 Advanced

### Problem 13. API Retry System

```python
def call_api_with_retry(func, max_attempts=3):
    pass
```

Implement:

- Exponential backoff
- Timeout handling
- Connection error handling
- Retry logging
- Maximum attempt validation
- Final exception propagation

Test using simulated API failures.

### Problem 14. Exception Hierarchy

Create the following hierarchy.

```text
AIApplicationError
    ├── ValidationError
    │     ├── InvalidPromptError
    │     └── TokenLimitError
    ├── ModelError
    │     ├── ModelNotFoundError
    │     └── InferenceError
    └── APIError
          ├── APITimeoutError
          └── RateLimitError
```

Demonstrate handling individual exceptions and related exception groups through their parent classes.

### Problem 15. Batch Inference Pipeline

```python
requests = [
    {"id": 1, "prompt": "Explain AI"},
    {"id": 2, "prompt": ""},
    {"id": 3, "prompt": None},
    {"id": 4},
    {"id": 5, "prompt": "Explain ML"}
]
```

Process every request independently and generate a report containing:

- Total requests
- Successful requests
- Failed requests
- Failure reasons
- Success percentage

---

# 16. Mini Project: Fault-Tolerant AI Request Handler

Extend your previous OOP-based AI inference project.

### Components

| Component | Responsibility |
|---|---|
| `PromptValidator` | Validate user input |
| `MockLLM` | Simulate responses and failures |
| `RetryHandler` | Manage temporary failures |
| `ResponseParser` | Validate JSON responses |
| `RequestHandler` | Coordinate request execution |
| `MetricsTracker` | Track successes, failures and retries |

### Requirements

- Create custom exceptions.
- Validate user prompts.
- Simulate API timeouts.
- Implement exponential backoff.
- Handle malformed JSON.
- Log failures with tracebacks.
- Return structured error responses.
- Track request latency.
- Limit retry attempts.
- Write at least 10 test cases.

### Expected Successful Response

```python
{
    "success": True,
    "data": "AI is artificial intelligence.",
    "error": None,
    "attempts": 1
}
```

### Expected Failure Response

```python
{
    "success": False,
    "data": None,
    "error": {
        "type": "InvalidPromptError",
        "message": "Prompt cannot be empty"
    },
    "attempts": 0
}
```

### Test Scenarios

| Scenario | Expected Behaviour |
|---|---|
| Valid prompt | Success |
| Empty prompt | Validation failure |
| Missing prompt | Validation failure |
| Invalid prompt type | Validation failure |
| First request times out | Retry |
| Temporary failure followed by success | Recovery |
| All attempts fail | Final failure |
| Invalid JSON | Parsing failure |
| Missing response field | Schema failure |
| Invalid API credentials | Fail without retry |

---

# 17. Interview Questions

1. What is the difference between an error and an exception?
2. Explain `try`, `except`, `else` and `finally`.
3. What is the difference between `raise` and `assert`?
4. Can one `try` block contain multiple `except` blocks?
5. What is exception propagation?
6. What is exception chaining?
7. Why should you avoid bare `except` blocks?
8. What is the difference between `Exception` and `BaseException`?
9. Why are context managers useful?
10. What is exponential backoff?
11. Which API errors should be retried?
12. How would you handle malformed LLM responses?
13. What is the difference between logging and printing?
14. How would you prevent one invalid record from failing an entire batch?
15. How would you design exception handling for a production AI application?

### Predict the Output

```python
# Q1
try:
    print(10 / 2)
except ZeroDivisionError:
    print("Error")
else:
    print("Success")
finally:
    print("Done")
```

```python
# Q2
try:
    print(int("AI"))
except ValueError:
    print("Invalid")
finally:
    print("Completed")
```

```python
# Q3
try:
    raise ValueError("Invalid input")
except Exception:
    print("A")
except ValueError:
    print("B")
```

```python
# Q4
def test():
    try:
        return 100
    finally:
        print("Cleanup")

print(test())
```

## Study Priority

| Topic | Priority |
|---|---|
| Try and except | Very High |
| Input validation | Very High |
| Custom exceptions | Very High |
| Exception logging | Very High |
| API failure handling | Very High |
| Retry and exponential backoff | Very High |
| Context managers | High |
| Exception chaining | High |
| Exception propagation | High |
| Assertions | Medium |

**Recommended study time:** 3–4 hours, plus mini-project practice.

**Key takeaway:** A working AI application handles successful requests. A production-ready AI application also handles invalid inputs, provider outages, unexpected responses and resource failures predictably. Learning these failure scenarios is essential for your AI Engineering goal.