# FastAPI, Streamlit & Docker for Applied AI & GenAI — 2–3 Day Study Map

This study map covers API fundamentals, FastAPI request/response modeling with Pydantic, serving models/pipelines, interactive UIs with Streamlit, and containerizing GenAI applications with Docker and Hugging Face Spaces in a focused 2–3 day track. It uses the reference FastAPI playlist (`[https://www.youtube.com/watch?v=WJKsPchji0Q&list=PLKnIA16_RmvZ41tjbKB2ZnwchfniNsMuQ](https://www.youtube.com/watch?v=WJKsPchji0Q&list=PLKnIA16_RmvZ41tjbKB2ZnwchfniNsMuQ)`), Streamlit guide (`[https://www.youtube.com/watch?v=yKTEC1Y5bEQ](https://www.youtube.com/watch?v=yKTEC1Y5bEQ)`), and Docker + Hugging Face Docker Spaces walkthrough (`[https://www.youtube.com/watch?v=aA76uj5kQac](https://www.youtube.com/watch?v=aA76uj5kQac)`), prioritizing practical service wrapping and zero-budget deployment readiness.

---

## 1. API & FastAPI Core Foundations

* **Lesson 01 — What is an API / Introduction to APIs:** Build a clear mental model of client-server communication, HTTP request/response cycles, and how backend APIs expose AI functionality.
* **Lesson 02 — FastAPI Philosophy, Setup & Code Demo:** Set up a FastAPI service, run a local server, and explore automatic interactive documentation (`/docs`).
* **Lesson 03 — HTTP Methods in FastAPI:** Understand standard HTTP verbs and focus primarily on `GET` (health/status/read endpoints) and `POST` (inference, retrieval, and agent execution payloads).
* **Lesson 04 — Path and Query Parameters:** Extract dynamic resource identifiers from URL paths and optional filter/control parameters from query strings.

---

## 2. Request Validation, Model Serving & Interactive UI

* **Lesson 05 — POST Request & Request Body:** Parse structured JSON request bodies—the primary input pattern for prompts, RAG queries, and agent invocations.
* **Pydantic Crash Course:** Define strict input and response schemas, field types, and validation rules so malformed payloads are rejected cleanly before reaching core logic or LLMs.
* **Lesson 07 — Serving ML Models with FastAPI:** Wrap a trained model, pipeline, or inference function behind a clean FastAPI prediction endpoint.
* **Lesson 08 — Improving the FastAPI API:** Refactor route organization, error handling, configuration, and response structure for maintainability.
* **Streamlit Crash Course (`[https://www.youtube.com/watch?v=yKTEC1Y5bEQ](https://www.youtube.com/watch?v=yKTEC1Y5bEQ)`):** Build lightweight interactive interfaces to test and showcase AI apps, RAG workflows, and demos rapidly.

---

## 3. Containerization & Hugging Face Docker Spaces

* **Lesson 09 — FastAPI + Docker Tutorial (How to Dockerize):** Package a Python/FastAPI application and its dependencies into a reproducible Docker image that runs consistently across machines.
* **Build Generative AI Apps with Docker And Hugging Face's Docker Spaces (`[https://www.youtube.com/watch?v=aA76uj5kQac](https://www.youtube.com/watch?v=aA76uj5kQac)`):** Containerize GenAI applications with Docker and deploy live demos on Hugging Face Docker Spaces without paying for cloud servers.

---

## 4. Scope & Deferred Topics for GenAI Focus

* **Lesson 06 — PUT and DELETE in FastAPI (Defer Until Needed):** Skip full CRUD resource management for now unless a specific project requires update/delete endpoints; stay focused on `GET` and `POST`.
* **Standalone ML Docker Note (Consolidate):** If `Lesson 09` and the Docker + Hugging Face Spaces workflow cover containerization clearly, avoid spending extra time on redundant standalone setup notes.
* **Lesson 10 — How to Deploy a FastAPI API on AWS (Defer):** Treat cloud-specific deployment as a later/interview-prep step after mastering local execution, `Dockerfile` builds, Hugging Face Spaces demos, and core projects.

---

## Practical Tips & Best Practices

* **Use Strict Pydantic Schemas at Every API Boundary:** Validate incoming requests and outgoing responses explicitly so type errors and malformed fields fail loudly at the API layer rather than inside model or retrieval code.
* **Keep Business Logic Separated From Route Handlers:** Place inference, retrieval, and orchestration logic in dedicated modules/services and keep FastAPI route functions thin for easier testing with `pytest`.
* **Build Clean, Minimal Dockerfiles:** Use lightweight base images, install pinned dependencies cleanly, avoid copying virtual environments or secrets into images, and verify builds locally before pushing.
* **Pair Backend APIs With Lightweight Demos:** Use Streamlit or Gradio (including on Hugging Face Docker Spaces) to give recruiters and reviewers an interactive way to test your systems alongside your GitHub repository.
* **Document Endpoints, Environment Variables, and Run Commands:** Include clear setup instructions, `.env.example` variables, and sample `POST` payloads in each project's `README.md` so anyone can run your container smoothly.