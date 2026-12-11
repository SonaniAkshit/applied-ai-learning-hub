# 11. Virtual Environments and Package Management

## 1. Virtual Environment

A virtual environment is an isolated Python environment that maintains its own installed packages and dependencies.

**AI use cases:**

- Managing different library versions
- Preventing dependency conflicts
- Reproducing AI projects
- Maintaining separate development environments
- Preparing applications for deployment

### Why Virtual Environments?

```text
System Python
    |
    ├── Project A (.venv)
    │     ├── Pydantic 1.x
    │     └── NumPy 1.x
    |
    └── Project B (.venv)
          ├── Pydantic 2.x
          └── NumPy 2.x
```

Both projects can use different versions independently.

---

# 2. Important Terminology

| Term | Meaning |
|---|---|
| Package | Reusable Python software |
| Dependency | Package required by another package or project |
| PyPI | Python Package Index |
| pip | Python package installer |
| venv | Built-in virtual environment module |
| Interpreter | Program that executes Python code |
| Kernel | Execution environment for Jupyter notebooks |
| Version pinning | Specifying an exact package version |
| Lockfile | Records resolved dependency versions |

---

# 3. Creating a Virtual Environment

Run the following commands in **Windows PowerShell or VS Code Terminal**.

## Step 1. Check Python Version

```powershell
python --version
python -m pip --version
```

## Step 2. Open Project Directory

```powershell
cd ai-engineering-roadmap
```

## Step 3. Create Virtual Environment

```powershell
python -m venv .venv
```

## Step 4. Activate Environment

### Windows PowerShell

```powershell
.\.venv\Scripts\Activate.ps1
```

### Windows CMD

```cmd
.venv\Scripts\activate.bat
```

### Linux / macOS

```bash
source .venv/bin/activate
```

These activation commands depend on the operating system and shell. [Python 3.15.3 documentation](https://docs.python.org/3/library/venv.html?utm_source=chatgpt.com)

### Expected Terminal

```text
(.venv) PS C:\Projects\ai-engineering-roadmap>
```

## Step 5. Upgrade pip

```powershell
python -m pip install --upgrade pip
```

## Step 6. Deactivate Environment

```powershell
deactivate
```

**Note:** Deactivation does not delete installed packages.

---

# 4. Package Management Using pip

## 4.1 Installing Packages

```powershell
python -m pip install numpy
```

### Multiple Packages

```powershell
python -m pip install numpy pandas pydantic httpx
```

### Specific Version

```powershell
python -m pip install "pydantic==2.10.6"
```

### Version Range

```powershell
python -m pip install "pydantic>=2,<3"
```

### Upgrade Package

```powershell
python -m pip install --upgrade pandas
```

### Uninstall Package

```powershell
python -m pip uninstall pandas
```

## 4.2 Important pip Commands

| Command | Purpose |
|---|---|
| `pip install package` | Install package |
| `pip uninstall package` | Remove package |
| `pip list` | List installed packages |
| `pip show package` | Display package details |
| `pip freeze` | Export installed versions |
| `pip check` | Check dependency compatibility |
| `pip list --outdated` | Find available upgrades |
| `pip install -r requirements.txt` | Install project dependencies |
| `pip cache info` | Display package cache information |

**Best practice:** Prefer `python -m pip` to ensure packages are installed using the intended Python interpreter.

---

# 5. Package Version Management

### Example Version

```text
2.10.6
│ │  │
│ │  └── Patch
│ └───── Minor
└─────── Major
```

This is the common semantic versioning convention. Individual Python packages may follow different versioning policies.

### Version Specifiers

| Syntax | Meaning |
|---|---|
| `numpy==2.1.0` | Exact version |
| `numpy>=2.0` | Minimum version |
| `numpy<3.0` | Below version 3 |
| `numpy!=2.1.0` | Exclude specific version |
| `numpy>=2,<3` | Version range |
| `numpy~=2.1.0` | Compatible release, ≥2.1.0 and <2.2 |

### Version Pinning

```text
pydantic==2.10.6
httpx==0.28.1
```

Pinning helps reproduce a tested environment and reduces unexpected dependency changes.

---

# 6. requirements.txt

A `requirements.txt` file specifies packages to install for a project.

### Example

```text
numpy>=2,<3
pandas>=2,<3
pydantic>=2,<3
httpx>=0.27,<1
ipykernel
```

### Install Dependencies

```powershell
python -m pip install -r requirements.txt
```

### Export Installed Dependencies

```powershell
python -m pip freeze > requirements.txt
```

### Check Dependency Conflicts

```powershell
python -m pip check
```

**Expected output**

```text
No broken requirements found.
```

`pip freeze` captures installed package versions, including indirect dependencies. It does not generate a complete dependency lockfile. [Python Packaging User Guide](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/?utm_source=chatgpt.com)

---

# 7. Direct vs Transitive Dependencies

### Direct Dependencies

Packages explicitly required by your application.

```text
fastapi
pydantic
httpx
```

### Transitive Dependencies

Packages required by your direct dependencies.

```text
FastAPI
    ├── Starlette
    └── Pydantic
          └── pydantic-core
```

### Development vs Production Dependencies

| Development | Production |
|---|---|
| Jupyter | FastAPI |
| ipykernel | Pydantic |
| pytest | HTTPX |
| Ruff | Uvicorn |
| mypy | Application-specific dependencies |

### `requirements-dev.txt`

```text
-r requirements.txt

pytest
ruff
mypy
ipykernel
```

```powershell
python -m pip install -r requirements-dev.txt
```

---

# 8. Connecting Virtual Environment to Jupyter Notebook

**Important for your `.ipynb` workflow.**

## Step 1. Activate Environment

```powershell
.\.venv\Scripts\Activate.ps1
```

## Step 2. Install Jupyter Dependencies

```powershell
python -m pip install jupyterlab ipykernel
```

## Step 3. Register Kernel

```powershell
python -m ipykernel install --user --name ai-engineering --display-name "Python (AI Engineering)"
```

This registers the environment as a selectable Jupyter kernel. [IPython 9.19.0 documentation](https://ipython.readthedocs.io/en/stable/install/kernel_install.html?utm_source=chatgpt.com)

## Step 4. Start JupyterLab

```powershell
jupyter lab
```

## Step 5. Select Kernel

Select **Python (AI Engineering)** from your notebook's kernel menu.

## Step 6. Verify Environment

Run inside your notebook:

```python
import sys

print(sys.executable)
print(sys.version)
```

Expected interpreter path:

```text
C:\Projects\ai-engineering-roadmap\.venv\Scripts\python.exe
```

### Installing Packages Inside Jupyter

```python
%pip install pydantic httpx
```

Prefer `%pip` over `!pip` because it targets the current notebook kernel's environment.

---

# 9. Inspecting Installed Packages

### Check Package Versions

```python
import numpy
import pandas
import pydantic

print(numpy.__version__)
print(pandas.__version__)
print(pydantic.__version__)
```

### Using Importlib Metadata

```python
from importlib.metadata import version

print(version("pydantic"))
print(version("httpx"))
```

### Check Whether venv Is Active

```python
import sys

print(sys.prefix != sys.base_prefix)
```

```text
True
```

This checks whether the current interpreter is running inside a standard Python virtual environment.

---

# 10. Environment Variables and `.env`

Environment variables store application configuration outside source code.

Common examples include API keys, database URLs and model configuration.

### Install Python Dotenv

```powershell
python -m pip install python-dotenv
```

### Create `.env`

```text
OPENAI_API_KEY=your_api_key_here
MODEL_NAME=demo-model
TEMPERATURE=0.7
DEBUG=false
```

### Load Environment Variables

```python
import os
from dotenv import load_dotenv

load_dotenv()

model_name = os.getenv("MODEL_NAME")

temperature = float(
    os.getenv("TEMPERATURE", "0.7")
)

print(model_name)
print(temperature)
```

### Validate Required Variables

```python
api_key = os.getenv("OPENAI_API_KEY")

if not api_key:
    raise ValueError("Missing API key")
```

Never print actual API keys or commit `.env` files containing secrets.

### `.env` vs `.venv`

| `.env` | `.venv` |
|---|---|
| Configuration file | Environment directory |
| Stores environment variables | Stores Python environment |
| Used for application settings | Used for dependency isolation |

---

# 11. Modern Package Management

## 11.1 `pyproject.toml`

A standard project configuration file used to define Python project metadata, dependencies and tool settings.

```toml
[project]
name = "ai-engineering-project"
version = "0.1.0"
requires-python = ">=3.11"

dependencies = [
    "pydantic>=2,<3",
    "httpx>=0.27,<1",
    "python-dotenv>=1,<2"
]

[project.optional-dependencies]
dev = [
    "pytest",
    "ruff",
    "mypy"
]
```

## 11.2 uv

`uv` is a modern Python package and project management tool.

### Installation

```powershell
python -m pip install uv
```

### Common Commands

| Command | Purpose |
|---|---|
| `uv init` | Initialize project |
| `uv venv` | Create environment |
| `uv add pydantic` | Add dependency |
| `uv add --dev pytest` | Add development dependency |
| `uv remove pydantic` | Remove dependency |
| `uv sync` | Synchronize environment |
| `uv lock` | Generate or update lockfile |
| `uv run main.py` | Run Python script |

### Example New Project

```powershell
uv init ai-api
cd ai-api

uv add fastapi pydantic httpx
uv add --dev pytest ruff

uv run main.py
```

### Package Management Comparison

| Feature | pip + venv | uv | Conda |
|---|---|---|---|
| Package installation | Yes | Yes | Yes |
| Environment management | Yes | Yes | Yes |
| Native lockfile workflow | Limited | Yes | Tool-dependent |
| Non-Python dependencies | Limited | Limited | Supported |
| Best use | Python fundamentals | Modern Python projects | Scientific environments |

**My recommendation:** Learn `venv` and `pip` first. Use `uv` for your upcoming portfolio projects once you understand dependency management.

---

# 12. Git and Project Structure

### Recommended Repository Structure

```text
ai-engineering-roadmap/
    ├── .venv/
    ├── 01-python-fundamentals/
    │   ├── 01-variables-data-types-operators.ipynb
    │   ├── 02-lists-tuples-sets-dictionaries.ipynb
    │   ├── ...
    │   └── 11-virtual-environments-package-management.ipynb
    ├── requirements.txt
    ├── requirements-dev.txt
    ├── .env
    ├── .env.example
    ├── .gitignore
    └── README.md
```

### `.gitignore`

```gitignore
# Virtual environments
.venv/
venv/

# Environment variables
.env
.env.*
!.env.example

# Python cache
__pycache__/
*.py[cod]

# Jupyter
.ipynb_checkpoints/

# Testing
.pytest_cache/

# Logs
*.log

# Private data
data/private/
```

### What to Push to GitHub

| File | Push? |
|---|---|
| `.venv/` | No |
| `.env` | No |
| `.env.example` | Yes |
| `requirements.txt` | Yes |
| `requirements-dev.txt` | Yes |
| `pyproject.toml` | Yes |
| `uv.lock` | Yes for applications |
| `.ipynb` | Yes, after checking outputs |
| `.gitignore` | Yes |
| `README.md` | Yes |

---

# 13. Reproducing a GitHub Project

After cloning a repository:

```powershell
cd ai-engineering-roadmap

python -m venv .venv

.\.venv\Scripts\Activate.ps1

python -m pip install -r requirements-dev.txt

python -m pip check
```

Verify installed dependencies:

```powershell
python -m pip list
```

A well-maintained project should allow another developer to recreate its environment using documented commands.

---

# 14. Common Errors and Solutions

| Error | Solution |
|---|---|
| `ModuleNotFoundError` | Check active interpreter and installed packages |
| Package installed but notebook cannot import | Select the correct Jupyter kernel |
| `pip is not recognized` | Use `python -m pip` |
| PowerShell activation blocked | Use the environment's Python executable directly |
| Dependency conflict | Check compatible versions using `pip check` |
| Wrong Python version | Create environment using intended interpreter |
| Environment breaks after moving folders | Recreate the environment |
| `.venv` appears in Git | Add it to `.gitignore` |

### Without Activating Environment

```powershell
.\.venv\Scripts\python.exe -m pip install numpy
```

```powershell
.\.venv\Scripts\python.exe main.py
```

Activation is convenient but optional.

---

# 15. Practical AI Implementation

## Example: Environment Health Checker

Build a script that checks whether required AI packages are installed.

```python
import sys

from importlib.metadata import (
    version,
    PackageNotFoundError
)


def check_environment(packages: list[str]) -> dict:

    report = {}

    for package in packages:

        try:
            report[package] = version(package)

        except PackageNotFoundError:
            report[package] = "Not installed"

    return report
```

```python
packages = [
    "numpy",
    "pandas",
    "pydantic",
    "httpx",
    "fastapi"
]

print("Python:", sys.version)
print("Interpreter:", sys.executable)

report = check_environment(packages)

for package, status in report.items():
    print(package, status)
```

This is useful for diagnosing environment issues before running an AI application.

---

# 16. Practice Problems

## 🟢 Beginner

1. Create a virtual environment named `.venv`.
2. Activate and deactivate it.
3. Install NumPy, Pandas, Pydantic and HTTPX.
4. Check the installed versions of all four packages.
5. Uninstall and reinstall a package.
6. Generate a `requirements.txt` file.
7. Register your virtual environment as a Jupyter kernel.
8. Verify your Python interpreter inside a notebook.

## 🟡 Intermediate

### Problem 9. Dependency Isolation

Create two independent environments.

```text
project-a/
    .venv/
    Pydantic 1.x

project-b/
    .venv/
    Pydantic 2.x
```

Verify that both environments maintain independent package versions using compatible Python versions.

### Problem 10. Environment Reproduction

- Create a virtual environment.
- Install five packages.
- Export dependencies.
- Create a second clean environment.
- Install exported dependencies.
- Compare package versions.
- Run `pip check`.

### Problem 11. Configuration Loader

Create a `.env` file.

```text
MODEL_NAME=Llama
TEMPERATURE=0.7
MAX_TOKENS=1024
DEBUG=false
```

Use Pydantic and `python-dotenv` to:

- Load configuration.
- Convert values into correct types.
- Validate temperature and token limits.
- Handle missing configuration.
- Return a validated configuration object.

### Problem 12. Dependency Health Checker

Create a function:

```python
def check_dependencies(
    required_packages: list[str]
) -> dict:
    pass
```

Return:

- Python version
- Virtual environment status
- Installed packages
- Missing packages
- Installed package versions

Save the report into `environment_report.json`.

---

## 🔴 Advanced

### Problem 13. Dependency Conflict Detection

Investigate these conflicting requirements in a disposable environment.

```text
pydantic>=2,<3
pydantic<2
```

- Identify the conflict.
- Explain why installation fails.
- Determine a compatible requirement.
- Verify using `pip check`.

### Problem 14. Modern Project Setup

Create a new project using `uv`.

Install:

- FastAPI
- Pydantic
- HTTPX
- Python-dotenv
- Pytest
- Ruff

Generate `pyproject.toml` and `uv.lock`, then recreate the environment using `uv sync`.

---

# 17. Mini Project: Reproducible AI Application Setup

Create a small AI application with isolated dependencies and validated configuration.

### Project Structure

```text
ai-project-setup/
    ├── src/
    │   ├── config.py
    │   ├── health_check.py
    │   └── main.py
    ├── tests/
    │   └── test_config.py
    ├── .venv/
    ├── .env
    ├── .env.example
    ├── .gitignore
    ├── requirements.txt
    ├── requirements-dev.txt
    └── README.md
```

### Requirements

- Create an isolated Python environment.
- Separate production and development dependencies.
- Load environment variables.
- Validate configuration using Pydantic.
- Check required package availability.
- Generate a JSON health report.
- Write five configuration tests.
- Document installation commands.
- Verify the application in a second clean environment.

**Completion criterion:** Another developer should be able to clone the project, install dependencies and run the application without modifying its source code.

---

# 18. Interview Questions

1. What is a virtual environment?
2. Why should each independent project have its own environment?
3. What is the difference between `pip` and `venv`?
4. What is the difference between `.env` and `.venv`?
5. What is `requirements.txt`?
6. What is dependency version pinning?
7. What is the difference between direct and transitive dependencies?
8. What is the difference between `pip list` and `pip freeze`?
9. Why should virtual environments be excluded from Git?
10. What is a dependency lockfile?
11. What is the purpose of `pyproject.toml`?
12. How would you resolve a dependency conflict?
13. Why does Jupyter sometimes fail to import installed packages?
14. What is the difference between `pip`, `uv` and Conda?
15. How would you make an AI project reproducible?

**Supporting files at repository root:**

- `requirements.txt`
- `requirements-dev.txt`
- `.gitignore`
- `.env.example`


## Study Priority

| Topic | Priority |
|---|---|
| Virtual environments | Very High |
| pip package management | Very High |
| requirements.txt | Very High |
| Jupyter kernel configuration | Very High |
| Environment variables | Very High |
| Dependency isolation | Very High |
| Gitignore configuration | Very High |
| uv and pyproject.toml | High |
| Lockfiles | High |
| Conda | Medium |
| Advanced packaging internals | Low for now |

**Recommended study time:** 1.5–2 hours plus practical setup.

**My recommendation:** Use one shared `.venv` for your Python fundamentals notebooks. Create separate environments for each independent portfolio project. Practice these commands in your actual terminal because writing them as notebook notes alone won't develop the environment management skills required for production AI engineering.