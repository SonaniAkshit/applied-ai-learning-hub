# 06. File Handling and JSON

## 1. File Handling

File handling allows Python to create, read, write, update and manage files stored on a computer.

**AI use cases:** Dataset loading, model configurations, prompt templates, conversation history, evaluation results and application logs.

### Basic Syntax

```python
file = open("data.txt", "r", encoding="utf-8")
```

### File Modes

| Mode | Purpose | Creates File | Overwrites |
|---|---|---|---|
| `r` | Read | No | No |
| `w` | Write | Yes | Yes |
| `a` | Append | Yes | No |
| `x` | Exclusive creation | Yes | Fails if exists |
| `r+` | Read and write | No | No truncation |
| `w+` | Write and read | Yes | Yes |
| `a+` | Append and read | Yes | No |
| `rb` | Read binary | No | No |
| `wb` | Write binary | Yes | Yes |

---

# 2. Working with Text Files

## 2.1 Writing a File

```python
with open("data.txt", "w", encoding="utf-8") as file:
    file.write("Artificial Intelligence\n")
    file.write("Machine Learning\n")
```

The `with` statement automatically closes the file, even when an exception occurs.

## 2.2 Reading a File

```python
with open("data.txt", "r", encoding="utf-8") as file:
    content = file.read()

print(content)
```

**Output**

```text
Artificial Intelligence
Machine Learning
```

### Reading Methods

| Method | Purpose |
|---|---|
| `read()` | Read entire file |
| `read(n)` | Read up to n characters in text mode |
| `readline()` | Read one line |
| `readlines()` | Return a list of lines |
| `for line in file` | Process one line at a time |

## 2.3 Appending Data

```python
with open("data.txt", "a", encoding="utf-8") as file:
    file.write("Deep Learning\n")
```

Existing content remains unchanged.

## 2.4 Writing Multiple Lines

```python
topics = [
    "Python\n",
    "Machine Learning\n",
    "Generative AI\n"
]

with open("topics.txt", "w", encoding="utf-8") as file:
    file.writelines(topics)
```

`writelines()` does not automatically add newline characters.

---

# 3. File Pointer

A file pointer represents the current position within a file.

| Method | Purpose |
|---|---|
| `tell()` | Return current stream position |
| `seek(0)` | Move to beginning |
| `seek(0, 2)` | Move to end |
| `close()` | Close file |
| `flush()` | Flush Python's write buffer |

```python
with open("data.txt", "r", encoding="utf-8") as file:
    print(file.read(5))  # Artif

    file.seek(0)

    print(file.read(5))  # Artif
```

In text mode, `tell()` can return an opaque position value rather than a character count.

---

# 4. Handling Large Files

Avoid loading an entire large dataset into memory unnecessarily.

### Memory-Heavy Approach

```python
with open("data.txt", encoding="utf-8") as file:
    data = file.readlines()
```

### Memory-Efficient Approach

```python
with open("data.txt", encoding="utf-8") as file:
    for line in file:
        print(line.strip())
```

### Reading in Chunks

```python
with open("data.txt", encoding="utf-8") as file:
    while chunk := file.read(1024):
        print(chunk)
```

**AI application:** Processing large text datasets, training documents and application logs.

---

# 5. File and Directory Management

## 5.1 Pathlib

`pathlib` provides an object-oriented interface for working with filesystem paths.

```python
from pathlib import Path

path = Path("data.txt")

print(path.exists())
print(path.is_file())
print(path.name)
print(path.suffix)
print(path.stem)
print(path.resolve())
```

### Important Methods

| Method | Purpose |
|---|---|
| `Path.cwd()` | Current working directory |
| `exists()` | Check existence |
| `is_file()` | Check whether file |
| `is_dir()` | Check whether directory |
| `mkdir()` | Create directory |
| `glob()` | Find matching files |
| `rglob()` | Search recursively |
| `rename()` | Rename or move |
| `unlink()` | Delete file |
| `read_text()` | Read text |
| `write_text()` | Write text |
| `stat()` | Retrieve file metadata |

## 5.2 Creating Directories

```python
from pathlib import Path

data_dir = Path("data")

data_dir.mkdir(parents=True, exist_ok=True)
```

## 5.3 Creating and Reading Files

```python
file_path = data_dir / "prompt.txt"

file_path.write_text(
    "Explain machine learning",
    encoding="utf-8"
)

print(file_path.read_text(encoding="utf-8"))
```

## 5.4 Finding Files

```python
for file in Path("data").glob("*.txt"):
    print(file.name)
```

```python
# Include subdirectories
for file in Path("data").rglob("*.json"):
    print(file)
```

**Production tip:** Prefer `pathlib` over manually concatenating file paths. Avoid hardcoded absolute paths.

---

# 6. Binary Files

Binary files store data as bytes.

**AI use cases:** Images, audio, PDF documents and model weights.

```python
from pathlib import Path

data = b"AI Engineering"

Path("sample.bin").write_bytes(data)

content = Path("sample.bin").read_bytes()

print(content)
# b'AI Engineering'
```

### Text vs Binary Files

| Text Files | Binary Files |
|---|---|
| Store encoded text | Store raw bytes |
| `str` | `bytes` |
| `.txt`, `.json`, `.csv` | `.png`, `.pdf`, `.bin` |
| `r`, `w` | `rb`, `wb` |

---

# 7. JSON

**JSON (JavaScript Object Notation)** is a lightweight text format used for storing and exchanging structured data.

**AI use cases:**

- REST API requests and responses
- LLM structured outputs
- Model configurations
- Tool calling
- Chat history
- Evaluation reports
- Vector database metadata

### JSON Example

```json
{
    "model": "Llama",
    "temperature": 0.7,
    "max_tokens": 1024,
    "active": true,
    "tools": ["search", "calculator"],
    "error": null
}
```

## 7.1 Python vs JSON Data Types

| Python | JSON |
|---|---|
| `dict` | Object |
| `list` | Array |
| `tuple` | Array |
| `str` | String |
| `int` | Number |
| `float` | Number |
| `True` | `true` |
| `False` | `false` |
| `None` | `null` |
| `set` | Unsupported directly |

### JSON Rules

- Keys must be strings.
- Strings use double quotes.
- Comments are unsupported.
- Trailing commas are invalid.
- JSON is language-independent.

---

# 8. JSON Serialization and Deserialization

- **Serialization:** Python object → JSON.
- **Deserialization:** JSON → Python object.

```python
import json
```

### Four Important JSON Methods

| Method | Conversion |
|---|---|
| `json.dumps()` | Python object → JSON string |
| `json.loads()` | JSON string → Python object |
| `json.dump()` | Python object → JSON file |
| `json.load()` | JSON file → Python object |

Remember that the `s` represents a string.

## 8.1 `json.dumps()`

```python
import json

config = {
    "model": "Llama",
    "temperature": 0.7,
    "active": True
}

json_string = json.dumps(config, indent=4)

print(json_string)
print(type(json_string))
```

```json
{
    "model": "Llama",
    "temperature": 0.7,
    "active": true
}
```

The resulting Python type is `str`.

## 8.2 `json.loads()`

```python
response = '{"answer": "Python", "confidence": 0.95}'

data = json.loads(response)

print(data["answer"])      # Python
print(data["confidence"])  # 0.95
print(type(data))          # dict
```

## 8.3 `json.dump()`

Save a Python object into a JSON file.

```python
config = {
    "model": "Llama",
    "temperature": 0.7,
    "max_tokens": 1024
}

with open("config.json", "w", encoding="utf-8") as file:
    json.dump(config, file, indent=4)
```

## 8.4 `json.load()`

Load a JSON file into Python.

```python
with open("config.json", "r", encoding="utf-8") as file:
    config = json.load(file)

print(config["model"])  # Llama
```

## 8.5 Important JSON Parameters

| Parameter | Purpose |
|---|---|
| `indent=4` | Readable formatting |
| `sort_keys=True` | Sort dictionary keys |
| `ensure_ascii=False` | Preserve readable Unicode characters |
| `allow_nan=False` | Reject non-standard numeric values |
| `default=` | Handle unsupported Python objects |

```python
data = {
    "language": "Gujarati",
    "message": "કેમ છો?"
}

print(json.dumps(data, ensure_ascii=False, indent=4))
```

```json
{
    "language": "Gujarati",
    "message": "કેમ છો?"
}
```

---

# 9. Nested JSON Handling

AI APIs frequently return nested JSON objects.

```python
response = {
    "model": "demo-model",
    "choices": [
        {
            "message": {
                "role": "assistant",
                "content": "Python is a programming language."
            }
        }
    ],
    "usage": {
        "input_tokens": 100,
        "output_tokens": 50
    }
}
```

### Extracting Information

```python
answer = response["choices"][0]["message"]["content"]

input_tokens = response["usage"]["input_tokens"]
output_tokens = response["usage"]["output_tokens"]

total_tokens = input_tokens + output_tokens

print(answer)
print(total_tokens)
```

```text
Python is a programming language.
150
```

### Accessing Optional Fields

```python
version = response.get("version", "Unknown")

print(version)  # Unknown
```

Use `.get()` for optional fields and validate required fields explicitly.

---

# 10. JSONL (JSON Lines)

JSONL stores one complete JSON value per line.

Commonly used for AI training datasets, batch processing, evaluation datasets and logs.

### Example `dataset.jsonl`

```jsonl
{"id": 1, "text": "Excellent product", "label": "positive"}
{"id": 2, "text": "Bad experience", "label": "negative"}
{"id": 3, "text": "Average product", "label": "neutral"}
```

## 10.1 Writing JSONL

```python
import json

records = [
    {"id": 1, "text": "Excellent product"},
    {"id": 2, "text": "Bad experience"},
    {"id": 3, "text": "Average product"}
]

with open("dataset.jsonl", "w", encoding="utf-8") as file:
    for record in records:
        file.write(json.dumps(record) + "\n")
```

## 10.2 Reading JSONL

```python
with open("dataset.jsonl", "r", encoding="utf-8") as file:
    for line in file:
        record = json.loads(line)
        print(record["text"])
```

## JSON vs JSONL

| Feature | JSON | JSONL |
|---|---|---|
| Structure | Single JSON document | One JSON value per line |
| Large dataset processing | Less convenient with `json.load()` | Efficient line-by-line processing |
| Appending records | Requires managing document structure | Easy |
| Configuration storage | Excellent | Less suitable |
| Training datasets | Supported | Commonly used |
| Streaming | Requires suitable parser | Straightforward |

**Priority:** Learn JSONL properly. It is particularly useful when working with large AI datasets.

---

# 11. CSV File Handling

CSV (Comma-Separated Values) stores tabular data.

```python
import csv
```

### Writing CSV

```python
models = [
    {"model": "Model_A", "accuracy": 0.92},
    {"model": "Model_B", "accuracy": 0.95}
]

with open("models.csv", "w", newline="", encoding="utf-8") as file:

    writer = csv.DictWriter(
        file,
        fieldnames=["model", "accuracy"]
    )

    writer.writeheader()
    writer.writerows(models)
```

### Reading CSV

```python
with open("models.csv", newline="", encoding="utf-8") as file:

    reader = csv.DictReader(file)

    for row in reader:
        print(row["model"], float(row["accuracy"]))
```

```text
Model_A 0.92
Model_B 0.95
```

CSV values are generally read as strings and may require explicit type conversion.

---

# 12. Exception Handling with Files

```python
import json
from pathlib import Path


def load_config(path: str) -> dict:

    try:
        with Path(path).open("r", encoding="utf-8") as file:
            config = json.load(file)

    except FileNotFoundError as error:
        raise FileNotFoundError(
            "Configuration file not found"
        ) from error

    except json.JSONDecodeError as error:
        raise ValueError(
            "Invalid JSON configuration"
        ) from error

    except PermissionError as error:
        raise PermissionError(
            "Configuration access denied"
        ) from error

    if not isinstance(config, dict):
        raise TypeError("Expected a JSON object")

    return config
```

### Common File Exceptions

| Exception | Reason |
|---|---|
| `FileNotFoundError` | Missing file |
| `FileExistsError` | File already exists |
| `PermissionError` | Access denied |
| `IsADirectoryError` | Directory used as a file |
| `UnicodeDecodeError` | Incorrect or invalid encoding |
| `JSONDecodeError` | Invalid JSON syntax |
| `OSError` | Filesystem-related failure |

---

# 13. Production-Oriented Practical Examples

## Example 1. Model Configuration Management

### `model_config.json`

```json
{
    "model_name": "Llama",
    "temperature": 0.7,
    "max_tokens": 1024,
    "timeout": 30
}
```

### Python Implementation

```python
def validate_config(config: dict) -> dict:

    required = {"model_name", "temperature", "max_tokens"}

    missing = required - config.keys()

    if missing:
        raise ValueError(f"Missing fields: {missing}")

    if not 0 <= config["temperature"] <= 2:
        raise ValueError("Invalid temperature")

    if config["max_tokens"] <= 0:
        raise ValueError("Invalid token limit")

    return config
```

```python
config = load_config("model_config.json")

validated_config = validate_config(config)

print(validated_config)
```

This example assumes correctly typed fields. Production validation should also check field types and provider-specific limits.

## Example 2. Saving AI Evaluation Results

```python
from datetime import datetime, timezone
import json

report = {
    "model": "Model_A",
    "accuracy": 0.95,
    "precision": 0.92,
    "recall": 0.91,
    "timestamp": datetime.now(timezone.utc).isoformat()
}

with open("evaluation.json", "w", encoding="utf-8") as file:

    json.dump(
        report,
        file,
        indent=4,
        allow_nan=False
    )
```

## Example 3. Processing Invalid JSONL Records

```python
import json

valid_count = 0
invalid_count = 0

with open("dataset.jsonl", encoding="utf-8") as file:

    for line_number, line in enumerate(file, start=1):

        try:
            record = json.loads(line)

            if not isinstance(record, dict):
                raise TypeError("Expected an object")

            if "text" not in record:
                raise ValueError("Missing text field")

        except (ValueError, TypeError) as error:
            invalid_count += 1
            print(f"Line {line_number}: {error}")

        else:
            valid_count += 1

print("Valid:", valid_count)
print("Invalid:", invalid_count)
```

One malformed JSON record does not interrupt the entire dataset processing operation.

---

# 14. Production Best Practices

| Avoid | Prefer |
|---|---|
| Manually closing files | `with` statement |
| Hardcoded absolute paths | `pathlib` |
| Loading huge files into memory | Streaming and chunking |
| Storing API keys in JSON | Environment variables |
| Assuming JSON is valid | Parsing and schema validation |
| Ignoring corrupted records | Record errors and line numbers |
| Using `eval()` to parse data | `json.loads()` |
| Appending JSON documents directly | JSONL |
| Overwriting critical files directly | Atomic file replacement |
| Loading untrusted pickle files | Safer, appropriate data formats |

### Important Security Note

Never commit actual API keys, passwords, private datasets or sensitive conversation logs to GitHub.

Example `.gitignore` entries:

```gitignore
.env
data/private/
logs/
secrets.json
*.pkl
*.joblib
__pycache__/
.ipynb_checkpoints/
```

Keep small, non-sensitive sample datasets available for reproducible projects.

---

# 15. Practice Problems

## 🟢 Beginner

1. Create a text file containing five AI-related sentences.
2. Read a file and count its characters, words and lines.
3. Append new content without deleting existing content.
4. Copy the contents of one text file into another.
5. Find the most frequently occurring word in a file.
6. Create a directory containing five text files using `pathlib`.
7. Convert a Python dictionary into a JSON string.
8. Save student information into a JSON file and read it back.

## 🟡 Intermediate

### Problem 9. Model Configuration Loader

Create `config.json`.

```json
{
    "model": "Llama",
    "temperature": 0.7,
    "max_tokens": 2048
}
```

Implement:

```python
def load_config(path):
    pass

def validate_config(config):
    pass

def save_config(config, path):
    pass
```

Handle missing files, invalid JSON, missing keys and invalid values.

### Problem 10. Conversation History Manager

Create a JSON-based chat history manager.

```python
{
    "session_id": "user_101",
    "messages": [
        {"role": "user", "content": "Hello"},
        {"role": "assistant", "content": "Hi"}
    ]
}
```

Implement:

- Save conversation
- Load conversation
- Append messages
- Count messages
- Clear conversation
- Maintain independent sessions

### Problem 11. CSV to JSON Converter

Create `models.csv`.

```csv
model,accuracy,latency
Model_A,0.95,120
Model_B,0.89,180
Model_C,0.92,150
```

- Read CSV records.
- Convert numerical fields into appropriate types.
- Filter models with accuracy ≥ 0.90.
- Save results into `filtered_models.json`.

### Problem 12. API Response Analyzer

```json
{
    "model": "demo-model",
    "usage": {
        "input_tokens": 1500,
        "output_tokens": 500
    },
    "response_time_ms": 850
}
```

Calculate:

- Total tokens
- Input cost
- Output cost
- Total cost
- Response time in seconds

Assume hypothetical prices of $2 per million input tokens and $8 per million output tokens.

Save the result into `cost_report.json`.

---

## 🔴 Advanced

### Problem 13. Large Dataset Processing

Create a JSONL dataset containing 10,000 simulated records.

Process it line by line and calculate:

- Total records
- Valid records
- Invalid records
- Unique labels
- Average text length
- Label distribution

Do not load the entire dataset into memory.

### Problem 14. Recursive Document Loader

Create the following sample directory structure.

```text
documents/
    ├── python.txt
    ├── ai/
    │   ├── machine_learning.txt
    │   └── deep_learning.txt
    └── genai/
        ├── rag.txt
        └── agents.txt
```

Implement:

```python
def load_documents(directory):
    pass
```

Extract:

- Filename
- Relative file path
- File size in bytes
- Word count
- Document content

Save the extracted records into `documents.jsonl`.

### Problem 15. Dataset Quality Validator

Given `dataset.jsonl`:

```jsonl
{"id": 1, "text": "Excellent", "label": "positive"}
{"id": 2, "text": "", "label": "negative"}
{"id": 3, "text": "Good", "label": "positive"}
{"id": 3, "text": "Good", "label": "positive"}
{"id": 4, "label": "neutral"}
invalid json
```

Identify:

- Duplicate IDs
- Empty text
- Missing fields
- Invalid JSON
- Unsupported labels

Create three output files:

```text
clean_dataset.jsonl
invalid_records.jsonl
quality_report.json
```

---

# 16. Mini Project: AI Dataset Ingestion and Validation Pipeline

Build a reusable pipeline that loads, validates, cleans and saves AI training data.

### Project Structure

```text
dataset-pipeline/
    ├── data/
    │   ├── raw/
    │   │   └── dataset.jsonl
    │   └── processed/
    │       ├── clean.jsonl
    │       └── rejected.jsonl
    ├── reports/
    │   └── quality_report.json
    ├── config.json
    └── pipeline.ipynb
```

### Configuration

```json
{
    "min_text_length": 5,
    "max_text_length": 1000,
    "allowed_labels": [
        "positive",
        "negative",
        "neutral"
    ],
    "remove_duplicates": true
}
```

### Classes to Implement

| Class | Responsibility |
|---|---|
| `ConfigLoader` | Load and validate configuration |
| `DatasetLoader` | Read JSONL records |
| `DataValidator` | Validate individual records |
| `TextCleaner` | Normalize text |
| `DatasetWriter` | Save processed records |
| `ReportGenerator` | Generate quality metrics |
| `DataPipeline` | Coordinate all components |

### Requirements

- Process records line by line.
- Validate required fields and data types.
- Remove duplicate IDs.
- Normalize whitespace.
- Handle corrupted JSON records.
- Save rejected records with reasons.
- Calculate dataset statistics.
- Preserve the original dataset.
- Use custom exceptions and logging.
- Write at least 10 test cases.

### Example Quality Report

```json
{
    "total_records": 1000,
    "valid_records": 920,
    "rejected_records": 80,
    "success_rate": 92.0,
    "errors": {
        "duplicate_id": 30,
        "missing_field": 20,
        "invalid_json": 10,
        "invalid_label": 20
    },
    "label_distribution": {
        "positive": 400,
        "negative": 300,
        "neutral": 220
    }
}
```

**Challenge:** Ensure running the pipeline twice with identical input does not create duplicate output records. This property is called **idempotency**.

---

# 17. Interview Questions

1. What is the difference between `r`, `w`, `a` and `x` modes?
2. Why should we use the `with` statement?
3. What is the difference between `read()`, `readline()` and `readlines()`?
4. How would you process a 10 GB file with limited RAM?
5. What are serialization and deserialization?
6. Explain `json.load()`, `json.loads()`, `json.dump()` and `json.dumps()`.
7. What is the difference between JSON and JSONL?
8. Why is UTF-8 encoding important?
9. Why can't Python directly serialize a set into JSON?
10. How would you convert a datetime object into JSON?
11. How would you handle corrupted JSON records?
12. What is the difference between text and binary files?
13. Why is loading untrusted pickle data dangerous?
14. How would you safely update a critical configuration file?
15. What is idempotency in a data pipeline?

### Predict the Output

```python
# Q1
import json

data = json.dumps({"active": True})

print(type(data))
```

```python
# Q2
data = json.loads('{"score": 0.95}')

print(data["score"])
```

```python
# Q3
data = (1, 2, 3)

result = json.loads(json.dumps(data))

print(type(result))
```

```python
# Q4
data = {"AI", "ML"}

print(json.dumps(data))
```

```python
# Q5
data = '{"score": 90,}'

print(json.loads(data))
```

## Study Priority

| Topic | Priority |
|---|---|
| File handling and context managers | Very High |
| JSON serialization and deserialization | Very High |
| Nested JSON processing | Very High |
| JSONL dataset processing | Very High |
| File exception handling | Very High |
| Dataset validation | Very High |
| Pathlib | High |
| Large file processing | High |
| CSV handling | High |
| Binary files | Medium |
| File pointers | Medium |

**Recommended study time:** 3–4 hours plus 2–3 hours for the mini-project.

**Key takeaway:** For AI Engineering, focus especially on JSON, JSONL, nested API responses and memory-efficient dataset processing. These skills directly support RAG pipelines, LLM integrations, fine-tuning datasets and automated evaluation systems.