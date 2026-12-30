# AI Chat Assistant — Architecture & Live Showcase

> **Source Code Visibility Notice:** This repository is a **public showcase** containing the live demo link, architecture documentation, and engineering trade-offs for **AI Chat Assistant**. The application source code is maintained in a **private repository**. A guided code walkthrough (FastAPI backend, Angular 22 frontend, auth/session rotation, SSE streaming, and CI pipeline) is available upon request during technical interviews.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_App-0A66C2?style=for-the-badge)](https://ai-chat-assistant-f3u2.onrender.com/chat)
[![Stack](https://img.shields.io/badge/Stack-Angular_22_%7C_FastAPI_%7C_PostgreSQL_16-1F2937?style=for-the-badge)](#tech-stack)
[![API Docs](https://img.shields.io/badge/Production_Swagger-Disabled-6B7280?style=for-the-badge)](#security--production-hygiene)

> **Cold-Start Note:** The live app runs on a free-tier Render instance. If the service has been idle, the first load typically takes **30–60 seconds** to wake up. Once warm, navigation and token streaming run in real time.

---

## Overview

**AI Chat Assistant** is a full-stack modular-monolith application designed for multi-turn LLM chat, custom AI agents, and secure session management. It pairs an **Angular 22** client with an async **Python 3.13 / FastAPI** API, **PostgreSQL 16 (`pgvector`)**, real-time **Server-Sent Events (SSE)** streaming via Groq, and hardened authentication controls.

- **Role:** Sole Developer (Independent Project | 2026 – Present)
- **Live App:** [https://ai-chat-assistant-f3u2.onrender.com/chat](https://ai-chat-assistant-f3u2.onrender.com/chat)
- **Author:** Yuvraj Soni — Senior Full-Stack Engineer (7.5 yrs) · [LinkedIn](https://linkedin.com/in/devyuvraj)

---

## Implemented Today vs. Roadmap

### Implemented Today (Live / Built)

**Frontend**
- Angular 22 modular core/features architecture using TypeScript, Angular Signals, RxJS, Angular Material, and SCSS
- Authentication flows and real-time token-streaming chat UI
- Custom AI agent selection/management interface and multi-turn conversation view

**Backend (`apps/api`)**
- Async Python 3.13 + FastAPI + Uvicorn + Pydantic v2 + SQLAlchemy 2.0 (async via `asyncpg`) + Alembic migrations
- **Auth & Sessions:** JWT authentication with O(1) row-locked `HttpOnly` refresh-token rotation, soft revocation, replay detection, and automated startup stale-session cleanup
- **Non-Blocking Hashing:** Async password and token hashing (`bcrypt` offloaded via `asyncio.to_thread`) to avoid blocking the event loop
- **AI Agents & Chat:** Custom AI agents (custom system prompts, model settings, soft-delete isolation, strict `PATCH` validation) and conversation/message management with atomic transaction boundaries
- **Streaming & Provider Abstraction:** Real-time Groq SSE streaming with pre-stream validation and decoupled DB sessions, behind an extensible `AiProvider` protocol
- **Database:** PostgreSQL 16 with `pgvector` extension enabled via Alembic migrations
- **Middleware & Hygiene:** Pure ASGI request-context middleware (`X-Request-ID` correlation + structured JSON logs), global exception handlers, standardized API response envelope, per-user rate limiting (`slowapi`), strict CORS, and 4,000-character message input bounds

**Quality & DevOps**
- Automated linting, static typing, and async integration testing (`Ruff`, `Mypy`, `Pytest` + `httpx`)
- Containerized dev & production-like builds (`Docker`, `Docker Compose`, `Nginx` reverse proxy)
- GitHub Actions CI pipeline (`ruff`, `mypy`, `alembic`, `pytest`, and Angular production build)

### Roadmap / In Progress (Not Live Yet)

- **RAG & Document Chat (Early Foundation Started):**
  - Dependency/config setup, `pgvector` document schema groundwork, and provider-agnostic `EmbeddingProvider` abstraction are underway
  - Not yet live in production: `.pdf` / `.txt` / `.md` upload & extraction, text chunking, embedding persistence, `pgvector` similarity search, and document-grounded chat with citations
- **Agent Extensions (Planned):** Tool calling and long-term chat memory
- **Evaluation (Planned):** Automated retrieval/response evaluation and latency benchmarking

---

## System Architecture

```mermaid
flowchart LR
    User["User Browser"] --> Web["Angular 22 SPA<br/>(Signals, RxJS, Material)"]
    Web --> Proxy["Nginx Reverse Proxy"]
    Proxy --> Api["FastAPI Backend<br/>(Python 3.13, Async REST & SSE)"]
    Api --> Db[("PostgreSQL 16 + pgvector<br/>(SQLAlchemy 2.0 / Alembic)")]
    Api --> Groq["Groq API<br/>(LLM & SSE Streaming)"]
    Api -.->|"Planned / In Progress"| Rag["Embedding & RAG Pipeline<br/>(Ingestion, Chunking, Search)"]
```

### Private Monorepo Layout (Reference Only)

```text
ai-chat-assistant/
├── .github/workflows/ci.yml      # Ruff, Mypy, Alembic, Pytest & Angular build checks
├── apps/
│   ├── api/                      # FastAPI backend (alembic, app, tests, Dockerfile, pyproject.toml)
│   └── web/                      # Angular 22 SPA (src, Dockerfile, Dockerfile.dev, nginx.conf)
├── docs/
├── docker-compose.dev.yml        # Local hot-reload dev stack (PostgreSQL pgvector + API + Web)
└── docker-compose.yml            # Production-like Docker build (Nginx + Uvicorn + PostgreSQL)
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Angular 22, TypeScript, Angular Signals, RxJS, Angular Material, SCSS |
| **Backend** | Python 3.13, FastAPI, Uvicorn, Pydantic v2, SQLAlchemy 2.0 (Async), Alembic |
| **Database** | PostgreSQL 16 (
