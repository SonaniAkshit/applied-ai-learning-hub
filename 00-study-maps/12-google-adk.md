# Google ADK (Agent Development Kit) for Applied AI & GenAI — Study Map

This study map covers Google's Agent Development Kit (ADK) as a Python framework for building multi-agent systems, connecting tools and Model Context Protocol (MCP) servers, enforcing structured outputs, managing sessions/state/memory, and adding guardrails and streaming. It uses the reference playlist (`[https://www.youtube.com/watch?v=D3LHFGlYg2E&list=PLC9glLK7aJd4](https://www.youtube.com/watch?v=D3LHFGlYg2E&list=PLC9glLK7aJd4)`) and follows a reverse-order progression (`Video 10` down toward `Video 1`) so foundational setup and tooling come before runtime and production polish.

---

## 1. Reverse-Order Study Sequence (Bottom to Top)

* **Videos 10 & 09 — Overview, Framework Comparison & Setup:** Understand what Google ADK is, how it compares to frameworks like LangGraph, set up your environment, and run initial agents (including multi-model configuration via LiteLLM where applicable).
* **Videos 08 & 07 — Tools & MCP Integration:** Connect custom Python functions/tools and integrate Model Context Protocol (MCP) tools into ADK agents.
* **Video 06 — Structured Outputs:** Enforce schema-validated structured responses (such as Pydantic models) for predictable downstream consumption.
* **Videos 05, 04 & 03 — Sessions, Runners, State & Memory:** Understand core runtime orchestration (`Session`, `Runner`, state management) alongside short-term vs. long-term memory patterns.
* **Videos 02 & 01 — Guardrails/Callbacks & Streaming:** Add execution callbacks/guardrails for safety and control, and examine Server-Sent Events (SSE) / streaming responses for interactive flows.

---

## 2. Roadmap Timing & Fast-Track Scope

* **Timing in Your Roadmap:** Study during the agentic orchestration phase after core Python, prompt engineering, and RAG fundamentals are in place—typically right after building core LangGraph workflows so framework trade-offs are immediately clear.
* **Focused Fast-Track Subset:** If time is tight, prioritize `Videos 10, 09, 08, 07, 05, and 04` first to grasp setup, tools/MCP, structured outputs, and session/state/memory mechanics before diving into callbacks and streaming (`Videos 02–01`).

---

## Practical Tips & Best Practices

* **Watch in Reverse Order (`10` $\rightarrow$ `01`):** Because the playlist is ordered from advanced/polish topics (`01–02`) to introductory/setup topics (`09–10`), starting from the bottom prevents jumping into runners, callbacks, or streaming before basic agent setup and tool wiring make sense.
* **Anchor Concepts Against LangGraph:** Compare how state, routing, tools, MCP, and human/guardrail controls are modeled in LangGraph versus Google ADK so you can explain architectural trade-offs clearly in interviews without duplicating full-scale builds across every framework.
* **Keep Core Agent Logic Modular:** Encapsulate domain logic, tool functions, and validation schemas cleanly so switching or testing orchestration patterns stays lightweight and maintainable.
* **Document Key Differences in Your Notes:** Record a concise comparison table (state handling, tool/MCP wiring, structured output, streaming/callbacks) in your learning log for quick revision before agentic system design discussions.