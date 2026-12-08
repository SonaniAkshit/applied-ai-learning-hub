# 08. Type Hints and Pydantic

## 1. Type Hints

Type hints specify the expected data types of variables, function parameters and return values.

**AI use cases:** API development, model configurations, data pipelines, structured LLM outputs and maintainable code.

### Basic Syntax

```python
model_name: str = "Llama"
temperature: float = 0.7
max_tokens: int = 1024
is_active: bool = True
```

### Function Type Hints

```python
def calculate_accuracy(correct: int, total: int) -> float:
    return correct / total

print(calculate_accuracy(90, 100))
# 0.9
```

Python does not automatically enforce type hints at runtime. Tools such as Mypy and Pyright perform static type checking. [Python 3.15.3 documentation](https://docs.python.org/3/library/typing.html?utm_source=chatgpt.com)

---

## 2. Type Hints for Collections

Using Python 3.10+ syntax.

```python
scores: list[float] = [0.95, 0.85, 0.90]

labels: set[str] = {"positive", "negative"}

shape: tuple[int, int] = (224, 224)

metrics: dict[str, float] = {
    "accuracy": 0.95,
    "precision": 0.92
}
```

### Nested Collections

```python
embeddings: list[list[float]] = [
    [0.1, 0.2],
    [0.3, 0.4]
]
```

```python
def get_average(scores: list[float]) -> float:
    if not scores:
        raise ValueError("Empty scores")

    return sum(scores) / len(scores)
```

---

# 3. Advanced Type Hints

## 3.1 Union

Allows multiple possible data types.

```python
def get_user(user_id: int | str) -> str:
    return str(user_id)
```

Older syntax:

```python
from typing import Union

user_id: Union[int, str] = 101
```

## 3.2 Optional

Allows a value to be `None`.

```python
def predict(text: str) -> str | None:
    if not text.strip():
        return None

    return text.lower()
```

Equivalent annotation:

```python
from typing import Optional

response: Optional[str] = None
```

## 3.3 Any

Allows any data type with minimal static checking.

```python
from typing import Any

def process(data: Any) -> Any:
    return data
```

Avoid unnecessary use of `Any` because it reduces the benefits of static type checking.

## 3.4 Literal

Restricts the expected values to predefined choices.

```python
from typing import Literal

def select_model(
    model: Literal["GPT", "Llama", "Gemini"]
) -> str:

    return model
```

Plain Python annotations do not enforce these choices at runtime. Pydantic can enforce them.

## 3.5 Callable

Represents a function or another callable object.

```python
from collections.abc import Callable


def process(
    text: str,
    cleaner: Callable[[str], str]
) -> str:

    return cleaner(text)
```

```python
print(process("HELLO", str.lower))
# hello
```

## 3.6 TypedDict

Defines the expected structure of a dictionary.

```python
from typing import TypedDict


class Prediction(TypedDict):
    label: str
    confidence: float


result: Prediction = {
    "label": "Positive",
    "confidence": 0.95
}
```

`TypedDict` provides static type checking without runtime validation.

## 3.7 Iterator and Generator Types

```python
from collections.abc import Iterator


def generate_numbers(n: int) -> Iterator[int]:
    for i in range(n):
        yield i
```

### Quick Revision

| Type Hint | Purpose |
|---|---|
| `list[str]` | List of strings |
| `dict[str, float]` | String keys and float values |
| `str \| None` | String or None |
| `int \| float` | Integer or float |
| `Any` | Unrestricted type |
| `Literal` | Predefined choices |
| `Callable` | Callable object |
| `TypedDict` | Structured dictionary |
| `Iterator` | Iterator object |
| `-> None` | No meaningful return value |

---

# 4. Pydantic

Pydantic is a Python library that uses type annotations to validate, parse and serialize data at runtime.

**Important for AI Engineering:**

- FastAPI request and response validation
- LLM structured outputs
- AI agent tool arguments
- Model configuration validation
- Dataset validation
- JSON schema generation

These notes use **Pydantic V2**.

### Installation

Run inside Jupyter Notebook:

```python
%pip install "pydantic>=2,<3"
```

---

# 5. Creating a Pydantic Model

```python
from pydantic import BaseModel


class AIModel(BaseModel):
    name: str
    temperature: float
    max_tokens: int
    active: bool = True
```

### Creating an Object

```python
model = AIModel(
    name="Llama",
    temperature=0.7,
    max_tokens=1024
)

print(model)
```

```text
name='Llama' temperature=0.7 max_tokens=1024 active=True
```

### Accessing Values

```python
print(model.name)         # Llama
print(model.temperature)  # 0.7
```

---

# 6. Automatic Type Conversion

Pydantic can convert compatible input values into their declared types.

```python
class User(BaseModel):
    age: int


user = User(age="22")

print(user.age)        # 22
print(type(user.age))  # int
```

Invalid conversion raises a `ValidationError`.

```python
from pydantic import ValidationError

try:
    user = User(age="abc")

except ValidationError as error:
    print(error)
```

---

# 7. Field Validation

`Field()` defines constraints, default values and metadata.

```python
from pydantic import BaseModel, Field


class ModelConfig(BaseModel):

    model_name: str = Field(min_length=1)

    temperature: float = Field(
        default=0.7,
        ge=0,
        le=2
    )

    max_tokens: int = Field(
        default=1024,
        gt=0,
        le=8192
    )

    top_p: float = Field(
        default=1.0,
        ge=0,
        le=1
    )
```

```python
config = ModelConfig(model_name="Llama")

print(config)
```

These are example application limits. Actual constraints depend on the model provider.

### Important Field Parameters

| Parameter | Meaning |
|---|---|
| `gt` | Greater than |
| `ge` | Greater than or equal |
| `lt` | Less than |
| `le` | Less than or equal |
| `min_length` | Minimum length |
| `max_length` | Maximum length |
| `default` | Default value |
| `default_factory` | Generate a default value |
| `pattern` | Regular expression constraint |
| `description` | Field documentation |
| `strict` | Restrict automatic type conversion |

---

# 8. Required vs Optional Fields

```python
class User(BaseModel):
    name: str
    age: int | None
    email: str | None = None
    active: bool = True
```

| Field | Required? | Accepts None? |
|---|---|---|
| `name: str` | Yes | No |
| `age: int \| None` | Yes | Yes |
| `email: str \| None = None` | No | Yes |
| `active: bool = True` | No | No |

**Important interview concept:** In Pydantic V2, accepting `None` does not automatically make a field optional during initialization. A default value makes omission possible. [pydantic.dev](https://pydantic.dev/docs/validation/latest/concepts/fields/?utm_source=chatgpt.com)

---

# 9. Strict Mode and Extra Fields

## 9.1 Strict Mode

Prevents many automatic type conversions.

```python
from pydantic import ConfigDict


class StrictUser(BaseModel):
    model_config = ConfigDict(strict=True)

    age: int
```

```python
user = StrictUser(age=22)  # Valid
```

```python
# ValidationError
user = StrictUser(age="22")
```

Strict mode can also be enabled for individual fields or validation calls. [pydantic.dev](https://pydantic.dev/docs/validation/latest/concepts/strict_mode/?utm_source=chatgpt.com)

## 9.2 Extra Fields

```python
class AIRequest(BaseModel):
    model_config = ConfigDict(extra="forbid")

    prompt: str
```

```python
request = AIRequest(
    prompt="Explain AI",
    unknown_field=123
)

# ValidationError
```

| Configuration | Behaviour |
|---|---|
| `extra="ignore"` | Ignore unknown fields (default) |
| `extra="forbid"` | Reject unknown fields |
| `extra="allow"` | Accept unknown fields |

---

# 10. Custom Validators

## 10.1 Field Validator

Validates or transforms an individual field.

```python
from pydantic import field_validator


class PromptRequest(BaseModel):

    prompt: str

    @field_validator("prompt")
    @classmethod
    def validate_prompt(cls, value: str) -> str:

        value = value.strip()

        if not value:
            raise ValueError("Prompt cannot be empty")

        return value
```

```python
request = PromptRequest(prompt="  Explain AI  ")

print(request.prompt)
# Explain AI
```

## 10.2 Model Validator

Validates relationships between multiple fields.

```python
from pydantic import model_validator


class TokenConfig(BaseModel):

    input_tokens: int = Field(ge=0)
    output_tokens: int = Field(ge=0)
    context_limit: int = Field(gt=0)

    @model_validator(mode="after")
    def check_token_limit(self):

        total = self.input_tokens + self.output_tokens

        if total > self.context_limit:
            raise ValueError("Context limit exceeded")

        return self
```

```python
config = TokenConfig(
    input_tokens=3000,
    output_tokens=1000,
    context_limit=4096
)
```

| Validator | Purpose |
|---|---|
| `@field_validator` | Individual field validation |
| `@model_validator` | Cross-field validation |
| `mode="before"` | Process raw input |
| `mode="after"` | Process validated values |

---

# 11. Nested Pydantic Models

Useful for complex API requests and responses.

```python
from typing import Literal


class Message(BaseModel):
    role: Literal["system", "user", "assistant"]
    content: str = Field(min_length=1)


class ChatRequest(BaseModel):
    model: str
    messages: list[Message] = Field(min_length=1)
    temperature: float = Field(default=0.7, ge=0, le=2)
```

```python
request = ChatRequest(
    model="Llama",
    messages=[
        {
            "role": "system",
            "content": "You are an AI assistant."
        },
        {
            "role": "user",
            "content": "Explain machine learning."
        }
    ]
)
```

```python
print(request.messages[1].content)
# Explain machine learning.
```

Pydantic automatically validates the nested message objects.

---

# 12. Serialization and Deserialization

### Important Pydantic V2 Methods

| Method | Purpose |
|---|---|
| `model_dump()` | Model → Dictionary |
| `model_dump_json()` | Model → JSON string |
| `model_validate()` | Python data → Validated model |
| `model_validate_json()` | JSON → Validated model |
| `model_json_schema()` | Generate JSON schema |
| `model_copy()` | Copy model |

### Practical Example

```python
class Prediction(BaseModel):
    label: str
    confidence: float = Field(ge=0, le=1)


result = Prediction(
    label="Positive",
    confidence=0.95
)
```

### Model to Dictionary

```python
print(result.model_dump())
```

```python
{'label': 'Positive', 'confidence': 0.95}
```

### Model to JSON

```python
print(result.model_dump_json(indent=2))
```

```json
{
  "label": "Positive",
  "confidence": 0.95
}
```

### JSON to Model

```python
raw_json = '{"label":"Positive","confidence":0.95}'

prediction = Prediction.model_validate_json(raw_json)

print(prediction.confidence)
# 0.95
```

### Generate JSON Schema

```python
schema = Prediction.model_json_schema()

print(schema)
```

JSON schemas are useful for structured LLM outputs, API documentation and AI tool definitions.

---

# 13. Annotated Types

`Annotated` combines a type hint with additional metadata or validation constraints.

```python
from typing import Annotated
from pydantic import Field

Confidence = Annotated[float, Field(ge=0, le=1)]

PositiveTokens = Annotated[int, Field(gt=0)]
```

```python
class ModelMetrics(BaseModel):
    accuracy: Confidence
    precision: Confidence
    recall: Confidence
    tokens: PositiveTokens
```

Reusable constrained types reduce repeated validation code.

---

# 14. Type Hints vs Dataclass vs Pydantic

| Feature | Type Hints | Dataclass | Pydantic |
|---|---|---|---|
| Static type information | Yes | Yes | Yes |
| Automatic runtime validation | No | No | Yes |
| Automatic type conversion | No | No | Supported |
| Built-in JSON validation | No | No | Yes |
| JSON schema generation | No | No | Yes |
| Custom validation | Manual | Manual | Built-in support |
| Best use case | Function signatures | Internal data objects | External data validation |

**Production recommendation:** Use type hints throughout your codebase. Use Pydantic at boundaries where external or untrusted data enters your application.

---

# 15. Practical AI Implementation

## Example 1. Structured LLM Output Validation

Suppose an LLM generates a sentiment analysis response.

```python
from typing import Literal
from pydantic import BaseModel, Field, ConfigDict


class SentimentResponse(BaseModel):

    model_config = ConfigDict(
        extra="forbid",
        strict=True
    )

    sentiment: Literal[
        "positive",
        "negative",
        "neutral"
    ]

    confidence: float = Field(ge=0, le=1)

    explanation: str = Field(min_length=1)
```

### Simulated LLM Response

```python
raw_response = """
{
    "sentiment": "positive",
    "confidence": 0.96,
    "explanation": "The customer expressed satisfaction."
}
"""
```

### Validate Response

```python
try:
    result = SentimentResponse.model_validate_json(
        raw_response
    )

    print(result.sentiment)
    print(result.confidence)

except ValidationError as error:
    print(error.errors(include_input=False))
```

```text
positive
0.96
```

**Important:** Pydantic validates structure and constraints. It cannot guarantee that an LLM's answer is factually correct or that its confidence is calibrated.

---

## Example 2. RAG Document Validation

```python
class Document(BaseModel):

    document_id: int = Field(gt=0)

    content: str = Field(min_length=1)

    source: str

    similarity_score: float = Field(ge=-1, le=1)

    metadata: dict[str, str] = Field(
        default_factory=dict
    )
```

```python
document = Document(
    document_id=101,
    content="Machine learning is a branch of AI.",
    source="ml_notes.pdf",
    similarity_score=0.92
)
```

The similarity constraint assumes cosine similarity.

## Example 3. AI Agent Tool Arguments

```python
class SearchToolInput(BaseModel):

    model_config = ConfigDict(extra="forbid")

    query: str = Field(min_length=1, max_length=500)

    top_k: int = Field(default=5, ge=1, le=20)

    language: Literal["en", "hi", "gu"] = "en"
```

```python
tool_arguments = {
    "query": "What is RAG?",
    "top_k": 5
}

validated = SearchToolInput.model_validate(
    tool_arguments
)

print(validated.model_dump())
```

```python
{'query': 'What is RAG?', 'top_k': 5, 'language': 'en'}
```

---

# 16. Common Mistakes

| Mistake | Better Approach |
|---|---|
| Assuming type hints enforce runtime types | Use Pydantic or explicit validation |
| Using `Any` everywhere | Define precise types |
| Assuming nullable means omittable | Provide a default value |
| Trusting raw LLM JSON | Validate using a schema |
| Accepting unwanted fields | Use `extra="forbid"` |
| Ignoring whitespace-only strings | Strip and validate |
| Using `assert` for input validation | Raise `ValueError` |
| Logging complete sensitive inputs | Exclude sensitive error data |
| Assuming valid JSON means correct data | Validate types and business rules |

### Pydantic V1 vs V2

You may encounter older syntax in tutorials.

| V1 | V2 |
|---|---|
| `.dict()` | `.model_dump()` |
| `.json()` | `.model_dump_json()` |
| `.parse_obj()` | `.model_validate()` |
| `.parse_raw()` for JSON | `.model_validate_json()` |
| `@validator` | `@field_validator` |
| `@root_validator` | `@model_validator` |

---

# 17. Practice Problems

## 🟢 Beginner

1. Add type hints to a function calculating average accuracy.
2. Create a typed function accepting a list of strings and returning their lengths.
3. Create a `TypedDict` representing a model prediction.
4. Create a Pydantic student model with name, age and marks.
5. Restrict student marks between 0 and 100.
6. Create a model with required and optional fields.
7. Convert a Pydantic object into a dictionary and JSON string.
8. Validate a JSON response using `model_validate_json()`.

## 🟡 Intermediate

### Problem 9. LLM Request Validator

Create an `LLMRequest` model.

| Field | Constraint |
|---|---|
| `model` | GPT, Llama or Gemini |
| `prompt` | 1–2,000 characters after trimming |
| `temperature` | 0–2 |
| `max_tokens` | 1–4,096 |
| `stream` | Boolean, default False |
| `user_id` | Optional string |

Reject unknown fields and whitespace-only prompts.

### Problem 10. Model Evaluation Schema

```python
data = {
    "model_name": "Model_A",
    "accuracy": 0.95,
    "precision": 0.92,
    "recall": 0.91,
    "latency_ms": 150
}
```

Requirements:

- Metrics must be between 0 and 1.
- Latency must be positive.
- Model name cannot be empty.
- Calculate F1-score using a method.
- Handle zero denominators.
- Export validated results into JSON.

### Problem 11. Nested Chat Request

```python
data = {
    "session_id": "session_101",
    "messages": [
        {"role": "user", "content": "Hello"},
        {"role": "assistant", "content": "Hi"}
    ]
}
```

Create nested Pydantic models.

Validate roles, message content, session ID and minimum message count.

### Problem 12. Token Budget Validator

```python
data = {
    "system_tokens": 500,
    "input_tokens": 3000,
    "output_tokens": 1000,
    "context_limit": 4096
}
```

Use `@model_validator` to reject requests exceeding the total context limit.

---

## 🔴 Advanced

### Problem 13. Invalid LLM Response Handler

```python
responses = [
    '{"label":"positive","confidence":0.95}',
    '{"label":"negative","confidence":1.5}',
    '{"label":"unknown","confidence":0.75}',
    '{"label":"positive"}',
    'Invalid JSON'
]
```

Requirements:

- Validate every response.
- Accept positive, negative and neutral labels.
- Separate valid and invalid records.
- Store error reasons.
- Calculate validation success percentage.
- Continue processing after individual failures.

### Problem 14. RAG Retrieval Schema

Create three nested models:

```python
class Metadata(BaseModel):
    pass

class Document(BaseModel):
    pass

class RetrievalResponse(BaseModel):
    pass
```

Validate:

- Unique document IDs
- Non-empty query
- Cosine similarity scores
- Document metadata
- Maximum retrieved documents
- Descending similarity order

### Problem 15. AI Agent Tool Validation

Create argument schemas for three simulated tools.

```python
class SearchTool(BaseModel):
    pass

class CalculatorTool(BaseModel):
    pass

class WeatherTool(BaseModel):
    pass
```

Use `Literal` and a discriminated union to select the appropriate schema based on the tool name.

Generate the JSON schema for the complete tool request.

---

# 18. Mini Project: LLM Request and Response Validation System

Build a reusable validation layer for a simulated AI application.

### Request Example

```json
{
    "request_id": "req_101",
    "model": "Llama",
    "prompt": "Explain machine learning",
    "temperature": 0.7,
    "max_tokens": 1024
}
```

### Response Example

```json
{
    "request_id": "req_101",
    "answer": "Machine learning learns patterns from data.",
    "usage": {
        "input_tokens": 120,
        "output_tokens": 80,
        "total_tokens": 200
    },
    "latency_ms": 450
}
```

### Required Models

| Model | Responsibility |
|---|---|
| `LLMRequest` | Validate incoming requests |
| `TokenUsage` | Validate token counts and totals |
| `LLMResponse` | Validate generated responses |
| `ErrorResponse` | Standardize errors |
| `ValidationReport` | Store validation statistics |

### Requirements

- Use type hints for all functions.
- Use nested Pydantic models.
- Implement field and model validators.
- Reject unknown fields.
- Handle malformed JSON.
- Verify matching request and response IDs.
- Generate JSON schemas.
- Save validated records into JSONL.
- Save rejected records with sanitized error details.
- Write at least 10 test cases.

### Test Scenarios

| Input | Expected Result |
|---|---|
| Valid request | Accepted |
| Empty prompt | Rejected |
| Invalid model | Rejected |
| Negative tokens | Rejected |
| Temperature above 2 | Rejected |
| Missing required field | Rejected |
| Extra field | Rejected |
| Incorrect token total | Rejected |
| Malformed JSON | Rejected |
| Mismatched request ID | Rejected |

---

# 19. Interview Questions

1. Does Python enforce type hints at runtime?
2. What is the difference between `Any` and `object`?
3. Explain `Union`, `Optional` and `Literal`.
4. What is the difference between `TypedDict` and Pydantic?
5. Why is Pydantic useful in FastAPI?
6. What is automatic type coercion?
7. What is strict mode?
8. Explain `@field_validator` vs `@model_validator`.
9. What is the difference between serialization and deserialization?
10. What is `model_dump()` vs `model_dump_json()`?
11. What is JSON schema?
12. How would you validate an LLM-generated response?
13. Can Pydantic prevent hallucinations?
14. When would you use a dataclass instead of Pydantic?
15. How would you validate AI agent tool arguments?

## Study Priority

| Topic | Priority |
|---|---|
| Function type hints | Very High |
| Pydantic BaseModel | Very High |
| Field constraints | Very High |
| Nested models | Very High |
| Structured LLM outputs | Very High |
| Custom validators | Very High |
| JSON schema generation | Very High |
| Serialization | Very High |
| Strict mode | High |
| Annotated types | High |
| TypedDict | High |
| Advanced generic types | Medium |

**Recommended study time:** 3–4 hours plus 2 hours for the mini-project.

**My recommendation:** Don't rush through Pydantic. For your Applied AI and GenAI Engineering target, this is one of the most useful Python topics. You'll repeatedly use it in FastAPI, structured outputs, function calling, RAG systems and agent development.

Your minimum competency should be the ability to independently design, validate and serialize complex nested AI requests and responses.