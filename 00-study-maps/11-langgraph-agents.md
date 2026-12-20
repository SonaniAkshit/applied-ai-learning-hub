# LangGraph & Agentic AI Workflows for Applied AI & GenAI — Study Map

This study map covers stateful graph workflows, conditional routing, loops/retries, persistence, tool calling, Model Context Protocol (MCP), human-in-the-loop controls, memory patterns, and agentic RAG in a structured sequence tailored for Applied AI and GenAI engineering. It uses the reference playlist (`[https://www.youtube.com/watch?v=yC36gN-rqjo&list=PLKnIA16_RmvYsvB8qkUQuJmJNuiCUJFPL](https://www.youtube.com/watch?v=yC36gN-rqjo&list=PLKnIA16_RmvYsvB8qkUQuJmJNuiCUJFPL)`) and separates core agentic building blocks from deeper project/observability topics so you can build reliable systems without getting overwhelmed by long sessions.

---

## 1. Core LangGraph Foundations, Routing, State & HITL (Priority First)

* **Videos 01–04 — Playlist Intro, Gen AI vs. Agentic AI, What is Agentic AI & LangChain vs. LangGraph:** Build clear framing around autonomous/semi-autonomous tool-using workflows and understand why stateful graphs matter beyond linear chains.
* **Videos 05, 06, 08 & 09 — Core Concepts, Sequential, Conditional & Iterative Workflows:** Learn graph nodes, edges, state updates, branching/routing (`if/else` transitions), and cyclic retry/refinement loops.
* **Videos 10 & 11 — Chatbot & Persistence:** Maintain conversation state across turns and persist checkpoints/state so execution history is saved rather than lost in memory.
* **Videos 18 & 19 — Tools & Building an MCP Client with LangGraph:** Connect external tools and integrate Model Context Protocol (MCP) servers/tools into graph workflows.
* **Video 20 — RAG Using LangGraph:** Structure retrieval and generation steps inside a stateful graph rather than a single rigid pass.
* **Video 21 — Human-in-the-Loop (HITL):** Pause execution before high-impact or irreversible actions to inspect state and require explicit approval.

---

## 2. Practical State, Memory, Planning & Agentic RAG (Build Stage)

* **Videos 14 & 15 — Resume Chat & SQLite Integration:** See practical state management and relational/SQLite persistence patterns in working applications.
* **Videos 23–25 — Memory Concepts, Short-Term & Long-Term Memory:** Distinguish session-scoped working/short-term state from persistent cross-session user preferences and facts.
* **Video 26 — Research-to-Write / Planning Agent:** Examine multi-step planning, research gathering, and structured synthesis across coordinated steps.
* **Videos 27 & 28 — Corrective RAG (CRAG) & Self-RAG:** Add retrieval quality checks, relevance evaluation, and self-reflection/verification loops to reduce groundedness errors in RAG pipelines.

---

## 3. Deferred or Conditional Topics

* **Video 07 — Parallel Workflows:** Useful when independent branches can run concurrently, though mastering sequential, conditional, and iterative loops first is a cleaner foundation.
* **Videos 12 & 13 — UI & Streaming:** Revisit when wiring token/step streaming and user interfaces onto a working backend or demo app.
* **Videos 16 & 17 — LangSmith Crash Course & Observability:** Helpful for tracing, debugging, and evaluating multi-step agent runs, best explored deeply once your core graph flows and project prototypes are running.
* **Video 22 — Subgraphs:** Valuable for modularizing large or nested multi-agent graphs once single-graph routing, loops, and HITL are solid.

---

## Practical Tips & Best Practices

* **Prioritize Core Graph Mechanics and Control Gates First:** Focus early attention on `Videos 05–09` (state, routing, loops) and `Videos 18–21` (tools, MCP, graph RAG, human-in-the-loop) to see how production-style agent workflows differ from simple single-turn LLM calls.
* **Enforce Loop Bounds and Explicit Guardrails:** Always define termination conditions, retry caps (`max_retries`), and human approval checkpoints on risky actions so cyclic graphs never loop infinitely or execute unintended side effects.
* **Separate Short-Term State From Long-Term Memory:** Keep transient step/turn state cleanly scoped to the run or thread, and store durable preferences or facts deliberately rather than dumping everything into every prompt.
* **Use Corrective/Self-Reflective Checks Where Stakes Are High:** Apply retrieval grading and verification steps (like CRAG/Self-RAG patterns) selectively on high-precision workflows so you balance accuracy gains against added latency and token cost.
* **Document Graph State Schemas and Transitions:** Sketch node inputs, shared state fields, and conditional edges in your notes so complex agent behavior stays predictable, debuggable, and easy to explain in interviews.