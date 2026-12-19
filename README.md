<h1 align="center">Rajkumar Chourasiya</h1>
<h3 align="center">I build RAG systems that know when they don't know.</h3>

<p align="center">
  <b>AI / LLM Engineer</b> · Retrieval-Augmented Generation · Tool-Calling Agents · MCP Protocol<br/>
  📍 Indore, India 🇮🇳 · ☕ powered by chai
</p>

<p align="center">
  <a href="https://myportfoliowebsite-rho-tawny.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000?style=for-the-badge&logo=vercel&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/rajkumar-chourasiya-06548622a"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:rajchourasiya2862002@gmail.com"><img src="https://img.shields.io/badge/Hire%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to-AI%20Engineer%20Roles-success?style=flat-square" />
  <img src="https://img.shields.io/badge/RAG-Hallucination%200.60%20→%200.00-blueviolet?style=flat-square" />
  <img src="https://img.shields.io/badge/CI-4%20repos%20green-brightgreen?style=flat-square" />
</p>

---

## 🎯 The problem I solve

> **Most RAG demos return an answer. Very few can tell you whether that answer is right.**

Companies ship LLM features that hallucinate on out-of-domain questions, leak data across tenants, and silently fail when an upstream provider rate-limits them — and nobody notices until a customer complains.

**I build the layer that catches those failures before your users do:**

- 📊 **Measured retrieval** — every RAG system I ship has an eval harness with Recall@k, hallucination rate and LLM-as-judge faithfulness, plus a reproducible seed script
- 🔒 **Tenant isolation that's tested** — department-scoped retrieval with a regression test proving User A can never read Department B's documents
- 🛡️ **Grounded generation** — explicit refusal instructions + similarity thresholds so the model says *"no relevant information"* instead of guessing
- 💸 **Cost-aware engineering** — local embeddings, batched ingestion, connection pooling; my flagship RAG server runs on a **512 MB free-tier instance** at **$0 embedding cost**

---

## 🏆 Proof, not claims

Real numbers from my own evaluation harness — reproducible with `python -m evals.seed && python -m evals.run`:

| Metric | Before | After | What changed |
|---|:---:|:---:|---|
| **Hallucination rate** (out-of-domain) | 0.60 | **0.00** | Added explicit refusal instruction + similarity threshold |
| **Recall@5** (answerable queries) | 1.00 | **1.00** | pgvector HNSW, cosine, `top_k=5` |
| **Faithfulness** (LLM-as-judge, 1–5) | n/a | **5.00** (n=10) | Fixed silent rate-limit failure that produced 0 judgements |

**And the honest part:** these metrics sit at ceiling because the benchmark is small (15 questions, 15 chunks). Spot checks show **Precision@5 ≈ 0.40** — the right document is found, but ranking is imperfect. Next iteration adds Precision@k, MRR, paraphrased questions and cross-encoder reranking.

*I'd rather show you a 0.40 I understand than a 1.00 I can't defend.*

---

## 🚀 Featured Work

### 🧠 Multi-Department MCP RAG Agent

<p align="center">
  <img src="./assets/mcp-rag-demo.gif" alt="MCP RAG Agent — uploading a document and querying it from VS Code Copilot" width="100%" />
</p>

**Problem:** Teams want their internal docs searchable from inside the IDE, but each department must only see its own documents.

**What I built:** A RAG system exposed as a **Model Context Protocol server** — query your knowledge base directly from VS Code Copilot Chat via `@ai-tutor-rag`, with department-scoped isolation enforced at the retrieval layer.

`Python` `FastMCP` `FastAPI` `PostgreSQL 16` `pgvector` `FastEmbed` `JWT` `Docker`

**Engineering highlights**
- `pgvector` **HNSW** index (`m=16`, `ef_construction=64`) on half-precision `halfvec` columns
- `psycopg_pool` connection pooling; embedding dimension validated against `pg_attribute.atttypmod`, **fails fast** instead of dropping data
- Local **FastEmbed** (`BAAI/bge-small-en-v1.5`, 384-dim) → zero embedding API cost, fits 512 MB RAM
- Sentence-aware chunking with overlap + non-blocking ingestion via `BackgroundTasks`
- Provider-agnostic LLM layer — swap Groq / OpenRouter / Ollama with one env var

**Bugs my eval harness caught** (the part I'm proudest of)
1. A `-4` offset on `atttypmod` made `halfvec(384)` read as `380` → **silently dropped the embeddings table on every init**
2. Missing refusal instruction → model answered 3/5 out-of-domain questions from memory
3. Unhandled daily rate limit → `faithfulness = 0.00, n = 0` that *looked* like a score but meant zero judgements ran

🔗 [**Live Demo**](https://mcp-rag-agent-xr9h.onrender.com/) · [**Source**](https://github.com/techRraj/mcpServerForTuterAiAgent) · ![CI](https://github.com/techRraj/mcpServerForTuterAiAgent/actions/workflows/ci.yml/badge.svg) · Apache-2.0

---

### 🏢 HR AI Management System

<p align="center">
  <img src="./assets/hrms-demo.gif" alt="HR AI System — resume screening and RAG policy assistant" width="100%" />
</p>

**Problem:** HR teams drown in resume screening and repeat the same policy answers all day.

**What I built:** A full enterprise HRMS where AI does the reading — semantic resume ranking against job descriptions, and a RAG assistant that answers policy questions with citations.

`FastAPI` `SQLAlchemy 2.0` `Alembic` `Pinecone` `sentence-transformers` `React 18` `TypeScript` `Tailwind` `TanStack Query` `Docker` `pytest`

**Engineering highlights**
- **4-role RBAC** (Admin / HR / Manager / Employee) gated on both API routes and UI, with an audit log of every sensitive action
- Real workflows: leave request → approval → auto-decremented balance (with refund on cancellation), attendance grids, payroll + emailed payslips
- PDF/DOCX resume parsing with **graceful offline fallback** when no API key is configured
- Layered architecture (`api / services / models / schemas / ai / utils`), Alembic migrations, Dockerfile + compose, pytest suite

🔗 [**Live Demo**](https://hrmsai-mocha.vercel.app/) · [**Source**](https://github.com/techRraj/hraiBackendd) · ![CI](https://github.com/techRraj/hraiBackendd/actions/workflows/ci.yml/badge.svg) · MIT

---

### 🤖 Lead-Capture AI Agent

<p align="center">
  <img src="./assets/agent-demo.gif" alt="AI agent qualifying a visitor and saving the lead to Google Sheets" width="100%" />
</p>

**Problem:** Website visitors leave without enquiring because forms are friction. Owners lose leads they never knew existed.

**What I built:** A Hinglish-first conversational agent that qualifies visitors one question at a time and writes structured leads straight into the owner's Google Sheet — with auto-priority scoring.

`Node.js` `Express` `OpenRouter (Qwen 2.5 72B)` `Zod` `Google Sheets API` `React` `Vite` `Vitest`

**Engineering highlights**
- **Real function calling** — 3 JSON-schema tools with `tool_choice: auto` and a two-pass completion loop
- **Correct multi-turn tool messages** — `role: "tool"` preserved, `content: null` assistant messages with `tool_calls` never dropped (the #1 OpenAI API footgun)
- Zod validation on both requests *and* LLM-generated tool arguments
- `mathjs` for calculations instead of `eval()` — never execute model output
- Exponential-backoff retries, session TTL, response caching, CORS allowlist, Helmet, rate limiting
- ~65% token cost reduction via 300-token reply cap + 10-message history window

🔗 [**Live Demo**](https://ai-agent-ui-fawn.vercel.app/) · [**Backend**](https://github.com/techRraj/ai_agent_backend) · [**Frontend**](https://github.com/techRraj/ai_agent_ui) · ![CI](https://github.com/techRraj/ai_agent_backend/actions/workflows/ci.yml/badge.svg)

---

## 💼 Why hire me

**1. I measure what I build.**
I don't ship a RAG pipeline without an eval harness. Building mine surfaced a destructive data-loss bug, a grounding gap and a silent evaluation failure — all invisible by reading the code. That habit is the difference between "it works on my machine" and "it works in production."

**2. I read the source, not just the docs.**
I know why `pgvector` stores dimension directly in `atttypmod` (no `VARHDRSZ` offset), why `content: null` tool-call messages must survive history filtering, and why reasoning models return empty content when `max_tokens` is too small. These aren't tutorial facts — they're things I hit and fixed.

**3. I ship under real constraints.**
512 MB RAM. Free-tier rate limits. Zero embedding budget. I optimise for those instead of throwing a bigger instance at the problem.

**4. I'm honest about limitations.**
My published benchmarks come with a limitations section. I'll tell you when a metric is at ceiling because the test is easy — not because the system is perfect.

**5. I already own the full stack around the AI.**
FastAPI + Postgres + Alembic + RBAC + Docker + CI on the backend; React + TypeScript + TanStack Query on the frontend. You don't need a second engineer to make my AI feature usable.

**6. I move fast on feedback.**
Point at a gap and it gets closed — often the same day. My commit history shows it.

---

## 🛠️ Tech Stack

**AI / LLM**
`Python` `FastMCP` `RAG` `pgvector` `Pinecone` `FastEmbed` `sentence-transformers` `HNSW` `tool calling` `LLM-as-judge eval` `OpenRouter` `Groq` `Ollama`

**Backend & Data**
`FastAPI` `SQLAlchemy 2.0` `Alembic` `PostgreSQL` `psycopg_pool` `Node.js` `Express` `Zod` `Pydantic` `JWT` `bcrypt` `MongoDB`

**Frontend**
`React 18` `TypeScript` `Vite` `Tailwind` `TanStack Query` `Zustand`

**Infra & Quality**
`Docker` `GitHub Actions` `pytest` `Vitest` `Render` `Vercel` `Neon`

---

## 🧩 Also shipped

| Project | What it is | Live |
|---|---|---|
| **Gym Management** | Full MERN app — members, plans, registration | [Demo](https://gym-managment-gules.vercel.app) |
| **INRFlow** | Fintech UI prototype — wallet, buy/sell, commissions | [Demo](https://inr-flow-payment.vercel.app) |
| **Stock Screener** | Real-time NSE screener, Fyers API + WebSocket alerts | [Source](https://github.com/techRraj/tradingAgentServer) |
| **Resume Builder** | Split frontend/backend resume generator | [Source](https://github.com/techRraj/ResumeBuilderFRONTEND) |
| **Doctor Appointment** | Patient–doctor booking system | [Source](https://github.com/techRraj/Doctor-appointment) |

---

## 📊 Activity

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=techRraj&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=techRraj&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=techRraj&theme=tokyonight&hide_border=true" />
</p>

---

## 🌱 Currently going deeper on

- Hybrid retrieval (BM25 + dense with RRF fusion) and cross-encoder reranking
- Precision@k / MRR benchmarks with paraphrased, cross-domain-confusable questions
- LLM observability — token cost, latency and tool-success tracing
- Streaming (SSE) responses in chat interfaces
- A multilingual generative video pipeline 🎬

---

## 🙋 A bit about me

B.Tech CS. Started in Android/Java, moved to MERN, then fell into AI because I wanted to build things that *reason* — not just CRUD.

I debug stubbornly. I once spent an evening chasing a `faithfulness = 0.00` score through five wrong hypotheses before finding it was a provider's daily quota, not my code. I wrote down all seven bugs I found that day, because the wrong turns taught me more than the fix.

I write code comments in Hindi when I'm thinking out loud, and English when it ships. 😄

---

## 📫 Let's talk

**I'm actively looking for AI / LLM Engineer roles** — full-time, remote or Indore/Bangalore/Pune.

If you're building something with retrieval, agents, or MCP and need someone who'll measure it properly:

<p align="center">
  <a href="mailto:rajchourasiya2862002@gmail.com?subject=AI%20Engineer%20Role"><img src="https://img.shields.io/badge/📧%20Email%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/rajkumar-chourasiya-06548622a"><img src="https://img.shields.io/badge/💼%20Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://myportfoliowebsite-rho-tawny.vercel.app/"><img src="https://img.shields.io/badge/🌐%20See%20My%20Work-000?style=for-the-badge&logo=vercel&logoColor=white" /></a>
</p>

<p align="center"><i>"Turning caffeine into production systems ☕ → 🚀"</i></p>
