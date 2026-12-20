# LLM & RAG Evaluation for Applied AI & GenAI — 3-Day Study Map

This study map covers practical evaluation for LLM applications and RAG systems—distinguishing model benchmarks from application behavior, testing retrievers and generators, using LLM-as-a-judge/G-Eval patterns, tracking cost/latency operational metrics, and guarding against regressions—in a focused 3-day track. It uses the reference playlist (`[https://www.youtube.com/watch?v=6W92_t9FveA&list=PLEneLIDJFpcA](https://www.youtube.com/watch?v=6W92_t9FveA&list=PLEneLIDJFpcA)`) and prioritizes hands-on RAG/application reliability over academic leaderboards and long deep-dives.

---

## 1. Day 1 — Core Evaluation Mindset & Judge Patterns

* **Video 02 — Model Evals vs. Application Evals:** Understand why generic model leaderboard scores do not guarantee reliable performance inside your end-to-end RAG or agent application.
* **Video 03 — How to Evaluate LLM Applications:** Build a structured, repeatable mindset for testing real user tasks and failure modes rather than relying on ad-hoc spot checks.
* **Video 05 — LLM Eval Methods (LLM-as-a-Judge / Reference-Based):** Learn how automated evaluators and reference comparisons scale quality checks across dozens or hundreds of test cases without manual line-by-line review.

---

## 2. Day 2 — RAG Evaluation (Retrievers, Generators & Interviews)

* **Video 12 — How to Answer "How Do You Evaluate Your RAG App?" in Interviews:** Structure a clear, end-to-end answer covering component-level and end-to-end checks for technical interviews.
* **Video 13 — How to Test RAG Retrievers (Hands-On):** Verify first whether the right chunks or documents are actually retrieved—since missing or noisy context limits generation quality downstream.
* **Video 14 — Evaluating RAG (Generator & Full Pipeline):** Assess whether generated answers stay faithful to retrieved sources, answer the user's question accurately, and behave reliably across the full pipeline.

---

## 3. Day 3 — G-Eval, Operational Metrics & Regression Testing

* **Video 15 — Mastering G-Eval:** Apply criteria-driven LLM-as-a-judge evaluation to score specific quality dimensions consistently.
* **Video 17 — RAG Operational Evals (Faster & Cheaper):** Measure latency, token usage, and cost alongside quality so optimizations do not silently degrade accuracy or grounding.
* **Video 18 — RAG Regression Testing:** Run repeatable checks whenever prompts, chunking strategies, embeddings, or models change so previously working cases do not regress.

---

## 4. Scope & Deferred Topics for GenAI Focus

* **Videos 01, 04, 06 & 07 (Intro, Broad Evals, Offline/Online Overview, Model Capabilities):** Keep brief or skim if the core evaluation framing is already clear so time stays focused on practical RAG and application checks.
* **Videos 08–11 (Benchmarks, Saturation, Leaderboards & Model Selection Deep-Dives):** Skip or minimize; Applied AI and GenAI engineering roles prioritize application, RAG, and agent evaluation over generic academic benchmark trivia.
* **Videos 16 & 19 (Security/Safety Testing & Live Production Monitoring):** Defer until your core evaluation script and project workflows are in place, then expand as needed for hardening and production rollout.

---

## Practical Tips & Best Practices

* **Evaluate Retrieval Before Blaming the Generator:** Always check whether relevant source chunks are retrieved first; if retrieval misses key facts, prompt tweaks alone will not fix groundedness.
* **Pair Quality Scores With Latency and Cost Metrics:** Track response time and token spend together with accuracy/groundedness so speed and cost optimizations stay grounded in measured trade-offs.
* **Build a Compact Golden Test Set Early:** Create even a small curated set (10–25 realistic, edge-case, and unanswerable questions) and run it automatically whenever you change chunk sizes, prompts, or retrieval logic.
* **Use Clear Rubrics and Deterministic Checks Where Possible:** Combine deterministic assertions (schema validity, required citations, latency bounds, refusal behavior) with structured judge criteria rather than vague "is this good?" prompts.
* **Attach a Lightweight Eval Runner to Your RAG/Agent Projects:** Including a reproducible evaluation script and sample results in your project repository shows practical engineering rigor in interviews.