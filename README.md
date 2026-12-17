<h1 align="center">Hi 👋, I'm Rajkumar Chourasiya</h1>
<h3 align="center">AI / LLM Engineer · RAG · Agents · MCP Protocol</h3>

<p align="center">
  <a href="https://myportfoliowebsite-rho-tawny.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/rajkumar-chourasiya-06548622a"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:rajchourasiya2862002@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=techRraj&label=Profile%20Views&color=0e75b6&style=flat" alt="profile views" />
  <img src="https://img.shields.io/github/followers/techRraj?label=Followers&style=flat&color=0e75b6" alt="followers" />
  <img src="https://img.shields.io/badge/Focus-Applied%20AI%20Engineering-blueviolet?style=flat" alt="focus" />
  <img src="https://img.shields.io/badge/Open%20to-AI%20Engineer%20Roles-success?style=flat" alt="open to work" />
</p>

---

## 🧑‍💻 About Me

I build **production AI systems**, not just API wrappers.

My work sits at the intersection of **LLM applications and solid backend engineering** — retrieval pipelines with measured accuracy, tool-calling agents with proper validation and retries, and multi-tenant systems with authentication, migrations and role-based access control.

- 🔭 Currently building: **multi-tenant RAG platforms** and **MCP servers** that plug into VS Code / Copilot
- 🌱 Currently deepening: **hybrid retrieval, cross-encoder reranking, RAG evaluation & LLMOps**
- ⚙️ I care about: connection pooling, cost per query, latency budgets, and shipping on free-tier infra
- 🧠 Background: **B.Tech Computer Science** · full-stack (MERN) + Android/Java before moving into AI
- 📍 Based in **Indore, Madhya Pradesh, India** 🇮🇳
- ☕ Powered by chai and a stubborn debugging habit
- 💬 Ask me about **RAG, pgvector, MCP, FastAPI, tool-calling agents, or React**

---

## 🚀 Featured Projects

### 🧠 Multi-Department MCP RAG Agent
**Retrieval-Augmented Generation + Model Context Protocol server — deployed and usable inside VS Code Copilot.**

`Python` `FastMCP` `FastAPI` `PostgreSQL 16` `pgvector` `FastEmbed` `OpenRouter` `JWT` `Docker`

- **Vector search engineered, not just plugged in** — `pgvector` HNSW index (`m=16`, `ef_construction=64`) on half-precision `halfvec` embeddings, with `psycopg_pool` connection pooling and dynamic embedding-dimension validation
- **Zero-cost embeddings** — local `FastEmbed` (`BAAI/bge-small-en-v1.5`, 384-dim) so the whole system runs on a **512 MB free-tier** instance without OOM
- **Multi-tenant isolation** — department-scoped document access (HR / Legal / Engineering / Sales / Medical), JWT auth + bcrypt, role-based visibility
- **MCP-native** — exposes tools, resources and prompts over stdio; query your knowledge base directly from Copilot Chat via `@ai-tutor-rag`
- **Non-blocking ingestion** — sentence-aware chunking with overlap + FastAPI `BackgroundTasks`
- **Built-in evaluation suite** — Recall@k, hallucination rate on out-of-domain questions, and LLM-as-judge faithfulness scoring

🔗 [Live Demo](https://mcp-rag-agent-xr9h.onrender.com/) · 📂 [Source](https://github.com/techRraj/mcpServerForTuterAiAgent) · 📄 Apache-2.0

---

### 🏢 HR AI Management System
**Full-stack enterprise HRMS with an AI assistant, resume screening and payroll automation.**

`FastAPI` `SQLAlchemy 2.0` `Alembic` `Pinecone` `sentence-transformers` `React 18` `TypeScript` `Tailwind` `TanStack Query` `Zustand` `Docker` `pytest`

- **AI resume screening** — parses PDF/DOCX resumes and ranks candidates against job descriptions using semantic + keyword matching, with a graceful offline fallback
- **RAG policy assistant** — natural-language answers over company policy, backed by Pinecone vector search
- **Real HR workflows** — leave request → approval → auto-decremented balance (with refund on cancellation), attendance grids, payroll generation + emailed payslips
- **Enterprise-grade access control** — 4 roles (Admin / HR / Manager / Employee) gated on both API routes and UI, plus an audit log of every sensitive action
- **Production structure** — layered architecture (`api / services / models / schemas / ai / utils`), Alembic migrations, Pydantic validation, pytest suite, Dockerfile + docker-compose
- **Reporting** — formatted Excel export of any table, live dashboard KPIs

🔗 [Live Demo](https://hrmsai-mocha.vercel.app/) · 📂 [Source](https://github.com/techRraj/hraiBackendd) · 📄 MIT

---

### 🤖 Lead-Capture AI Agent (Real Estate)
**A tool-calling conversational agent that qualifies visitors and writes structured leads straight into the owner's Google Sheet.**

`Node.js` `Express` `OpenRouter (Qwen 2.5 72B)` `Zod` `Google Sheets API` `React` `Vite`

- **Real function calling** — three JSON-schema tools (`get_current_time`, `save_lead_to_sheet`, `calculate`) with `tool_choice: auto` and a two-pass completion loop
- **Validated end to end** — Zod schemas on both incoming requests and LLM-generated tool arguments
- **Resilient by design** — exponential-backoff retries on 429/503, session TTL management, response caching, granular upstream error mapping
- **Deployment-aware auth** — universal Google service-account loader (file path / JSON env var / Render secret file) with auto-refreshing tokens
- **Hinglish-first UX** — language-aware system prompts built for Indian users 🇮🇳
- Hardened with CORS allowlist, graceful shutdown and cold-start self-ping

🔗 [Live Demo](https://ai-agent-ui-fawn.vercel.app/) · 📂 [Backend](https://github.com/techRraj/ai_agent_backend) · 🎨 [Frontend](https://github.com/techRraj/ai_agent_ui)

---

## 🧩 Other Things I've Shipped

| Project | What it is | Stack | Live |
|---|---|---|---|
| **Gym Management** | Full MERN app — members, plans, registration flow | MongoDB · Express · React · Node | [Demo](https://gym-managment-gules.vercel.app) |
| **INRFlow** | Fintech UI prototype — wallet, buy/sell, commission tracking | React · Vite | [Demo](https://inr-flow-payment.vercel.app) |
| **Stock Screener & Alerts** | Real-time NSE screener with broker API + WebSocket alerts | Fyers API · technicalindicators · node-cron · Socket.IO | [Source](https://github.com/techRraj/tradingAgentServer) |
| **Resume Builder** | Split frontend/backend resume generation tool | React · Node · Express | [Source](https://github.com/techRraj/ResumeBuilderFRONTEND) |
| **Doctor Appointment** | Booking system for patients & doctors | MERN | [Source](https://github.com/techRraj/Doctor-appointment) |

---

## 🛠️ Tech Stack

**AI / LLM Engineering**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI%20SDK-412991?style=flat-square&logo=openai&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![MCP](https://img.shields.io/badge/MCP-FastMCP-blueviolet?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-Evaluation-orange?style=flat-square)
![LangChain](https://img.shields.io/badge/OpenRouter-6E56CF?style=flat-square)

**Backend & Data**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy%202.0-D71F00?style=flat-square)
![Alembic](https://img.shields.io/badge/Alembic-6BA81E?style=flat-square)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Tooling & Infra**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

---

## 📊 GitHub Activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=techRraj&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=techRraj&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top languages" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=techRraj&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=techRraj&theme=tokyo-night&hide_border=true&area=true" alt="Contribution graph" />
</p>

---

## 🎯 What I'm Working Toward

- [ ] Hybrid retrieval (BM25 + dense with RRF fusion) and cross-encoder reranking
- [ ] Published RAG benchmarks with live retrieval + LLM-as-judge scoring
- [ ] LLM observability — token cost, latency and tool-success tracing
- [ ] CI pipelines for evaluation and test suites
- [ ] Streaming (SSE) responses in my chat interfaces
- [ ] A generative content pipeline for multilingual animated video 🎬

---

## 📫 Let's Connect

I'm **open to AI / LLM Engineer roles** and interesting collaborations.

- 💼 [LinkedIn](https://www.linkedin.com/in/rajkumar-chourasiya-06548622a)
- 🌐 [Portfolio](https://myportfoliowebsite-rho-tawny.vercel.app/)
- 📧 rajchourasiya2862002@gmail.com

<p align="center"><i>"Turning caffeine into production systems ☕ → 🚀"</i></p>
