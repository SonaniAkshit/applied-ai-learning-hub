# Python for Applied AI & GenAI — Intermediate to Advanced Study Map

This study map covers Python from intermediate functions and built-ins through file handling, exception handling, object-oriented programming, advanced Python, additional practical topics, and GenAI-specific Python patterns. It is structured as a clean reference roadmap for learners building production-ready AI and backend systems.

---

## 1. Functions & Advanced Built-in Functions

* **Function Fundamentals:** Defining functions (`def`), positional and keyword arguments, default arguments, `*args` and `**kwargs`, return values, type annotations, and docstrings.
* **Scope & Closures:** Local, enclosing, global, and built-in (LEGB) scope rules, `global` and `nonlocal` keywords, function objects as first-class citizens, and closures.
* **Functional Utilities:** Lambda expressions, `map()`, `filter()`, and `functools.reduce()` (and when clean list/generator comprehensions or loops are more readable).
* **Built-in Iteration & Pairing Functions:**
* `enumerate()` for index-value pairs without manual counter variables.
* `zip()` and `itertools.zip_longest()` for parallel iteration and pairing sequences.
* `any()`, `all()`, `sorted()` with `key=` and `reverse=`, `min()`/`max()` with `key=`.



---

## 2. Python Files & Data Serialization

* **File Operations:** Opening, reading, writing, and appending files using `open()` and context managers (`with open(...) as f:`).
* **Path Handling:** Working safely across operating systems using `pathlib.Path` (path joining, checking existence, reading/writing text or bytes, iterating directories).
* **Structured Formats:** Reading and writing `json` (including nested dictionaries/lists and `json.loads`/`json.dumps`/`json.load`/`json.dump`), `csv`, and environment/config files (such as `.env` patterns).
* **Binary & Streaming Basics:** Handling byte streams, buffered reads/writes, and UTF-8 encoding discipline.

---

## 3. Python Exception Handling

* **Core Syntax:** `try`, `except`, `else`, and `finally` blocks, plus catching specific exception types rather than bare `except:`.
* **Raising & Custom Exceptions:** Using `raise`, chaining exceptions with `raise ... from ...`, and defining domain-specific custom exception classes inheriting from `Exception`.
* **Defensive Validation:** Combining input validation and clear error messages so failures surface early with actionable context.

---

## 4. Python Object and Class (OOP)

* **Classes & Instances:** Defining classes, `__init__`, instance attributes vs. class attributes, and instance methods.
* **Special (Dunder) Methods:** `__repr__`, `__str__`, `__len__`, `__eq__`, and `__call__` for clean debugging and callable objects.
* **Inheritance, Composition & Polymorphism:** Single/multiple inheritance, `super()`, Method Resolution Order (MRO), and favoring composition over deep inheritance hierarchies.
* **Modern Python Class Patterns:** `@dataclass` (including `field(default_factory=...)` and `frozen=True`), `@property`, `@classmethod`, and `@staticmethod`.

---

## 5. Python Advanced Topics

* **Iterators & Generators:** How the iterator protocol (`__iter__`, `__next__`) works, writing generator functions with `yield`, generator expressions, and lazy evaluation for large data streams.
* **Decorators:** Function decorators, `functools.wraps` to preserve metadata, and parameterized decorators for logging, timing, or retries.
* **Context Managers:** Custom context managers via classes (`__enter__`, `__exit__`) and `@contextlib.contextmanager` for resource cleanup.
* **Modules & Packages:** Organizing code into packages (`__init__.py`), avoiding circular imports, and running scripts cleanly as modules (`python -m ...`).

---

## 6. Additional Practical Topics

* **Virtual Environments & Dependency Management:** Isolating project dependencies with `venv`, managing `requirements.txt` or `pyproject.toml`, and keeping global environments clean.
* **Logging & Debugging:** Using Python's built-in `logging` module (log levels, structured formatting) instead of relying solely on `print()`, plus basic debugging workflows.
* **Testing Basics:** Writing unit tests with `pytest` to verify normal paths, edge cases, and expected exceptions.

---

## 7. GenAI-Specific Python Topics

* **Data Validation & Schemas:** Using `pydantic` models to validate LLM/API inputs and enforce structured outputs.
* **Typing & Modern Annotations:** Using `typing` constructs (`TypedDict`, `Literal`, `Optional`, `Union`, `Any`, `Protocol`, `Callable`) to keep agent states, tool inputs, and pipelines readable and type-safe.
* **Asynchronous Python (`asyncio`):** Understanding event loops, `async def`, `await`, `asyncio.gather()`, and concurrency limits for I/O-bound LLM API calls and web servers.
* **Streaming & Token/Chunk Handling:** Consuming streaming responses/generators (`yield` / async iterators) and handling timeouts, retries with backoff, and rate limits cleanly.

---

## Practical Tips & Best Practices

* **Always Use `with` for Files and Resources:** Rely on context managers so file descriptors and network/DB resources close reliably even when exceptions occur.
* **Prefer Specific Exceptions Over Broad Catches:** Catch exact exceptions (such as `FileNotFoundError`, `ValueError`, `KeyError`, or custom error types) and log context before re-raising or converting errors.
* **Favor Composition and Dataclasses/Pydantic:** Keep class hierarchies shallow; use `@dataclass` for lightweight internal state/config and `pydantic` models at API and LLM output boundaries.
* **Use Generators for Large or Streaming Data:** Avoid loading huge files or long token streams into memory all at once when lazy iteration fits the workload.
* **Always Preserve Decorator Metadata:** Use `@functools.wraps(func)` inside custom decorators so function names, docstrings, and type hints stay intact.
* **Isolate Every Project with a Virtual Environment:** Create a dedicated `.venv` per project or study module to prevent dependency version conflicts.
* **Keep Secrets Out of Code and Version Control:** Load API keys and credentials from environment variables, and ensure `.env` and `.venv/` are ignored in Git.
* **Test Edge Cases Early:** Pair every core function, parser, or schema with small `pytest` checks covering empty inputs, malformed data, and error paths.