# 04. Object-Oriented Programming (OOP)

## 1. What is OOP?

Object-Oriented Programming is a programming approach that organizes data and behaviour into objects.

**AI use cases:** Model wrappers, custom datasets, AI agents, API clients, document retrievers and evaluation pipelines.

### Core Concepts

| Concept | Meaning |
|---|---|
| Class | Blueprint for creating objects |
| Object | Instance of a class |
| Attribute | Data associated with an object |
| Method | Function defined inside a class |
| Encapsulation | Controlling access to internal data |
| Inheritance | Reusing and extending existing classes |
| Polymorphism | Same interface with different behaviours |
| Abstraction | Hiding implementation details |

---

# 2. Classes and Objects

```python
class AIModel:
    def __init__(self, name, accuracy):
        self.name = name
        self.accuracy = accuracy

    def display(self):
        return f"{self.name}: {self.accuracy}"
```

### Creating Objects

```python
model1 = AIModel("Llama", 0.92)
model2 = AIModel("Gemini", 0.95)

print(model1.display())
print(model2.display())
```

```text
Llama: 0.92
Gemini: 0.95
```

### Important Keywords

- `class` defines a class.
- `__init__()` initializes an object.
- `self` refers to the current instance.
- `self.name` represents an instance attribute.

---

# 3. Instance vs Class Variables

### Instance Variable

Each object maintains its own value.

### Class Variable

Shared through the class unless overridden on an instance.

```python
class AIModel:
    category = "Language Model"

    def __init__(self, name):
        self.name = name


model1 = AIModel("GPT")
model2 = AIModel("Llama")

print(model1.name)      # GPT
print(model2.name)      # Llama
print(model1.category)  # Language Model
```

| Instance Variable | Class Variable |
|---|---|
| Defined using `self` | Defined at class level |
| Object-specific | Shared by default |
| Example: Model name | Example: Model category |

---

# 4. Types of Methods

## 4.1 Instance Method

Accesses instance attributes using `self`.

## 4.2 Class Method

Accesses class-level information using `cls`.

## 4.3 Static Method

Performs a utility operation without requiring instance or class state.

```python
class Model:
    total_models = 0

    def __init__(self, name):
        self.name = name
        Model.total_models += 1

    # Instance method
    def get_name(self):
        return self.name

    # Class method
    @classmethod
    def get_count(cls):
        return cls.total_models

    # Static method
    @staticmethod
    def is_valid_score(score):
        return 0 <= score <= 1
```

```python
m1 = Model("GPT")
m2 = Model("Llama")

print(m1.get_name())             # GPT
print(Model.get_count())         # 2
print(Model.is_valid_score(0.9)) # True
```

| Method | First Parameter | Decorator |
|---|---|---|
| Instance | `self` | None |
| Class | `cls` | `@classmethod` |
| Static | None required | `@staticmethod` |

---

# 5. Four Pillars of OOP

## 5.1 Encapsulation

Combining data and methods while controlling how internal state is accessed and modified.

### Access Conventions

| Type | Syntax | Meaning |
|---|---|---|
| Public | `name` | General access |
| Protected convention | `_name` | Intended for internal use |
| Private-style | `__name` | Name mangling |

Python does not enforce strict private access.

```python
class Model:
    def __init__(self, name, accuracy):
        self.name = name
        self.__accuracy = accuracy

    def get_accuracy(self):
        return self.__accuracy

    def set_accuracy(self, value):
        if not 0 <= value <= 1:
            raise ValueError("Invalid accuracy")

        self.__accuracy = value
```

```python
model = Model("GPT", 0.90)

model.set_accuracy(0.95)

print(model.get_accuracy())  # 0.95
```

### Property Decorator

A cleaner way to implement controlled attribute access.

```python
class AIModel:
    def __init__(self, accuracy: float):
        self.accuracy = accuracy

    @property
    def accuracy(self):
        return self._accuracy

    @accuracy.setter
    def accuracy(self, value):
        if not 0 <= value <= 1:
            raise ValueError("Accuracy must be between 0 and 1")

        self._accuracy = value
```

```python
model = AIModel(0.90)

model.accuracy = 0.95

print(model.accuracy)  # 0.95
```

---

## 5.2 Inheritance

A child class inherits attributes and methods from a parent class.

```python
class BaseModel:
    def __init__(self, name):
        self.name = name

    def load(self):
        return f"{self.name} loaded"


class TextModel(BaseModel):
    def predict(self, text):
        return text.lower()
```

```python
model = TextModel("TextClassifier")

print(model.load())
print(model.predict("HELLO AI"))
```

```text
TextClassifier loaded
hello ai
```

### `super()` Keyword

Calls methods from the next class in the method resolution order.

```python
class LLM(BaseModel):
    def __init__(self, name, temperature):
        super().__init__(name)
        self.temperature = temperature
```

```python
model = LLM("Llama", 0.7)

print(model.name)         # Llama
print(model.temperature)  # 0.7
```

### Types of Inheritance

| Type | Structure |
|---|---|
| Single | A → B |
| Multiple | A + B → C |
| Multilevel | A → B → C |
| Hierarchical | A → B, A → C |
| Hybrid | Combination of inheritance types |

---

## 5.3 Polymorphism

Different objects can implement the same method with different behaviours.

```python
class GPTModel:
    def generate(self, prompt):
        return f"GPT response: {prompt}"


class LlamaModel:
    def generate(self, prompt):
        return f"Llama response: {prompt}"
```

```python
models = [GPTModel(), LlamaModel()]

for model in models:
    print(model.generate("Hello"))
```

```text
GPT response: Hello
Llama response: Hello
```

These are simulated responses for learning purposes.

**AI application:** Switching between different LLM providers using a common interface.

### Method Overriding

A child class provides its own implementation of an inherited method.

```python
class Parent:
    def predict(self):
        return "Default prediction"


class Child(Parent):
    def predict(self):
        return "Custom prediction"


print(Child().predict())
# Custom prediction
```

Python does not support traditional signature-based method overloading through multiple definitions with the same name.

---

## 5.4 Abstraction

Abstraction defines what an implementation must provide while hiding unnecessary implementation details.

Python provides the `abc` module for abstract classes.

```python
from abc import ABC, abstractmethod


class BaseLLM(ABC):

    @abstractmethod
    def generate(self, prompt: str) -> str:
        pass
```

```python
class GPT(BaseLLM):
    def generate(self, prompt: str) -> str:
        return f"GPT: {prompt}"


class Llama(BaseLLM):
    def generate(self, prompt: str) -> str:
        return f"Llama: {prompt}"
```

```python
model = GPT()

print(model.generate("Explain AI"))
# GPT: Explain AI
```

An abstract class cannot be instantiated while it has unimplemented abstract methods.

---

# 6. Composition

Composition means building a class using objects of other classes.

**Inheritance:** IS-A relationship.

**Composition:** HAS-A relationship.

```python
class TextCleaner:
    def clean(self, text):
        return text.strip().lower()


class AIPipeline:
    def __init__(self, cleaner):
        self.cleaner = cleaner

    def process(self, text):
        return self.cleaner.clean(text)
```

```python
cleaner = TextCleaner()
pipeline = AIPipeline(cleaner)

print(pipeline.process("  HELLO AI  "))
# hello ai
```

Passing dependencies through the constructor is called **dependency injection**.

### AI Pipeline Example

```text
RAG Pipeline
    ├── Document Loader
    ├── Text Splitter
    ├── Embedding Model
    ├── Vector Database
    ├── Retriever
    └── LLM
```

Composition allows individual components to be replaced and tested independently.

**Production tip:** Prefer composition when components need to change independently.

---

# 7. Magic Methods (Dunder Methods)

Special methods that customize Python object behaviour.

| Method | Purpose |
|---|---|
| `__init__()` | Initialize an object |
| `__str__()` | Readable string representation |
| `__repr__()` | Developer-friendly representation |
| `__len__()` | Support `len()` |
| `__call__()` | Make an object callable |
| `__getitem__()` | Support indexing |
| `__eq__()` | Customize equality |
| `__iter__()` | Support iteration |

### Practical Example

```python
class Dataset:
    def __init__(self, data):
        self.data = data

    def __len__(self):
        return len(self.data)

    def __getitem__(self, index):
        return self.data[index]

    def __repr__(self):
        return f"Dataset(size={len(self.data)})"
```

```python
dataset = Dataset(["AI", "ML", "Python"])

print(len(dataset))  # 3
print(dataset[1])    # ML
print(dataset)       # Dataset(size=3)
```

This pattern is particularly useful when learning custom PyTorch datasets.

### Callable Objects

```python
class TextProcessor:
    def __call__(self, text):
        return text.strip().lower()


processor = TextProcessor()

print(processor("  HELLO  "))
# hello
```

---

# 8. Dataclasses

Dataclasses simplify classes primarily used for storing structured data.

```python
from dataclasses import dataclass


@dataclass
class ModelConfig:
    name: str
    temperature: float = 0.7
    max_tokens: int = 1024
```

```python
config = ModelConfig("Llama")

print(config)
```

```text
ModelConfig(name='Llama', temperature=0.7, max_tokens=1024)
```

Dataclasses automatically generate methods such as `__init__()`, `__repr__()` and `__eq__()` by default.

### Immutable Configuration

```python
@dataclass(frozen=True)
class Config:
    model: str
    temperature: float = 0.7
```

### Mutable Default Values

```python
from dataclasses import dataclass, field


@dataclass
class ChatSession:
    messages: list[str] = field(default_factory=list)
```

Each object receives its own message list.

Dataclasses do not automatically validate annotated data types.

---

# 9. Production-Oriented Implementation

## Build a Simple AI Inference Pipeline

This example uses a simulated keyword-based classifier.

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass


@dataclass(frozen=True)
class Prediction:
    label: str
    model_name: str


class BaseModel(ABC):

    @abstractmethod
    def predict(self, text: str) -> Prediction:
        pass


class SentimentModel(BaseModel):

    def predict(self, text: str) -> Prediction:
        words = set(text.lower().split())

        if words & {"good", "great", "excellent"}:
            label = "Positive"
        elif words & {"bad", "poor", "terrible"}:
            label = "Negative"
        else:
            label = "Unknown"

        return Prediction(label, "KeywordModel")


class InferencePipeline:

    def __init__(self, model: BaseModel):
        self.model = model

    def run(self, text: str) -> Prediction:
        if not isinstance(text, str) or not text.strip():
            raise ValueError("Valid text is required")

        cleaned_text = text.strip().lower()

        return self.model.predict(cleaned_text)
```

### Execution

```python
model = SentimentModel()
pipeline = InferencePipeline(model)

result = pipeline.run("This product is excellent")

print(result)
```

```text
Prediction(label='Positive', model_name='KeywordModel')
```

### Basic Testing

```python
assert pipeline.run("Good product").label == "Positive"
assert pipeline.run("Bad experience").label == "Negative"
assert pipeline.run("Hello").label == "Unknown"
```

### Concepts Applied

- Classes and objects
- Inheritance
- Abstraction
- Polymorphism
- Composition
- Dependency injection
- Dataclasses
- Input validation
- Type hints
- Testing

The classifier is intentionally simple. It cannot reliably handle negation, sarcasm or complex sentiment.

---

# 10. Common Mistakes

| Mistake | Better Approach |
|---|---|
| Forgetting `self` | Use `self` in instance methods |
| Shared mutable class variables | Initialize per-object data in `__init__` |
| Excessive inheritance | Use composition where appropriate |
| Large classes handling everything | Separate responsibilities |
| Hardcoding dependencies | Use dependency injection |
| Using classes for every operation | Use functions for simple stateless logic |
| Assuming private attributes are secure | Apply proper security controls |
| Ignoring initialization validation | Validate object state |
| Repeating boilerplate data classes | Use `@dataclass` |

---

# 11. Practice Problems

## 🟢 Beginner

1. Create a `Student` class with name, marks and a grade calculation method.
2. Create a `Rectangle` class with area and perimeter methods.
3. Create a `BankAccount` class with deposit, withdrawal and balance validation.
4. Create an `AIModel` class containing model name, accuracy and version.
5. Count the number of created objects using a class variable.
6. Create a static method to validate probability scores.
7. Create a class method to construct an object from a dictionary.
8. Implement `__str__()` and `__repr__()` in a class.

## 🟡 Intermediate

### Problem 9. Model Configuration

Create a `ModelConfig` dataclass containing:

```python
model_name: str
temperature: float
max_tokens: int
top_p: float
```

Validate:

- Temperature between 0 and 2.
- Maximum tokens greater than zero.
- Top-p between 0 and 1.
- Model name cannot be empty.

Use `__post_init__()` for validation.

### Problem 10. Custom Dataset

```python
class TextDataset:
    pass
```

Implement:

- `__init__()`
- `__len__()`
- `__getitem__()`
- `__repr__()`
- `add_sample()`
- `remove_sample()`

### Problem 11. LLM Cost Tracker

```python
class TokenTracker:
    pass
```

Track:

- Total input tokens
- Total output tokens
- Total requests
- Total cost
- Average cost per request
- Remaining budget

Prevent negative token counts.

### Problem 12. Chat History Manager

```python
class ChatSession:
    pass
```

Implement:

```python
add_message()
get_history()
get_last_message()
clear_history()
get_message_count()
```

Ensure different users have independent conversation histories.

## 🔴 Advanced

### Problem 13. Multiple LLM Providers

Create an abstract class:

```python
class BaseLLM(ABC):

    @abstractmethod
    def generate(self, prompt: str) -> str:
        pass
```

Implement three simulated providers:

- `GPTModel`
- `GeminiModel`
- `LlamaModel`

Build a chatbot class that accepts any provider through dependency injection.

### Problem 14. Evaluation System

Create separate classes:

```python
class BaseMetric:
    pass

class Accuracy:
    pass

class Precision:
    pass

class Recall:
    pass

class Evaluator:
    pass
```

Requirements:

- Use a common metric interface.
- Accept multiple metrics.
- Calculate evaluation results.
- Return results as a dictionary.
- Handle invalid prediction inputs.

### Problem 15. In-Memory Response Cache

```python
class ResponseCache:
    pass
```

Implement:

- `get()`
- `set()`
- `delete()`
- `clear()`
- `get_stats()`

Track cache hits, misses and hit rate. Include model name, prompt and generation settings in the cache key.

---

# 12. Mini Project: Modular AI Inference System

Build a simulated AI application using OOP principles without external APIs.

### Architecture

```text
AI Application
    ├── ModelConfig
    ├── BaseModel
    │     ├── SentimentModel
    │     └── TopicClassifier
    ├── TextPreprocessor
    ├── Prediction
    ├── InferencePipeline
    └── MetricsTracker
```

### Class Responsibilities

| Class | Responsibility |
|---|---|
| `ModelConfig` | Store and validate settings |
| `BaseModel` | Define prediction interface |
| `SentimentModel` | Classify sentiment |
| `TopicClassifier` | Identify text categories |
| `TextPreprocessor` | Clean input text |
| `Prediction` | Store structured results |
| `InferencePipeline` | Coordinate components |
| `MetricsTracker` | Track requests and latency |

### Requirements

- Use abstract classes.
- Use dataclasses for configurations and results.
- Support interchangeable models.
- Validate input data.
- Track successful and failed requests.
- Measure inference time using `time.perf_counter()`.
- Avoid global variables.
- Write at least 10 test cases.

### Expected Usage

```python
model = SentimentModel()
pipeline = InferencePipeline(model)

result = pipeline.run("I love this product")

print(result)
print(pipeline.get_metrics())
```

### Expected Output Format

```text
Prediction: Positive
Model: SentimentModel
Latency: <measured value> ms

Total Requests: 1
Successful Requests: 1
Failed Requests: 0
```

---

# 13. Interview Questions

1. What is the difference between a class and an object?
2. What is the purpose of `self`?
3. What is the difference between `__new__()` and `__init__()`?
4. Explain the four pillars of OOP.
5. What is the difference between class and instance variables?
6. Explain instance, static and class methods.
7. What is method overriding?
8. What is method resolution order (MRO)?
9. What is the purpose of `super()`?
10. Explain abstraction vs encapsulation.
11. Explain inheritance vs composition.
12. What is dependency injection?
13. What are magic methods?
14. What is a dataclass?
15. How would you design an application supporting multiple LLM providers?

### Predict the Output

```python
# Q1
class Test:
    x = 10

a = Test()
b = Test()

a.x = 50

print(a.x, b.x)
```

```python
# Q2
class Test:
    data = []

a = Test()
b = Test()

a.data.append(10)

print(b.data)
```

```python
# Q3
class A:
    def show(self):
        return "A"

class B(A):
    def show(self):
        return "B"

print(B().show())
```

```python
# Q4
class Multiply:
    def __call__(self, x):
        return x * 2

obj = Multiply()

print(obj(10))
```


## Study Priority

| Topic | Priority |
|---|---|
| Classes and objects | Very High |
| Constructors and methods | Very High |
| Composition | Very High |
| Dependency injection | Very High |
| Dataclasses | Very High |
| Abstraction | High |
| Polymorphism | High |
| Encapsulation | High |
| Inheritance | High |
| Magic methods | High |
| Multiple inheritance and MRO | Medium |

**Recommended study time:** 4–6 hours for the fundamentals, plus mini-project practice.

**My recommendation:** For your AI Engineering goal, focus heavily on composition, abstraction, dependency injection and reusable classes. These concepts become especially useful when building FastAPI services, RAG pipelines, custom datasets and multi-provider AI applications.