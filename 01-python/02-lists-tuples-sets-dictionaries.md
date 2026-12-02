# 02. Lists, Tuples, Sets and Dictionaries

Python provides four built-in collection data types to store and manage multiple values.

## 1. Quick Comparison

| Property | List | Tuple | Set | Dictionary |
|---|---|---|---|---|
| Syntax | `[]` | `()` | `{1, 2}` | `{key: value}` |
| Ordered | Yes | Yes | No | Yes |
| Mutable | Yes | No | Yes | Yes |
| Duplicates | Yes | Yes | No | Unique keys |
| Indexing | Yes | Yes | No | By key |
| Empty creation | `[]` | `()` | `set()` | `{}` |

---

# 2. List

A list is an ordered, mutable collection that allows duplicate values and different data types.

**AI use cases:** Dataset records, predictions, conversation history, embeddings.

```python
models = ["GPT", "Gemini", "Llama"]
scores = [0.85, 0.92, 0.78]
mixed = ["AI", 100, True, 0.95]
```

## 2.1 Indexing and Slicing

```python
numbers = [10, 20, 30, 40, 50]

print(numbers[0])     # 10
print(numbers[-1])    # 50
print(numbers[1:4])   # [20, 30, 40]
print(numbers[:3])    # [10, 20, 30]
print(numbers[::2])   # [10, 30, 50]
print(numbers[::-1])  # [50, 40, 30, 20, 10]
```

**Syntax**

```python
list_name[start:stop:step]
```

The stop index is excluded.

## 2.2 List Methods

| Method | Purpose |
|---|---|
| `append(x)` | Add one element |
| `extend(iterable)` | Add multiple elements |
| `insert(i, x)` | Insert at an index |
| `remove(x)` | Remove first matching value |
| `pop(i)` | Remove and return an element |
| `clear()` | Remove all elements |
| `index(x)` | Find first matching index |
| `count(x)` | Count occurrences |
| `sort()` | Sort in place |
| `reverse()` | Reverse in place |
| `copy()` | Create a shallow copy |

```python
scores = [80, 90, 70]

scores.append(95)
scores.extend([85, 100])
scores.insert(0, 60)
scores.remove(70)
scores.pop()
scores.sort(reverse=True)

print(scores)
# [95, 90, 85, 80, 60]
```

## 2.3 Append vs Extend

```python
a = [1, 2]
a.append([3, 4])

print(a)  # [1, 2, [3, 4]]

b = [1, 2]
b.extend([3, 4])

print(b)  # [1, 2, 3, 4]
```

## 2.4 Built-in Functions

```python
scores = [80, 90, 70, 95]

print(len(scores))              # 4
print(max(scores))              # 95
print(min(scores))              # 70
print(sum(scores))              # 335
print(sum(scores)/len(scores))  # 83.75
print(sorted(scores))           # [70, 80, 90, 95]
```

## 2.5 Nested Lists

A list containing other lists.

```python
embeddings = [
    [0.1, 0.2, 0.3],
    [0.4, 0.5, 0.6],
    [0.7, 0.8, 0.9]
]

print(embeddings[1])     # [0.4, 0.5, 0.6]
print(embeddings[1][2])  # 0.6
```

## 2.6 List Comprehension

A concise way to create lists.

```python
# Syntax
# [expression for item in iterable if condition]
```

```python
numbers = [1, 2, 3, 4, 5]

squares = [x**2 for x in numbers]

print(squares)
# [1, 4, 9, 16, 25]
```

**AI Example**

```python
scores = [0.45, 0.92, 0.85, 0.30, 0.98]

high_confidence = [x for x in scores if x >= 0.80]

print(high_confidence)
# [0.92, 0.85, 0.98]
```

---

# 3. Tuple

A tuple is an ordered, immutable collection that allows duplicate values.

**AI use cases:** Image dimensions, dataset shapes, coordinates and multiple return values.

```python
image_shape = (224, 224, 3)

print(image_shape[0])   # 224
print(image_shape[-1])  # 3
```

```python
# image_shape[0] = 512
# TypeError
```

## 3.1 Single Element Tuple

```python
a = (10)
b = (10,)

print(type(a))  # int
print(type(b))  # tuple
```

## 3.2 Tuple Methods

| Method | Purpose |
|---|---|
| `count(x)` | Count occurrences |
| `index(x)` | Find first matching index |

## 3.3 Packing and Unpacking

```python
# Packing
metrics = 0.95, 0.92, 0.90

# Unpacking
accuracy, precision, recall = metrics

print(accuracy)   # 0.95
print(precision)  # 0.92
print(recall)     # 0.90
```

### Extended Unpacking

```python
first, *middle, last = (10, 20, 30, 40, 50)

print(first)   # 10
print(middle)  # [20, 30, 40]
print(last)    # 50
```

## 3.4 Tuple Immutability

A tuple cannot change its element references, but mutable objects inside it can change.

```python
data = (1, 2, [3, 4])

data[2].append(5)

print(data)
# (1, 2, [3, 4, 5])
```

---

# 4. Set

A set is an unordered, mutable collection of unique, hashable elements.

**AI use cases:** Removing duplicates, vocabulary creation, unique labels and dataset overlap detection.

```python
labels = {"cat", "dog", "cat", "bird"}

print(len(labels))  # 3
```

Set iteration order is not guaranteed.

## 4.1 Set Methods

| Method | Purpose |
|---|---|
| `add(x)` | Add one element |
| `update(iterable)` | Add multiple elements |
| `remove(x)` | Remove or raise an error |
| `discard(x)` | Remove if present |
| `pop()` | Remove an arbitrary element |
| `clear()` | Remove all elements |
| `copy()` | Create a shallow copy |

```python
models = {"GPT", "Gemini"}

models.add("Llama")
models.update(["Claude", "Mistral"])
models.discard("GPT")

print("Llama" in models)  # True
```

## 4.2 Set Operations

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}
```

| Operation | Syntax | Result |
|---|---|---|
| Union | `A \| B` | `{1,2,3,4,5,6}` |
| Intersection | `A & B` | `{3,4}` |
| Difference | `A - B` | `{1,2}` |
| Symmetric difference | `A ^ B` | `{1,2,5,6}` |
| Subset | `A <= B` | `False` |
| Superset | `A >= B` | `False` |

## 4.3 Removing Duplicates

```python
tokens = ["AI", "ML", "AI", "Python", "ML"]

unique_tokens = set(tokens)

print(len(unique_tokens))  # 3
```

Preserve the original order when removing duplicates.

```python
unique_tokens = list(dict.fromkeys(tokens))

print(unique_tokens)
# ['AI', 'ML', 'Python']
```

## 4.4 Frozen Set

An immutable version of a set.

```python
permissions = frozenset(["read", "write"])

# permissions.add("delete")
# AttributeError
```

---

# 5. Dictionary

A dictionary is a mutable collection of key-value pairs that preserves insertion order.

Keys must be unique and hashable.

**AI use cases:** JSON-like API responses, model configurations, metadata, evaluation metrics and caching.

```python
model = {
    "name": "Llama",
    "temperature": 0.7,
    "max_tokens": 1024,
    "active": True
}
```

## 5.1 Accessing Values

```python
print(model["name"])                # Llama
print(model.get("temperature"))     # 0.7
print(model.get("version", "N/A"))  # N/A
```

### `[]` vs `.get()`

| `dict[key]` | `dict.get(key)` |
|---|---|
| Raises `KeyError` if missing | Returns `None` by default |
| Useful for required keys | Useful for optional keys |

## 5.2 Adding and Updating

```python
model["version"] = "3.1"
model["temperature"] = 0.5

model.update({
    "max_tokens": 2048,
    "active": False
})
```

## 5.3 Dictionary Methods

| Method | Purpose |
|---|---|
| `keys()` | Get keys |
| `values()` | Get values |
| `items()` | Get key-value pairs |
| `get()` | Retrieve a value |
| `update()` | Add or update entries |
| `pop()` | Remove and return a value |
| `popitem()` | Remove last inserted pair |
| `setdefault()` | Insert a default if missing |
| `clear()` | Remove all entries |
| `copy()` | Create a shallow copy |

```python
metrics = {
    "accuracy": 0.95,
    "precision": 0.90,
    "recall": 0.88
}

for key, value in metrics.items():
    print(key, value)
```

**Output**

```text
accuracy 0.95
precision 0.9
recall 0.88
```

## 5.4 Nested Dictionary

```python
response = {
    "status": 200,
    "data": {
        "prediction": "Positive",
        "confidence": 0.98
    }
}

print(response["data"]["confidence"])
# 0.98
```

## 5.5 Dictionary Comprehension

```python
numbers = [1, 2, 3, 4]

squares = {x: x**2 for x in numbers}

print(squares)
# {1: 1, 2: 4, 3: 9, 4: 16}
```

## 5.6 Dictionary Merging

```python
default_config = {
    "temperature": 0.7,
    "max_tokens": 1000
}

user_config = {
    "temperature": 0.3
}

final_config = default_config | user_config

print(final_config)
# {'temperature': 0.3, 'max_tokens': 1000}
```

The right-hand dictionary overrides matching keys. Supported in Python 3.9+.

---

# 6. Important Concepts

## 6.1 Shallow Copy vs Deep Copy

```python
import copy

original = [[1, 2], [3, 4]]

shallow = original.copy()
deep = copy.deepcopy(original)

original[0][0] = 100

print(shallow)  # [[100, 2], [3, 4]]
print(deep)     # [[1, 2], [3, 4]]
```

| Shallow Copy | Deep Copy |
|---|---|
| Copies outer collection | Recursively copies nested objects |
| Shares nested references | Separates nested mutable data |
| Generally less expensive | Generally more expensive |

## 6.2 Hashability

Hashable objects can be used as dictionary keys and set elements.

| Hashable | Unhashable |
|---|---|
| Integer | List |
| String | Dictionary |
| Float | Set |
| Frozen set | Tuple containing a list |
| Tuple of hashable elements | |

```python
cache = {
    ("GPT", 0.7): "Response A"
}

print(cache[("GPT", 0.7)])
# Response A
```

## 6.3 Zip and Enumerate

### `zip()`

Combines corresponding elements from multiple iterables.

```python
models = ["GPT", "Llama", "Gemini"]
scores = [0.95, 0.89, 0.93]

result = dict(zip(models, scores))

print(result)
# {'GPT': 0.95, 'Llama': 0.89, 'Gemini': 0.93}
```

Use `zip(..., strict=True)` in Python 3.10+ when unequal lengths should raise an error.

### `enumerate()`

Provides both index and value.

```python
for index, model in enumerate(models, start=1):
    print(index, model)
```

```text
1 GPT
2 Llama
3 Gemini
```

## 6.4 Time Complexity

Common average-case complexities in CPython.

| Operation | List | Tuple | Set | Dictionary |
|---|---|---|---|---|
| Index/key access | O(1) | O(1) | N/A | O(1) |
| Membership search | O(n) | O(n) | O(1) | O(1) |
| Append/add | O(1)* | N/A | O(1) | O(1) |
| Remove by value/key | O(n) | N/A | O(1) | O(1) |
| Iteration | O(n) | O(n) | O(n) | O(n) |

*List append is amortized O(1).

- **O(1)**: Constant time.
- **O(n)**: Linear time.
- **O(n log n)**: Typical sorting complexity.

For repeated membership checks on large collections, prefer a set over a list when duplicates and ordering are unnecessary.

---

# 7. Real-World AI Implementation

## Example 1. Dataset Leakage Detection

Detect shared sample IDs between training and testing datasets.

```python
train_ids = {101, 102, 103, 104, 105}
test_ids = {104, 105, 106, 107}

overlap = train_ids & test_ids

print(sorted(overlap))
print("Leakage detected:", bool(overlap))
```

```text
[104, 105]
Leakage detected: True
```

Shared sample IDs can cause misleading evaluation results.

## Example 2. LLM Conversation History

```python
messages = [
    {
        "role": "system",
        "content": "You are an AI assistant."
    },
    {
        "role": "user",
        "content": "What is machine learning?"
    }
]

messages.append({
    "role": "assistant",
    "content": "Machine learning learns patterns from data."
})

print(messages[-1]["content"])
```

## Example 3. Word Frequency Counter

```python
text = "AI is powerful AI is useful"

frequency = {}

for word in text.lower().split():
    frequency[word] = frequency.get(word, 0) + 1

print(frequency)
```

```python
{'ai': 2, 'is': 2, 'powerful': 1, 'useful': 1}
```

## Example 4. Selecting the Best Model

```python
models = {
    "Model_A": 0.89,
    "Model_B": 0.95,
    "Model_C": 0.91
}

best_model = max(models, key=models.get)

print(best_model)
print(models[best_model])
```

```text
Model_B
0.95
```

## Example 5. Filtering AI Predictions

```python
predictions = [
    {"label": "Cat", "confidence": 0.98},
    {"label": "Dog", "confidence": 0.65},
    {"label": "Bird", "confidence": 0.91}
]

filtered = [
    p for p in predictions
    if p["confidence"] >= 0.90
]

print(filtered)
```

```python
[{'label': 'Cat', 'confidence': 0.98},
 {'label': 'Bird', 'confidence': 0.91}]
```

---

# 8. Common Mistakes

| Mistake | Correct Approach |
|---|---|
| `empty_set = {}` | `empty_set = set()` |
| `single_tuple = (5)` | `single_tuple = (5,)` |
| `result = items.sort()` | `result = sorted(items)` |
| Using a list as a dictionary key | Use a hashable tuple |
| Accessing a set using an index | Use membership or iteration |
| Assuming `.copy()` copies nested lists | Use `copy.deepcopy()` when needed |
| Assuming sets preserve order | Use `dict.fromkeys()` for ordered deduplication |
| Using `remove()` for uncertain set elements | Use `discard()` |

---

# 9. Practice Problems

## 🟢 Beginner

1. Create a list of 10 numbers and find their maximum, minimum, sum and average.
2. Reverse a list using slicing.
3. Remove duplicate elements while preserving their original order.
4. Find the second-largest distinct number in a list.
5. Separate even and odd numbers into different lists.
6. Create a tuple containing student details and unpack it.
7. Find common elements between two sets.
8. Find elements present in one set but missing from another.
9. Create a student dictionary and update its marks.
10. Merge two dictionaries containing model configurations.

## 🟡 Intermediate

### Problem 11. Prediction Filtering

```python
scores = [0.91, 0.45, 0.87, 0.99, 0.32, 0.76]
```

Find:

- Scores above 0.80
- Average confidence
- Highest and lowest confidence
- Number of rejected predictions using a threshold of 0.80

### Problem 12. Token Frequency

```python
text = "AI ML AI Python ML AI Data Python"
```

Create a dictionary containing the frequency of every word and identify the most frequent word.

### Problem 13. Dataset Cleaning

```python
data = [10, None, 20, 10, 30, None, 40, 20, 0]
```

- Remove missing values.
- Remove duplicates.
- Preserve original order.
- Retain valid zero values.
- Calculate the average.

### Problem 14. Vocabulary Creation

```python
sentences = [
    "AI is powerful",
    "AI is useful",
    "Python is powerful"
]
```

Create a lowercase, unique vocabulary and assign each word a deterministic integer ID starting from zero.

### Problem 15. Model Ranking

```python
models = {
    "GPT": 0.92,
    "Llama": 0.85,
    "Gemini": 0.94,
    "Claude": 0.91
}
```

- Sort models by score.
- Find the top two models.
- Calculate the average score.
- Find models scoring above average.

## 🔴 Advanced

### Problem 16. Dataset Leakage Detection

```python
train = {1, 2, 3, 4, 5, 6}
validation = {5, 6, 7, 8}
test = {3, 8, 9, 10}
```

Find:

- Train-validation overlap
- Train-test overlap
- Validation-test overlap
- Total unique samples
- Whether all three datasets are disjoint

### Problem 17. API Log Analysis

```python
logs = [
    {"status": 200, "latency": 120},
    {"status": 500, "latency": 450},
    {"status": 200, "latency": 180},
    {"status": 404, "latency": 90},
    {"status": 200, "latency": 220}
]
```

Calculate:

- Total requests
- Successful requests
- Failed requests
- Success percentage
- Average latency
- Maximum latency
- Frequency of each status code

### Problem 18. Top-K Retrieval

```python
documents = [
    {"id": 101, "score": 0.82},
    {"id": 102, "score": 0.95},
    {"id": 103, "score": 0.72},
    {"id": 104, "score": 0.98},
    {"id": 105, "score": 0.89}
]
```

- Sort documents by descending similarity score.
- Retrieve the top three documents.
- Remove documents scoring below 0.80.
- Return only the selected document IDs.

This is a simplified version of document ranking used in RAG applications.

---

# 10. Mini Project: AI Model Evaluation System

Build a Python program that evaluates and compares multiple AI models using Python collections.

### Input

```python
models = [
    {
        "name": "Model_A",
        "accuracy": 0.94,
        "latency": 150,
        "cost": 0.004
    },
    {
        "name": "Model_B",
        "accuracy": 0.97,
        "latency": 350,
        "cost": 0.008
    },
    {
        "name": "Model_C",
        "accuracy": 0.92,
        "latency": 100,
        "cost": 0.002
    },
    {
        "name": "Model_D",
        "accuracy": 0.89,
        "latency": 90,
        "cost": 0.001
    }
]
```

### Deployment Requirements

```python
requirements = {
    "min_accuracy": 0.90,
    "max_latency": 200,
    "max_cost": 0.005
}
```

### Tasks

1. Find the highest-accuracy model.
2. Find the fastest model.
3. Find the cheapest model.
4. Calculate average accuracy.
5. Filter deployment-eligible models.
6. Store rejected models with rejection reasons.
7. Rank eligible models by accuracy.
8. Select the highest-accuracy eligible model.
9. Store the final evaluation report in a dictionary.

### Expected Report Format

```text
AI MODEL EVALUATION REPORT

Total Models:
Average Accuracy:
Most Accurate Model:
Fastest Model:
Cheapest Model:

Eligible Models:
Rejected Models:
Rejection Reasons:

Recommended Model:
```

### Edge Cases

- Empty model list
- Missing dictionary keys
- Duplicate model names
- Invalid accuracy values
- Negative latency or cost
- No eligible models
- Equal accuracy scores

Use only standard Python collections and built-in functions for this project.

---

# 11. Interview Questions

1. What is the difference between a list and a tuple?
2. Why is set membership generally faster than list membership?
3. Can a tuple contain a mutable object?
4. What is the difference between `append()` and `extend()`?
5. What is the difference between `sort()` and `sorted()`?
6. Why can't a list be a dictionary key?
7. What is the difference between shallow and deep copies?
8. How do you remove duplicates while preserving order?
9. What happens when a dictionary contains duplicate keys?
10. What is the difference between `remove()`, `pop()` and `discard()`?
11. What is hashing?
12. Which Python collection would you use for an LLM response cache and why?

### Predict the Output

```python
# Q1
a = [1, 2]
b = a
b.append(3)
print(a)
```

```python
# Q2
print(len({1, True, 1.0}))
```

```python
# Q3
a = [3, 1, 2]
print(a.sort())
```

```python
# Q4
data = {"a": 10, "a": 20}
print(data)
```

```python
# Q5
a = [[0] * 3] * 3
a[0][0] = 1
print(a)
```

```python
# Q6
print(dict(zip(["a", "b", "c"], [1, 2])))
```

## Completion Checklist

- [ ] Lists and slicing
- [ ] Tuples and unpacking
- [ ] Sets and set operations
- [ ] Dictionaries and nested structures
- [ ] Comprehensions
- [ ] Shallow and deep copying
- [ ] Hashability and time complexity
- [ ] 18 practice problems
- [ ] AI model evaluation mini project
- [ ] Interview questions

**Recommended time:** 3–4 hours, assuming basic familiarity with loops and conditions.

**Priority for AI Engineering:** Dictionaries and lists deserve the most attention. You'll use them constantly when working with APIs, JSON, LLM messages, RAG pipelines, tool calls and evaluation datasets.