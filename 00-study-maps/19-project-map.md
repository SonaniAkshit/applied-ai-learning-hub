# Final Project Execution & Zero-Budget Live Demo Study Map (English)

This study map consolidates all project notes into one clear, confusion-free execution guide. It covers the milestone-by-milestone build order, the five portfolio projects and what makes them production-grade rather than tutorial demos, and the zero-cost / smart deployment strategy for presenting verifiable work to recruiters.

---

## 1. Core Execution Rule: Learn $\rightarrow$ Build Immediately $\rightarrow$ Final Polish Together

Do not wait until every single course or playlist is finished to start building all projects at once, and do not spend heavy time on cloud billing before your core code and containers work locally.

* **Build right after each relevant module:** Keep each concept fresh by building the matching project immediately after covering its foundational skills.
* **Lock final polish, benchmarks, Docker, CI/CD, and live demos at the milestones:** Once core builds are in place, standardize repositories, add evaluation/regression checks, containerize with Docker, and publish live demos or walkthroughs cleanly.
* **Current starting focus:** Stay anchored on your foundational ML/Python/SQL/DSA/English progression first, then build each project at its natural point in the roadmap rather than jumping ahead into cloud setup early.



---

## 2. Step-by-Step Build Sequence (All 5 Projects)

### Step A — Project 1: Smart Support Ticket Classifier & Priority Router API (Foundation Build)

Build this after your core ML/DL/NLP/PyTorch/Transformers and FastAPI + Pydantic foundations so you master end-to-end text inference and API schema validation early.

* **Core capability:** Expose a `POST /classify-ticket` endpoint (with `/docs`) taking ticket text (and optional metadata like `user_tier`) and returning a strict Pydantic response (`category`, `priority`, `confidence`, `needs_human_review`).


* **Production standard:** Route low-confidence predictions (for example below a set threshold) to `needs_human_review = True` and track latency benchmarks (such as p95 response time) rather than stopping at a raw notebook prediction.



### Step B — Project 2: PolicyGuard — Multi-Doc Contract & Compliance Copilot (Hybrid RAG)

Build this right after covering RAG, chunking, vector stores, and hybrid retrieval/reranking—before getting pulled into agent orchestration or evaluation suites.

* **Core capability:** Answer questions across multi-page policy, contract, or compliance documents with conversational query rewriting, metadata filtering (`doc_name`, `page_number`, `section`, `department`), strict inline citations (`[doc, page, exact_quote]`), and an explicit out-of-context refusal when evidence is missing.


* **Production standard:** Combine lexical (`BM25`) and dense vector search with a cross-encoder reranker, and include a clear comparison against naive vector retrieval plus a zero-hallucination refusal test on unanswerable questions.



### Step C — Project 3: OpsDesk — Incident & Ticket Resolution Agent (LangGraph + MCP + HITL)

Build this right after learning LangGraph state/routing/persistence, tool calling, Model Context Protocol (MCP), and Human-in-the-Loop (HITL) controls.

* **Core capability:** Model a stateful graph (`StateGraph` with persistence/`thread_id` and async FastAPI endpoints such as `/agent/run` and `/agent/resume`) that gathers SOP/DB context, invokes tools exposed through an MCP server/client setup, and pauses for explicit human approval (`approve` / `reject` / `edit`) before high-risk actions like refunds or escalations.


* **Production standard:** Enforce `max_retries` loop guards and clean fallback/handoff paths instead of unbounded loops or unapproved side effects.



### Step D — Project 4: DueDiligence — Startup & Vendor Research Multi-Agent Analyst (Google ADK)

Build this as a focused build after exploring Google ADK so you can demonstrate multi-agent specialization and compare orchestration trade-offs against LangGraph.

* **Core capability:** Coordinate specialist research sub-agents in parallel (such as product/tech, pricing/market, and risk/compliance), pass findings through a bounded critique/refinement loop (`LoopAgent`), enforce a strict Pydantic executive brief schema, and apply ADK callbacks/guardrails for safety and token/latency logging.


* **Production standard:** Show clear architectural separation and bounded iteration rather than a single monolithic prompt dumping unverified text.



### Step E — Project 5: EvalGate — Automated RAG & Agent Regression Harness (Evals + CI/CD)

Build this after learning LLM/RAG evaluation and after your RAG and agent projects exist, because it serves as the automated test and regression harness for them.

* **Core capability:** Run a versioned golden + adversarial dataset (normal queries, out-of-context traps, tool calls, and prompt-injection cases) using deterministic checks (schema validity, citation presence, refusal behavior) plus RAGAS/DeepEval/G-Eval metrics (context precision/recall, faithfulness, answer relevancy, tool accuracy) alongside latency and token cost tracking.


* **Production standard:** Compare configurations (such as naive retrieval vs. hybrid + reranking or prompt revisions) and enforce pass/fail quality gates via `pytest` and GitHub Actions so regressions block bad changes.



---

## 3. Zero-Budget & Smart Deployment Strategy (No Surprise Bills)

You do not need paid 24x7 cloud servers or an AWS credit card bill to prove your projects work.

* **Docker is mandatory; heavy paid cloud is optional/post-build:** Docker and GitHub are free to use, and a clean `Dockerfile` in every repo proves production packaging while supporting free Hugging Face Docker Spaces hosting.


* **Defer AWS until after core builds:** Keep your focus on local execution, Docker builds, and free/low-cost demos first; only explore AWS concepts/deployment after your projects are built (or when a specific target role calls for it), always setting billing alerts and cleaning up resources.


* **Three recruiter proof pillars for every project:**
1. **Live link** where possible (such as Hugging Face Spaces for interactive UIs/demos, or GitHub Actions CI status/reports for EvalGate).


2. **Clean GitHub repository** with modular code, `Dockerfile`, `.env.example` (never commit `.env` or API keys), test suite, and a clear `README.md`.


3. **Short 60–90 second screen-recording demo** attached in the README as a reliable backup for multi-step agents or rate-limited live calls.





---

## 4. Practical Tips & Best Practices

* **Lead With Numbers and Trade-Offs, Not Generic Labels:** Document before-and-after metrics (retrieval recall, p95 latency, refusal accuracy, or eval pass rates) and explain why you chose specific designs over simpler alternatives.


* **Test Failure Modes Explicitly:** Always include edge-case demonstrations—out-of-context refusals in RAG, low-confidence human review routing in classification, HITL pauses in agents, and CI failures on broken checks.


* **Only Publish Working Links:** Put live URLs on your resume, GitHub, and job profiles only after verifying they load and respond reliably.



Would you like to begin setting up the folder structure and initial code for **Project 1 (Smart Support Ticket Classifier & Priority Router API)** right now, or focus on a specific study topic first?