# GitHub Actions & CI/CD Pipelines for Applied AI & GenAI — Study Map

This study map covers GitHub Actions, Continuous Integration (CI), Continuous Deployment (CD), developer branching/PR workflows, and automated `pytest` pipelines in a focused one-shot workflow tailored for learners building reliable Applied AI and GenAI systems [[00:11](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=11)] [[45:42](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=2742)]. It uses the reference tutorial (`[http://www.youtube.com/watch?v=ciqWMIf7Pz0](http://www.youtube.com/watch?v=ciqWMIf7Pz0)`) and shows how automated checks protect your code, APIs, RAG pipelines, and evaluation suites before changes reach production.

---

## 1. Core Concepts: Git, GitHub, CI & CD

* **Git vs. GitHub:** Git is a distributed version control system for tracking source code history, branches, and merges, while GitHub hosts remote repositories for collaboration, branches, and pull requests [[03:40](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=220)] [[04:47](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=287)].
* **Continuous Integration (CI):** Automatically building and running tests on code changes (such as pushes or pull requests) so new edits do not break existing functionality [[09:51](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=591)].
* **Continuous Deployment (CD):** Extending CI by automatically deploying verified changes through environments (such as dev, QA, staging/UAT, and production) once checks pass [[10:30](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=630)] [[20:09](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=1209)].
* **GitHub Actions:** Event-driven automation built into GitHub (`name`, `on` trigger events, `jobs`, runner OS like `ubuntu-latest`, and `steps`) configured via YAML files inside `.github/workflows/` [[02:12](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=132)] [[55:35](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3335)] [[58:09](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3489)] [[01:00:23](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3623)].

---

## 2. Developer Workflow & Automated Testing Flow

* **Branching & Pull Requests:** Create a feature/story branch from `main`, develop and test locally, push to the remote repository, and open a pull request (PR) for code review and automated checks before merging [[12:23](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=743)] [[35:37](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=2137)] [[36:39](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=2199)] [[37:10](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=2230)].
* **YAML Workflow Structure:** Define workflow triggers (`on: [push, pull_request]` on target branches), job execution environment (`runs-on: ubuntu-latest`), and ordered steps (`actions/checkout`, `actions/setup-python`, dependency installation with `pip`, and test execution via `pytest`) [[58:55](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3535)] [[01:00:23](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3623)] [[01:01:15](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3675)] [[01:02:33](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3753)] [[01:03:24](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3804)] [[01:03:55](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3835)].
* **Automated Test Execution:** Organize application code in a package directory (such as `src/`) and unit tests in `tests/` so `pytest` discovers and runs checks automatically on commits or PRs [[49:50](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=2990)] [[50:02](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3002)] [[01:04:00](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3840)].

---

## Practical Tips & Best Practices

* **Gate Merges With Automated Tests:** Run `pytest` on pushes and pull requests so broken logic, schema mismatches, or regressions are caught before merging into `main` [[14:22](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=862)] [[39:44](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=2384)] [[01:03:55](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3835)].
* **Align Python Versions Across Local, CI & Containers:** Keep your local environment, workflow (`setup-python`), and Docker/runtime versions consistent to avoid environment drift [[01:02:51](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3771)].
* **Keep Workflows Fast and Deterministic:** Install only required dependencies and run fast, repeatable unit/contract checks in CI so feedback stays quick on every commit [[01:03:24](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=3804)] [[01:07:42](https://www.youtube.com/watch?v=ciqWMIf7Pz0&t=4062)].
* **Extend CI to AI & GenAI Projects:** Use the same workflow pattern to run schema validation tests, retrieval/prompt regression checks, and Docker build verification across your repositories.

Reference video: `[http://www.youtube.com/watch?v=ciqWMIf7Pz0](http://www.youtube.com/watch?v=ciqWMIf7Pz0)`