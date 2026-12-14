# 01. Variables, Data Types and Operators

## 1. Variables

A variable is a name that refers to a value stored in memory.

Python is dynamically typed, meaning you don't need to explicitly declare a variable's data type.

```python
model_name = "GPT"
epochs = 10
learning_rate = 0.001
is_trained = True
```

### Variable Naming Rules

- Cannot start with a number.
- Cannot contain spaces.
- Cannot use Python keywords.
- Case-sensitive (`age` and `Age` are different).
- Use `snake_case` for variable names.

### Multiple Assignment

```python
x, y, z = 10, 20, 30
a = b = c = 100
```

### Swapping Variables

```python
a, b = 10, 20
a, b = b, a

print(a, b)  # 20 10
```

### Constants

Python uses uppercase naming conventions for constants but does not enforce immutability.

```python
MAX_TOKENS = 4096
BATCH_SIZE = 32
```

### Type Hinting

Helps improve code readability, maintainability and static type checking.

```python
model_name: str = "Llama"
temperature: float = 0.7
max_tokens: int = 1024
is_active: bool = True
```

Type hints do not enforce types at runtime.

---

## 2. Data Types

A data type defines the kind of value an object represents and the operations it supports.

| Data Type | Example | AI Use Case |
|---|---|---|
| `int` | `100` | Token count |
| `float` | `0.95` | Accuracy |
| `str` | `"Hello"` | User prompt |
| `bool` | `True` | Model status |
| `list` | `[1, 2, 3]` | Predictions |
| `tuple` | `(224, 224)` | Image dimensions |
| `set` | `{1, 2, 3}` | Unique labels |
| `dict` | `{"score": 0.9}` | API response |
| `NoneType` | `None` | Missing response |
| `complex` | `2+3j` | Signal processing |
| `bytes` | `b"data"` | Binary data |

### Checking Data Types

```python
accuracy = 0.95

print(type(accuracy))             # <class 'float'>
print(isinstance(accuracy, float)) # True
```

### Mutable vs Immutable

| Mutable | Immutable |
|---|---|
| List | Integer |
| Dictionary | Float |
| Set | String |
| Bytearray | Tuple |
| | Boolean |

**Mutable:** Object can be modified after creation.

**Immutable:** Object cannot be modified after creation.

```python
# Mutable
scores = [80, 90]
scores[0] = 95
print(scores)  # [95, 90]

# Immutable
name = "Python"
# name[0] = "J"  # TypeError
```

### Variable Reference

```python
a = [1, 2, 3]
b = a

b.append(4)

print(a)  # [1, 2, 3, 4]
```

Both variables refer to the same list.

Use `.copy()` to create a separate shallow copy.

```python
b = a.copy()
```

---

## 3. Type Conversion

Converting one data type into another.

### Implicit Conversion

Python automatically converts compatible types during operations.

```python
x = 10
y = 2.5

result = x + y

print(result)        # 12.5
print(type(result))  # <class 'float'>
```

### Explicit Conversion

```python
print(int("100"))      # 100
print(float("0.95"))   # 0.95
print(str(100))        # "100"
print(int(9.8))        # 9
print(bool(0))         # False
print(list("AI"))      # ['A', 'I']
```

### Truthy and Falsy Values

| Falsy | Truthy |
|---|---|
| `0` | `1` |
| `0.0` | `-10` |
| `""` | `"False"` |
| `[]` | `[0]` |
| `{}` | `{"x": 0}` |
| `None` | `"0"` |

```python
print(bool("False"))  # True
print(bool(""))       # False
print(bool(None))     # False
```

**Important:** A non-empty string is truthy, even when it contains `"False"`.

---

## 4. Operators

Operators are symbols or keywords used to perform operations on values.

### 4.1 Arithmetic Operators

```python
a, b = 10, 3
```

| Operator | Operation | Expression | Output |
|---|---|---|---|
| `+` | Addition | `a + b` | 13 |
| `-` | Subtraction | `a - b` | 7 |
| `*` | Multiplication | `a * b` | 30 |
| `/` | Division | `a / b` | 3.333... |
| `//` | Floor division | `a // b` | 3 |
| `%` | Modulus | `a % b` | 1 |
| `**` | Exponentiation | `a ** b` | 1000 |

```python
print(-10 // 3)  # -4
```

Floor division rounds down toward negative infinity.

### 4.2 Comparison Operators

Return a Boolean value.

| Operator | Meaning | Example | Output |
|---|---|---|---|
| `==` | Equal | `10 == 3` | False |
| `!=` | Not equal | `10 != 3` | True |
| `>` | Greater than | `10 > 3` | True |
| `<` | Less than | `10 < 3` | False |
| `>=` | Greater or equal | `10 >= 3` | True |
| `<=` | Less or equal | `10 <= 3` | False |

```python
confidence = 0.92

print(confidence >= 0.90)  # True
print(0 <= confidence <= 1)  # True
```

### 4.3 Logical Operators

| Operator | Meaning |
|---|---|
| `and` | Both conditions must be true |
| `or` | At least one condition must be true |
| `not` | Reverses the truth value |

```python
accuracy = 0.95
latency = 150

print(accuracy >= 0.90 and latency < 200)  # True
print(accuracy < 0.80 or latency > 300)    # False
print(not True)                            # False
```

### 4.4 Assignment Operators

| Operator | Example | Equivalent |
|---|---|---|
| `=` | `x = 5` | Assign 5 |
| `+=` | `x += 2` | `x = x + 2` |
| `-=` | `x -= 2` | `x = x - 2` |
| `*=` | `x *= 2` | `x = x * 2` |
| `/=` | `x /= 2` | `x = x / 2` |
| `//=` | `x //= 2` | `x = x // 2` |
| `%=` | `x %= 2` | `x = x % 2` |
| `**=` | `x **= 2` | `x = x ** 2` |

### 4.5 Membership Operators

Check whether a value exists in a collection.

```python
models = ["GPT", "Llama", "Gemini"]

print("GPT" in models)       # True
print("Claude" not in models) # True
```

For dictionaries, membership checks keys by default.

### 4.6 Identity Operators

Check whether two variables refer to the same object.

```python
a = [1, 2]
b = [1, 2]
c = a

print(a == b)  # True
print(a is b)  # False
print(a is c)  # True
```

| Operator | Checks |
|---|---|
| `==` | Value equality |
| `is` | Object identity |
| `is not` | Different objects |

```python
response = None

print(response is None)  # True
```

### 4.7 Bitwise Operators

Operate on the binary representation of integers.

| Operator | Operation | Example | Output |
|---|---|---|---|
| `&` | AND | `5 & 3` | 1 |
| `\|` | OR | `5 \| 3` | 7 |
| `^` | XOR | `5 ^ 3` | 6 |
| `~` | NOT | `~5` | -6 |
| `<<` | Left shift | `5 << 1` | 10 |
| `>>` | Right shift | `5 >> 1` | 2 |

**Priority:** Understand the basics. Spend more time on arithmetic, comparison and logical operators.

---

## 5. Operator Precedence

Common operators in highest-to-lowest priority.

| Priority | Operators |
|---|---|
| 1 | `()` |
| 2 | `**` |
| 3 | Unary `+`, `-`, `~` |
| 4 | `*`, `/`, `//`, `%` |
| 5 | `+`, `-` |
| 6 | Comparisons, identity, membership |
| 7 | `not` |
| 8 | `and` |
| 9 | `or` |

```python
print(10 + 5 * 2)      # 20
print((10 + 5) * 2)    # 30
print(2 ** 3 ** 2)     # 512
```

Use parentheses to make complex expressions readable.

---

## 6. Production-Oriented Practical Examples

### Example 1. LLM API Cost Calculator

Using hypothetical API pricing.

```python
input_tokens = 2000
output_tokens = 500

input_price_per_million = 2.50
output_price_per_million = 10.00

input_cost = input_tokens / 1_000_000 * input_price_per_million
output_cost = output_tokens / 1_000_000 * output_price_per_million

total_cost = input_cost + output_cost

print(f"Total Cost: ${total_cost:.4f}")
```

**Output**

```text
Total Cost: $0.0100
```

### Example 2. Model Deployment Check

```python
accuracy = 0.94
latency_ms = 180
error_rate = 0.01

can_deploy = (
    accuracy >= 0.90
    and latency_ms <= 200
    and error_rate <= 0.02
)

print(can_deploy)
```

**Output**

```text
True
```

These are example thresholds. Actual deployment requirements depend on the application.

### Example 3. Dataset Batch Calculation

```python
total_samples = 1050
batch_size = 32

full_batches = total_samples // batch_size
remaining_samples = total_samples % batch_size

total_batches = (total_samples + batch_size - 1) // batch_size

print(full_batches)
print(remaining_samples)
print(total_batches)
```

**Output**

```text
32
26
33
```

### Example 4. Handling Floating-Point Precision

```python
print(0.1 + 0.2 == 0.3)  # False
```

Use `math.isclose()` for approximate numerical comparisons.

```python
import math

print(math.isclose(0.1 + 0.2, 0.3))  # True
```

---

## 7. Common Mistakes

| Mistake | Correct Approach |
|---|---|
| `x = 10` for comparison | `x == 10` |
| `response == None` | `response is None` |
| `"10" + 5` | `int("10") + 5` |
| `bool("False")` expecting False | Explicitly parse the string |
| `2 ^ 3` for power | `2 ** 3` |
| Comparing floats directly | `math.isclose()` |
| `list = [1, 2]` | `numbers = [1, 2]` |
| Assuming `b = a` copies a list | `b = a.copy()` |

---

# 8. Practice Problems

**Solve independently without checking solutions.**

## 🟢 Beginner

1. Create variables for your name, age, degree, CGPA and employment status. Print their data types.
2. Swap two variables without using a temporary variable.
3. Convert `"250"` into integer and float.
4. Calculate the area and perimeter of a rectangle.
5. Convert Celsius into Fahrenheit.
6. Check whether a number is even using the modulus operator.
7. Calculate the percentage of 425 marks out of 500.
8. Convert 7,385 seconds into hours, minutes and seconds.
9. Calculate the square, cube and square root of a number.
10. Check whether a number lies between 1 and 100.

## 🟡 Intermediate

### Problem 11. Model Accuracy

```python
correct_predictions = 875
total_predictions = 1000
```

Calculate accuracy percentage and check whether it meets a 90% threshold.

### Problem 12. Token Limit Validation

```python
context_limit = 8192
system_tokens = 500
user_tokens = 6500
requested_output_tokens = 1500
```

Calculate:

- Total required tokens
- Remaining context capacity before output
- Whether the request is valid
- Excess tokens, if any

### Problem 13. Dataset Splitting

```python
total_samples = 12500
```

Split the dataset into:

- Training: 70%
- Validation: 15%
- Testing: 15%

Verify that no samples are lost.

### Problem 14. API Response Validation

```python
status_code = 200
response_time_ms = 350
response = "Success"
```

A response is valid when:

- Status code equals 200.
- Response time is below 500 ms.
- Response is neither `None` nor an empty string.

Generate a Boolean result.

### Problem 15. GPU Memory Calculation

```python
total_memory_gb = 24
model_memory_gb = 14.5
other_memory_gb = 3.2
```

Calculate available memory, memory usage percentage and whether an additional 5 GB allocation is possible.

## 🔴 Advanced

### Problem 16. Confusion Matrix Metrics

```python
tp = 850
tn = 900
fp = 50
fn = 100
```

Calculate the following metrics.

- Accuracy = `(TP + TN) / (TP + TN + FP + FN)`
- Precision = `TP / (TP + FP)`
- Recall = `TP / (TP + FN)`
- F1-score = `2 * Precision * Recall / (Precision + Recall)`

Check whether all four metrics exceed 90%.

### Problem 17. API Rate Limit

```python
requests_per_minute = 500
tokens_per_minute = 100000
average_tokens_per_request = 350
```

Calculate:

- Maximum complete requests allowed per minute assuming fixed token usage
- Which limit restricts throughput
- Maximum requests per hour
- Unused tokens per minute

### Problem 18. Model Selection

| Metric | Model A | Model B |
|---|---:|---:|
| Accuracy | 94% | 92% |
| Latency | 250 ms | 120 ms |
| Cost per request | $0.008 | $0.003 |

Requirements:

- Accuracy ≥ 90%
- Latency ≤ 200 ms
- Cost ≤ $0.005

Check both models independently using logical operators and determine which qualifies.

---

## 💼 9. Mini Project: AI Application Cost Estimator

Build a basic cost estimator for an AI-powered SaaS application.

### Input

```python
daily_users = 1500
requests_per_user = 12

avg_input_tokens = 800
avg_output_tokens = 300

input_price_per_million = 2.50
output_price_per_million = 10.00

monthly_budget = 2500
days = 30
```

### Requirements

Calculate:

1. Daily API requests
2. Monthly API requests
3. Daily input tokens
4. Daily output tokens
5. Daily API cost
6. Monthly API cost
7. Average cost per request
8. Monthly cost per user
9. Remaining monthly budget
10. Whether the application is within budget
11. Maximum daily users supported within the budget

### Expected Output Format

```text
AI APPLICATION COST REPORT

Daily Requests:
Monthly Requests:
Daily Input Tokens:
Daily Output Tokens:
Daily Cost:
Monthly Cost:
Cost Per Request:
Monthly Cost Per User:
Remaining Budget:
Within Budget:
Maximum Supported Daily Users:
```

### Test Cases

Test your implementation with:

- Zero users
- 10,000 daily users
- Zero monthly budget
- Increased output token usage
- Exactly exhausted budget

Consider how to handle division by zero.

---

## 10. Interview Questions

1. Why is Python called a dynamically typed language?
2. What is the difference between mutable and immutable objects?
3. What is the difference between `is` and `==`?
4. What is the difference between `/` and `//`?
5. Why does `bool("False")` return `True`?
6. Why does `0.1 + 0.2 == 0.3` return `False`?
7. What is the difference between implicit and explicit type conversion?
8. What happens when two variables reference the same mutable object?
9. Does Python enforce type hints at runtime?
10. What is short-circuit evaluation in logical operators?

### Predict the Output

```python
print(True + True + False)

print(10 // 3)

print(-10 // 3)

print(2 ** 3 ** 2)

print(bool([False]))

print(0 or 100)

print(10 and 20)

print("AI" * 3)

print(1 == True)

print(None == False)
```

Predict all ten outputs before running the code.


## Completion Checklist

- [ ] Understand variables and data types
- [ ] Understand mutability and object references
- [ ] Understand type conversion
- [ ] Understand all seven operator categories
- [ ] Complete 18 practice problems
- [ ] Complete the AI cost estimator
- [ ] Answer interview questions
- [ ] Push notebook to GitHub

**Recommended study time:** 2–3 hours.

**Study ratio:** 30% theory, 70% practical.

Don't spend an entire day memorizing Python syntax. Your goal is to use these concepts to solve problems independently.


set GIT_AUTHOR_DATE="2026-12-14T18:30:00"
set GIT_COMMITTER_DATE="2026-12-14T18:30:00"