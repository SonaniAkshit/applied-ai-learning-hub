# 03. Functions, Lambda and Recursion

## 1. Functions

A function is a reusable block of code that performs a specific task.

**AI use cases:** Data preprocessing, model inference, API calls, evaluation and validation.

### 1.1 Basic Syntax

```python
def function_name(parameters):
    # Function body
    return result
```

```python
def calculate_accuracy(correct, total):
    return correct / total * 100

print(calculate_accuracy(85, 100))
# 85.0
```

- `def` defines a function.
- Parameters are variables in the function definition.
- Arguments are values passed during a function call.
- `return` sends a result back to the caller.

### 1.2 Print vs Return

| `print()` | `return` |
|---|---|
| Displays output | Returns a value |
| Used for displaying information | Used for further processing |
| Does not terminate the function | Terminates the function call |

```python
def square(x):
    return x ** 2

result = square(5)

print(result + 10)  # 35
```

A function without an explicit return statement returns `None`.

---

## 2. Types of Arguments

### 2.1 Positional Arguments

Arguments are assigned according to their position.

```python
def subtract(a, b):
    return a - b

print(subtract(10, 4))  # 6
```

### 2.2 Keyword Arguments

Arguments are assigned using parameter names.

```python
print(subtract(b=4, a=10))  # 6
```

### 2.3 Default Arguments

Provide default parameter values.

```python
def predict(model, temperature=0.7):
    return model, temperature

print(predict("GPT"))
print(predict("GPT", 0.2))
```

```text
('GPT', 0.7)
('GPT', 0.2)
```

### 2.4 Variable-Length Arguments `*args`

Accepts multiple positional arguments as a tuple.

```python
def average(*scores):
    return sum(scores) / len(scores)

print(average(80, 90, 100))
# 90.0
```

### 2.5 Variable-Length Keyword Arguments `**kwargs`

Accepts multiple keyword arguments as a dictionary.

```python
def model_config(**kwargs):
    return kwargs

config = model_config(
    model="Llama",
    temperature=0.7,
    max_tokens=1024
)

print(config)
```

```python
{'model': 'Llama', 'temperature': 0.7, 'max_tokens': 1024}
```

### 2.6 Keyword-Only Arguments

Parameters after `*` must be passed by name.

```python
def generate(prompt, *, temperature=0.7):
    return prompt, temperature

generate("Hello", temperature=0.5)
```

Useful when a function has multiple configuration parameters.

### 2.7 Argument Unpacking

```python
def add(a, b):
    return a + b

numbers = [10, 20]
data = {"a": 10, "b": 20}

print(add(*numbers))  # 30
print(add(**data))    # 30
```

---

## 3. Returning Multiple Values

Python packs multiple returned values into a tuple.

```python
def calculate_stats(numbers):
    return min(numbers), max(numbers), sum(numbers)

minimum, maximum, total = calculate_stats([10, 20, 30])

print(minimum)  # 10
print(maximum)  # 30
print(total)    # 60
```

---

## 4. Variable Scope (LEGB Rule)

Scope determines where a variable can be accessed.

| Scope | Meaning |
|---|---|
| Local | Inside the current function |
| Enclosing | Inside an outer function |
| Global | At module level |
| Built-in | Python predefined names |

Python searches for names in LEGB order.

```python
x = 100  # Global

def example():
    x = 50  # Local
    return x

print(example())  # 50
print(x)          # 100
```

### Global Keyword

```python
count = 0

def increment():
    global count
    count += 1

increment()

print(count)  # 1
```

### Nonlocal Keyword

```python
def outer():
    count = 0

    def inner():
        nonlocal count
        count += 1

    inner()
    return count

print(outer())  # 1
```

**Production practice:** Prefer passing arguments and returning values over modifying global variables.

---

## 5. Type Hints and Docstrings

Type hints describe expected data types. Docstrings document function behaviour.

```python
def calculate_accuracy(correct: int, total: int) -> float:
    """Calculate prediction accuracy as a percentage."""

    if total <= 0:
        raise ValueError("Total must be positive")

    if not 0 <= correct <= total:
        raise ValueError("Invalid prediction count")

    return (correct / total) * 100
```

```python
print(calculate_accuracy(90, 100))
# 90.0
```

### Common Type Hints

```python
def clean_text(text: str) -> str:
    return text.strip().lower()

def get_scores() -> list[float]:
    return [0.90, 0.85]

def is_valid(score: float) -> bool:
    return 0 <= score <= 1

def log_message(message: str) -> None:
    print(message)
```

Type hints do not automatically validate runtime inputs.

---

# 6. Lambda Functions

A lambda is a small anonymous function containing a single expression.

### Syntax

```python
lambda arguments: expression
```

### Normal Function

```python
def square(x):
    return x ** 2
```

### Lambda Equivalent

```python
square = lambda x: x ** 2

print(square(5))  # 25
```

For reusable named functions, prefer `def`. Lambda is most useful for short inline operations.

## 6.1 Lambda with Multiple Arguments

```python
print((lambda a, b: a + b)(10, 20))
# 30
```

## 6.2 Conditional Lambda

```python
classify = lambda x: "Positive" if x >= 0.5 else "Negative"

print(classify(0.85))  # Positive
```

## 6.3 Lambda with `map()`

Applies a function to every element.

```python
numbers = [1, 2, 3, 4, 5]

result = list(map(lambda x: x ** 2, numbers))

print(result)
# [1, 4, 9, 16, 25]
```

## 6.4 Lambda with `filter()`

Keeps elements that satisfy a condition.

```python
scores = [0.45, 0.92, 0.81, 0.65, 0.99]

result = list(filter(lambda x: x >= 0.80, scores))

print(result)
# [0.92, 0.81, 0.99]
```

## 6.5 Lambda with `reduce()`

Combines elements into a single result.

```python
from functools import reduce

numbers = [1, 2, 3, 4]

result = reduce(lambda x, y: x * y, numbers, 1)

print(result)  # 24
```

## 6.6 Lambda with `sorted()`

**Important for AI engineering and RAG applications.**

```python
documents = [
    {"id": 1, "score": 0.75},
    {"id": 2, "score": 0.95},
    {"id": 3, "score": 0.85}
]

ranked = sorted(
    documents,
    key=lambda doc: doc["score"],
    reverse=True
)

print(ranked)
```

```python
[
    {'id': 2, 'score': 0.95},
    {'id': 3, 'score': 0.85},
    {'id': 1, 'score': 0.75}
]
```

### Quick Comparison

| Function | Purpose |
|---|---|
| `map()` | Transform elements |
| `filter()` | Select elements |
| `reduce()` | Aggregate elements |
| `sorted()` | Arrange elements |
| `max()` | Find maximum |
| `min()` | Find minimum |

For simple transformations, list comprehensions are often easier to read.

```python
squares = [x ** 2 for x in numbers]

filtered = [x for x in scores if x >= 0.8]
```

---

# 7. Higher-Order Functions

A function that accepts another function as an argument or returns a function.

```python
def apply_operation(func, value):
    return func(value)

def double(x):
    return x * 2

print(apply_operation(double, 10))
# 20
```

**AI Example**

```python
def preprocess(text, cleaning_function):
    return cleaning_function(text)

result = preprocess(
    "  HELLO AI  ",
    lambda text: text.strip().lower()
)

print(result)  # hello ai
```

Useful for preprocessing pipelines, callbacks and evaluation functions.

---

# 8. Recursion

Recursion is a technique in which a function calls itself to solve smaller versions of a problem.

Every recursive solution needs:

- **Base case:** Stops recursion.
- **Recursive case:** Calls the function with a smaller problem.

## 8.1 Factorial

```python
def factorial(n):
    if n < 0:
        raise ValueError("Negative input")

    if n == 0:
        return 1

    return n * factorial(n - 1)

print(factorial(5))
# 120
```

### Execution Flow

```text
factorial(5)
5 × factorial(4)
5 × 4 × factorial(3)
5 × 4 × 3 × factorial(2)
5 × 4 × 3 × 2 × factorial(1)
5 × 4 × 3 × 2 × 1 × factorial(0)

Result = 120
```

## 8.2 Sum of Natural Numbers

```python
def recursive_sum(n):
    if n == 0:
        return 0

    return n + recursive_sum(n - 1)

print(recursive_sum(5))
# 15
```

Assumes a non-negative integer input.

## 8.3 Flatten Nested Lists

```python
def flatten(data):
    result = []

    for item in data:
        if isinstance(item, list):
            result.extend(flatten(item))
        else:
            result.append(item)

    return result

data = [1, [2, 3], [4, [5, 6]]]

print(flatten(data))
# [1, 2, 3, 4, 5, 6]
```

## 8.4 Recursion vs Iteration

| Recursion | Iteration |
|---|---|
| Uses function calls | Uses loops |
| Requires a base case | Requires a termination condition |
| Uses call-stack memory | Often uses less memory |
| Useful for hierarchical data | Useful for sequential processing |
| Can raise `RecursionError` | Can create infinite loops |

**AI use cases for recursion:**

- Decision tree traversal
- Nested JSON processing
- Hierarchical document processing
- Tree-based search

Python has a recursion depth limit. Prefer iteration for deep or large sequential workloads.

---

# 9. Production Coding Practices

## 9.1 Avoid Mutable Default Arguments

### Incorrect

```python
def add_message(message, history=[]):
    history.append(message)
    return history

print(add_message("Hello"))
print(add_message("AI"))
```

```text
['Hello']
['Hello', 'AI']
```

The same default list is shared across calls.

### Correct

```python
def add_message(message, history=None):
    if history is None:
        history = []

    history.append(message)
    return history
```

This is particularly important when handling independent user conversations.

## 9.2 Input Validation

```python
def calculate_cost(tokens: int, price: float) -> float:
    if tokens < 0 or price < 0:
        raise ValueError("Negative values are not allowed")

    return tokens / 1_000_000 * price
```

## 9.3 Pure Functions

A pure function produces the same result for the same inputs without modifying external state.

```python
def normalize_text(text: str) -> str:
    return text.strip().lower()
```

Pure functions are easier to test, debug and reuse.

## 9.4 Basic Function Testing

```python
assert normalize_text("  AI  ") == "ai"
assert normalize_text("") == ""
assert normalize_text("Python") == "python"
```

Use assertions for learning and testing. Use explicit exceptions for application input validation.

---

# 10. Practical AI Implementation

## Example 1. Text Preprocessing

```python
def clean_text(text: str) -> str:
    """Normalize whitespace and lowercase text."""
    return " ".join(text.lower().split())

text = "   Machine   Learning IS    Powerful  "

print(clean_text(text))
# machine learning is powerful
```

## Example 2. Prediction Classification

```python
def classify_prediction(
    score: float,
    threshold: float = 0.5
) -> str:

    if not 0 <= score <= 1:
        raise ValueError("Invalid score")

    if not 0 <= threshold <= 1:
        raise ValueError("Invalid threshold")

    return "Positive" if score >= threshold else "Negative"
```

```python
print(classify_prediction(0.85))       # Positive
print(classify_prediction(0.45))       # Negative
print(classify_prediction(0.75, 0.8))  # Negative
```

## Example 3. Top-K Document Retrieval

```python
def get_top_k(documents: list[dict], k: int = 3) -> list[dict]:
    """Return the highest-scoring documents."""

    if k < 0:
        raise ValueError("k cannot be negative")

    return sorted(
        documents,
        key=lambda doc: doc["score"],
        reverse=True
    )[:k]
```

```python
documents = [
    {"id": 1, "score": 0.82},
    {"id": 2, "score": 0.96},
    {"id": 3, "score": 0.75}
]

print(get_top_k(documents, 2))
```

```python
[{'id': 2, 'score': 0.96}, {'id': 1, 'score': 0.82}]
```

---

# 11. Practice Problems

## 🟢 Beginner

1. Write a function to check whether a number is even or odd.
2. Write a function to calculate the average of a list.
3. Write a function to count vowels in a string.
4. Write a function to check whether a string is a palindrome.
5. Write a function using `*args` to find the largest number.
6. Write a function using `**kwargs` to create a user profile.
7. Use lambda to calculate the cube of a number.
8. Use `map()` to convert Celsius values into Fahrenheit.
9. Use `filter()` to remove negative numbers.
10. Calculate factorial using recursion.

## 🟡 Intermediate

### Problem 11. Confidence Score Analyzer

```python
scores = [0.92, 0.45, 0.85, 0.99, 0.75]
```

Write a function:

```python
def analyze_scores(scores, threshold=0.8):
    pass
```

Return a dictionary containing:

- Average confidence
- Maximum confidence
- Minimum confidence
- Accepted predictions
- Rejected predictions

Handle empty lists and invalid scores.

### Problem 12. Text Cleaning Pipeline

```python
text = "   HELLO!!!   Welcome To   AI Engineering. "
```

Create separate functions for:

- Lowercase conversion
- Punctuation removal
- Extra whitespace removal
- Word splitting

Combine them into one preprocessing function.

### Problem 13. LLM Cost Calculator

```python
def calculate_llm_cost(
    input_tokens,
    output_tokens,
    input_price,
    output_price
):
    pass
```

Calculate prices per million tokens and return input cost, output cost and total cost.

### Problem 14. Model Sorting

```python
models = [
    {"name": "A", "accuracy": 0.95, "latency": 200},
    {"name": "B", "accuracy": 0.92, "latency": 100},
    {"name": "C", "accuracy": 0.95, "latency": 150}
]
```

Use lambda to sort by:

- Highest accuracy first
- Lowest latency when accuracy is equal

### Problem 15. Recursive Dictionary Search

```python
data = {
    "response": {
        "model": {
            "metrics": {
                "accuracy": 0.95
            }
        }
    }
}
```

Write a recursive function that searches for a given key at any nesting level.

```python
def find_key(data, target):
    pass
```

---

## 🔴 Advanced

### Problem 16. Evaluation Metrics

```python
actual = [1, 0, 1, 1, 0, 1, 0]
predicted = [1, 0, 0, 1, 0, 1, 1]
```

Create independent functions for:

```python
def accuracy(actual, predicted):
    pass

def precision(actual, predicted):
    pass

def recall(actual, predicted):
    pass

def f1_score(actual, predicted):
    pass
```

Handle unequal lengths, invalid labels, empty inputs and zero denominators.

### Problem 17. Recursive JSON Processing

```python
data = {
    "users": [
        {"name": "A", "tokens": 100},
        {"name": "B", "tokens": 250},
        {
            "name": "C",
            "details": {
                "tokens": 500
            }
        }
    ]
}
```

Write a recursive function to calculate total token usage across nested dictionaries and lists.

### Problem 18. Reusable Data Pipeline

Create a higher-order function.

```python
def process_pipeline(data, *functions):
    pass
```

Each function should receive the output of the previous function.

```python
result = process_pipeline(
    "  HELLO AI!!!  ",
    lowercase,
    remove_punctuation,
    remove_spaces
)
```

Expected output:

```text
hello ai
```

---

# 12. Mini Project: AI Document Retrieval Pipeline

Build a simplified document retrieval system using functions, lambda and collections.

### Input

```python
documents = [
    {"id": 1, "text": "Python", "score": 0.85},
    {"id": 2, "text": "Machine Learning", "score": 0.95},
    {"id": 3, "text": "Deep Learning", "score": 0.72},
    {"id": 4, "text": "Generative AI", "score": 0.98},
    {"id": 5, "text": "Data Science", "score": 0.89}
]
```

### Functions to Implement

```python
def validate_documents(documents):
    pass

def clean_documents(documents):
    pass

def filter_documents(documents, threshold=0.8):
    pass

def rank_documents(documents):
    pass

def retrieve_top_k(documents, k=3):
    pass

def generate_report(documents):
    pass
```

### Requirements

- Validate document fields and scores.
- Remove duplicate document IDs.
- Normalize document text.
- Filter low-confidence documents.
- Rank documents using lambda.
- Retrieve top-K documents.
- Generate a summary report.
- Avoid modifying the original input.
- Add type hints and docstrings.
- Write at least five test cases.

### Edge Cases

- Empty document list
- Missing score
- Duplicate IDs
- Negative K value
- K greater than available documents
- Scores outside the range 0–1

This project practices the filtering and ranking stages of a RAG pipeline using predefined similarity scores.

---

# 13. Interview Questions

1. What is the difference between parameters and arguments?
2. What is the difference between `return` and `print()`?
3. Explain `*args` and `**kwargs`.
4. What is the LEGB rule?
5. What is the difference between `global` and `nonlocal`?
6. When should you use lambda instead of a normal function?
7. Explain `map()`, `filter()` and `reduce()`.
8. What is a higher-order function?
9. Why are mutable default arguments dangerous?
10. What happens when recursion has no base case?
11. What is a pure function?
12. Why are type hints useful in production applications?

### Predict the Output

```python
# Q1
def test(x):
    x += 10

print(test(5))
```

```python
# Q2
def func(x, y=5):
    return x * y

print(func(3))
```

```python
# Q3
def add(x, items=[]):
    items.append(x)
    return items

print(add(1))
print(add(2))
```

```python
# Q4
x = 10

def example():
    x = 20
    return x

print(example())
print(x)
```

```python
# Q5
print(list(map(lambda x: x * 2, [1, 2, 3])))
```

```python
# Q6
def solve(n):
    if n == 0:
        return 0
    return n + solve(n - 1)

print(solve(5))
```

## Study Priority

| Topic | Priority |
|---|---|
| Functions and return values | Very High |
| Arguments and parameters | Very High |
| Type hints and docstrings | Very High |
| Input validation | Very High |
| Lambda and sorting | High |
| Higher-order functions | High |
| Variable scope | High |
| Recursion | Medium |
| Reduce | Low |

**Recommended study time:** 3–4 hours.

**My recommendation:** Spend most of your practice time writing reusable functions, validating inputs and testing edge cases. These skills will directly help you build maintainable AI applications. Recursion is worth understanding, but don't spend hours solving complicated recursive puzzles at this stage.