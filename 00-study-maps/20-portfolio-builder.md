# Portfolio Website Build & Positioning — Study Map

This study map covers how to design, structure, and prompt a modern Applied AI / GenAI engineering portfolio website targeting ~12 LPA engineering roles. It organizes reverse-chronological project showcases (newest first, oldest last), dual GitHub and live demo links, a complete GitHub repository directory, BCA/MCA education, internships, certifications, and modern hiring signals into a single scannable guide.

---

## 1. Visual Design & Scannability Principles

* **Engineering-First Modern Aesthetic:** Use a crisp, high-contrast layout with clean spacing, subtle borders, clear typography, and fast rendering rather than heavy animations or cluttered visual effects.
* **Outcome-Led Positioning:** Avoid generic "Aspiring AI Enthusiast" or "Fresher Seeking Opportunity" headlines; frame your role around building grounded RAG systems, stateful/multi-agent workflows, APIs, and evaluations.
* **Built for a 45-Second Scan:** Surface role clarity, primary navigation/CTAs (`Featured Projects`, `All GitHub Repos`, `Resume`, GitHub/LinkedIn/email), and top projects right away so recruiters and founders grasp your capability immediately.
* **Zero Dead Links & Clean Data Separation:** Store projects, repositories, internships, education, and certifications in structured data files so updates stay easy, and verify every link in an incognito browser before publishing.

---

## 2. Required Sections & Content Structure

* **Hero / Above the Fold:** Clear Applied AI / GenAI engineering headline, concise 1-line value proposition, and action buttons for projects, all GitHub repos, resume, and key profiles.
* **Featured Projects (Newest First, Oldest Last):** Present your flagship builds in reverse chronological order so your most recent systems appear first and your earliest foundation project appears last, with every card/view showing problem + architecture summary, trade-offs/metrics, a **Live Demo** link, and a **GitHub Repo** link:
* **Newest — EvalGate:** Automated LLM, RAG & agent regression harness (RAGAS/DeepEval, G-Eval, deterministic schema/refusal gates, GitHub Actions CI, latency & cost tracking).
* **DueDiligence:** Startup & vendor research multi-agent analyst (Google ADK parallel sub-agents, bounded critic/refinement loop, strict Pydantic brief schema, callbacks/guardrails).
* **OpsDesk:** Incident & ticket resolution agent (LangGraph state machine & persistence, custom MCP server/client tools, Human-in-the-Loop approval gate, retry/loop guards, FastAPI).
* **PolicyGuard:** Multi-doc contract & compliance copilot (BM25 + dense hybrid retrieval, cross-encoder reranking, metadata filtering, strict inline citations, out-of-context refusal).
* **Oldest — Smart Support Ticket Classifier & Priority Router API:** FastAPI + Pydantic schemas, NLP/Transformer text classification, low-confidence routing to human review, and latency benchmarking.


* **All GitHub Repositories Directory:** A searchable or categorized index covering every GitHub repository—projects, experiments, and utilities—each paired with a clear 1–2 line introduction, stack tags, and repository/demo links.
* **Internships & Experience:** Structured entries for all internships and practical engineering roles, detailing deliverables, stack, and outcomes with clean placeholders for exact dates and metrics.
* **Education (BCA & MCA):** Dedicated academic section highlighting both your BCA and MCA degrees, institutions, timelines, and key coursework or project work.
* **Certifications:** Verifiable credentials section listing relevant AI, ML, software, cloud, or data certifications with issuer, year, and credential link placeholders.
* **Tech Stack & Modern Hiring Signals:** Group tools into clean categories (Languages & APIs, RAG & Retrieval, Agents & Protocols like LangGraph/ADK/MCP, Evals & Observability, Containers & CI/CD) alongside concise engineering notes on grounding, tool/HITL safety, evaluation-driven iteration, and Docker + CI/CD reliability.

---

## 3. Ready-to-Use Portfolio Website Build Prompt

Use this prompt directly in your preferred AI coding assistant or builder to generate the portfolio codebase:

```text
Build a fast, modern, high-contrast personal engineering portfolio website for an Applied AI / GenAI Engineer targeting ~12 LPA Applied AI / GenAI engineering roles in Bengaluru.

Design & Aesthetic Direction (2026 Modern Engineering Portfolio):
- Use a crisp, high-contrast layout (clean light or refined dark developer aesthetic with generous whitespace, subtle hairline borders, monospaced metadata/badges, and fast load times).
- Avoid bloated animations, flashy gimmicks, or generic "Aspiring AI Enthusiast" headlines. Lead with concrete systems, measurable reliability/eval/latency results, and production trade-offs.
- Make the site easy to scan in 45 seconds for founders, engineering managers, and recruiters, with clear section navigation, keyboard/mobile responsiveness, and zero broken links.

Required Sections & Ordering:
1. Hero / Above the Fold:
   - Role headline focused on Applied AI / GenAI Engineering (grounded RAG, stateful agents with LangGraph/Google ADK/MCP, FastAPI/Docker backends, and evaluation/CI reliability).
   - Concise value proposition and primary CTAs: "Featured Projects", "All GitHub Repos", "Resume", plus GitHub, LinkedIn, and email links.

2. Featured Projects (STRICTLY NEWEST FIRST, OLDEST LAST):
   - Order projects in reverse chronological order (latest/newest builds first, earliest foundation build last), with placeholders I can easily replace for exact URLs and metrics.
   - Include these projects ordered newest-to-oldest (and support easy addition/reordering):
     1) [Newest] EvalGate — Automated LLM, RAG & Agent Regression Harness (RAGAS/DeepEval, G-Eval, deterministic schema/refusal gates, GitHub Actions CI, latency & cost tracking)
     2) DueDiligence — Startup & Vendor Research Multi-Agent Analyst (Google ADK parallel sub-agents, bounded critic/refinement loop, strict Pydantic schema, callbacks/guardrails)
     3) OpsDesk — Incident & Ticket Resolution Agent (LangGraph state machine & persistence, custom MCP server/client tools, Human-in-the-Loop approval gate, retry/loop guards, FastAPI)
     4) PolicyGuard — Multi-Doc Contract & Compliance Copilot (Hybrid BM25 + dense vector search, cross-encoder reranking, metadata filtering, strict inline citations, out-of-context refusal)
     5) [Oldest] Smart Support Ticket Classifier & Priority Router API (FastAPI + Pydantic schemas, NLP/Transformer text classification, confidence threshold routing to human review, latency benchmarking)
   - Every project card/detail view must include:
     - Problem solved & 1-line architecture summary
     - Key engineering trade-offs & measurable results/metrics (with clear placeholders where numbers are filled in)
     - Both a "Live Demo" link (Hugging Face Space / hosted app / demo walkthrough) AND a "GitHub Repo" link

3. All GitHub Repositories Directory (Complete Repo Index):
   - A dedicated, filterable/searchable section listing ALL of my GitHub repositories—including project repos, learning/experiment repos, and utility repos—each with:
     - Repository name & clear 1–2 line introduction explaining what is inside and why it matters
     - Tech stack tags
     - Direct GitHub repository link (and Live Demo link where applicable)

4. Experience & Internships:
   - A structured timeline/cards section for all internship experiences (and relevant engineering/project roles), highlighting real deliverables, stack used, and measurable outcomes (using editable placeholder blocks so I can plug in each internship's exact company, dates, and bullet points).

5. Education (BCA & MCA):
   - Dedicated academic section featuring both my BCA (Bachelor of Computer Applications) and MCA (Master of Computer Applications) degrees—institution, duration, key coursework/focus areas, and capstone/academic highlights.

6. Certifications & Credentials:
   - Clean, verifiable certifications section listing relevant AI, ML, cloud, software engineering, and data certifications with issuer, year, and credential/verification link placeholders.

7. Modern Hiring Signals ("How I Engineer" & Tech Stack):
   - Group tech stack cleanly into practical categories (Languages & APIs, RAG & Retrieval, Agents & Protocols like LangGraph/ADK/MCP, Evals & Observability, Containers & CI/CD).
   - Include concise engineering notes/cards reflecting what AI hiring teams look for in 2026: grounding & hallucination prevention, agent loop/tool safety & HITL, evaluation-driven iteration & regression testing, and reproducible Docker + CI/CD workflows.

Technical Requirements:
- Store all projects, repositories, internships, education, and certifications in clean, strongly typed data files/JSON/TypeScript objects so updating links, dates, metrics, or adding new repos is effortless.
- Include a "Verify Before Publish" checklist comment in the code reminding to replace all placeholder links/metrics and test every live URL in an incognito window.

```

---

## Practical Tips & Best Practices

* **Build Core Project Proof First, Launch Site in a Short Sprint:** Focus on building your projects, capturing real evaluation/latency numbers, and preparing demos/repos first, then assemble and deploy the site in a focused 2–3 day push.
* **Always Provide Both Live and GitHub Links on Featured Projects:** Pairing live demos (or short walkthrough videos when cold starts/rate limits occur) with clean GitHub repos lets reviewers test behavior and inspect code quality.
* **Keep Featured Projects Curated and All GitHub Repos Indexed:** Use Featured Projects (newest first) for depth and metrics, and use the All GitHub Repositories section to give every repo a clear purpose without crowding your hero showcase.
* **Audit Every Link Before Sharing:** Replace all placeholders, remove unverified/broken URLs, and test every live link in an incognito browser before putting the site on your resume or outreach messages.

Would you like to tailor this build prompt to a specific frontend stack (such as Next.js + Tailwind or a single-file React/HTML page), or move on to a specific project or study topic?


# Zero-Cost Live Portfolio Hosting & Demo Strategy — Study Map

This study map covers how to host a portfolio website, run interactive AI/GenAI project demos, and keep evaluation/code proof live at ₹0 cost without entering payment cards or risking unexpected bills. Static frontend hosts such as GitHub Pages, Cloudflare Pages, Vercel, and Netlify offer no-card free tiers for static portfolios, while Hugging Face Spaces provides free CPU Spaces and limited ZeroGPU quota.

---

## 1. Zero-Cost Hosting Stack by Component

* **Portfolio Website (Static Frontend):** Host a clean HTML/CSS/JS or static-exported React/Next.js site on **GitHub Pages**, **Cloudflare Pages**, **Vercel**, or **Netlify**, all of which support free static hosting without requiring a credit card.
* **Interactive Project Demos (RAG, Agents, Classifiers):** Use **Hugging Face Spaces** (Docker, Gradio, or Streamlit on free CPU/ZeroGPU tiers) for interactive UI demos, keeping compute lightweight so you do not burn through free quotas or pay for 24/7 cloud VMs.
* **Source Code, Tests & CI Gates:** Keep code, `Dockerfile`, `.env.example`, test suites, and GitHub Actions workflows in public **GitHub** repositories so reviewers can inspect engineering quality and automated checks directly.
* **Walkthrough Video Backup:** Record a crisp 60–90 second screen recording for each project and link it in the README/portfolio so a reviewer still sees a full run even if a free Space sleeps, cold-starts, or hits an API rate limit.

---

## 2. Keeping Costs at ₹0 (Avoiding Billing Traps)

* **Skip Card-Required or Always-On Paid Compute:** Do not attach billing cards to cloud platforms or leave paid instances/endpoints running when building a zero-cost portfolio.
* **Avoid Heavy Models & Large Local Weights in Free Spaces:** Free CPU/ZeroGPU tiers have tight memory and daily GPU time limits (free accounts get 3.5 minutes of daily ZeroGPU quota), so call hosted inference APIs or use compact models/pre-indexed sample data rather than loading massive weights in memory.
* **Never Commit Secrets or API Keys:** Store any API keys in Space/host environment secrets—never inside Git repositories—and add rate/usage awareness so public demo visitors cannot exhaust your free API quota quickly.

---

## 3. Practical Tips & Best Practices

* **Ship Static First, Add Dynamic Only When Needed:** A fast static portfolio site loads quickly on global CDNs with zero server maintenance or idle-sleep delays.
* **Design Demos Around Pre-Loaded Sample Data:** Give visitors one-click sample queries/documents in your RAG and agent demos so they can test grounding, citations, refusals, or HITL steps in seconds.
* **Audit Every Link Before Sharing:** Test all portfolio, Hugging Face Space, GitHub, and video links in an incognito browser window to confirm they open cleanly without dead URLs.

Would you like a ready-to-use `Dockerfile` template for hosting a FastAPI + Streamlit/Gradio demo on Hugging Face Spaces, or a checklist for your project `README.md` files?