<div align="center">

# RESOLVR

### Autonomous B2B Support Infrastructure & Embeddable AI Chat Widget

*Upload internal company documentation, test retrieval accuracy in a live sandbox, and deploy a tenant-isolated AI support widget that knows when to answer—and when to hand off to a human.*

<br />

[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-resolvr--zeta.vercel.app-4F46E5?style=for-the-badge&logo=vercel&logoColor=white)](https://resolvr-zeta.vercel.app/)
[![Repository](https://img.shields.io/badge/GITHUB-Shreyansh3108%2FResolvr-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Shreyansh3108/Resolvr)
[![Status](https://img.shields.io/badge/STATUS-LIVE_ON_VERCEL-10B981?style=for-the-badge)](https://resolvr-zeta.vercel.app/)

<br />

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Neon_PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma_v5.22-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant_Vector_DB-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![Cohere](https://img.shields.io/badge/Cohere_Embeddings-39594D?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

<br />

[Live Demo](https://resolvr-zeta.vercel.app/) •
[How It Works](#-how-it-works) •
[Architecture](#-system-architecture) •
[Data Model](#-multi-tenant-database-schema) •
[Routes](#-application-routes) •
[Engineering Notes](#-engineering-decisions--fixes) •
[Local Setup](#-local-development-setup)

</div>

---

> [!IMPORTANT]
> **Why Resolvr exists:** Standard AI chat widgets guess when they do not know an answer. In B2B support, a made-up refund policy or wrong server troubleshooting command breaks customer trust. Resolvr grounds every reply strictly in a company's uploaded PDFs, checks retrieval confidence, and flags out-of-scope conversations for human review with the full chat history logged in PostgreSQL.

---

## Visual Showcase

<!--
  Drop your screenshots into a `docs/` folder at the repo root and uncomment the <img> tags below
  to activate the 2-column visual showcase on GitHub.
-->

| Public Landing & Interactive Widget Preview | Sandbox Triage & Grounded Retrieval |
| :---: | :---: |
| *Add `docs/landing.png` here* | *Add `docs/sandbox.png` here* |
| **Live hero preview with Ground Truth vs. Out-of-Scope modes** | **Real-time Q&A testing against uploaded PDF manuals** |

| Client Workspace Dashboard | Super Admin Telemetry Console (`/admin`) |
| :---: | :---: |
| *Add `docs/dashboard.png` here* | *Add `docs/admin.png` here* |
| **Document ingestion, sandbox testing, and widget embed setup** | **Cross-tenant overview of active companies & live chat logs** |

---

## Grounded vs. Out-of-Scope Behavior

Resolvr evaluates vector similarity before generating a response. Here is how the retrieval engine handles two different customer queries against a company support manual:

| Mode | Customer Query | Engine Behavior | Result |
| :--- | :--- | :--- | :--- |
| **Ground Truth** | *"What is the Starter Plan storage limit?"* | Matches exact doc chunk in Qdrant (e.g., confidence `0.842`) | Returns grounded answer in `< 2s`: *"50GB of NVMe SSD storage with up to 5 Gbps mitigation..."* |
| **Ground Truth** | *"What log file should I check for a 504 timeout?"* | Retrieves technical troubleshooting section | Returns exact path: `/var/log/nginx/error.log` |
| **Out-of-Scope** | *"Can you give me a custom 60% discount?"* | Fails retrieval confidence threshold | Stops guessing, triggers human handoff fallback, and logs the full thread to PostgreSQL |

---

## Core Capabilities

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Multi-Tenant Knowledge Base</h3>
      Companies upload internal PDFs (support manuals, SLA docs, refund policies). Text is parsed, chunked, embedded with Cohere, and indexed in Qdrant with strict <code>tenantId</code> filtering so data never leaks across organizations.
    </td>
    <td width="50%" valign="top">
      <h3>Confidence-Gated RAG Pipeline</h3>
      Every query is matched against the tenant's vector namespace first. Gemini only responds when relevant ground-truth context exists, preventing hallucinations and delivering answers in under 2 seconds.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Live Triage Sandbox & Widget</h3>
      Teams can verify answers against their own uploaded manuals in the dashboard sandbox before embedding the widget on their production website.
    </td>
    <td width="50%" valign="top">
      <h3>Super Admin Telemetry Console</h3>
      A dedicated <code>/admin</code> dashboard powered by Next.js 16 and Prisma reads live Neon PostgreSQL tables to inspect registered tenants, active sessions, and full conversation transcripts.
    </td>
  </tr>
</table>

---

## System Architecture

GitHub renders the interactive diagram below—use the pan and zoom controls in the corner to inspect the data flow across the monorepo.

```mermaid
flowchart TB
    subgraph Client["Client Layer (Browser)"]
        W["Embeddable Resolvr Widget"]
        UI["Client Workspace & Super Admin UI"]
    end

    subgraph Frontend["resolvr-frontend · Next.js 16 (Vercel)"]
        APP["App Router Pages & Layouts"]
        AUTH["NextAuth Session Layer"]
        ADMIN["Super Admin Console (/admin)"]
        PRISMA_FE["Prisma Client v5.22"]
    end

    subgraph Backend["resolvr-backend · Node.js + Express"]
        INGEST["PDF Parser & Text Chunker"]
        RAG["RAG Query & Confidence Engine"]
        PRISMA_BE["Prisma Client v5.22"]
    end

    subgraph Infra["AI & Data Infrastructure"]
        COHERE["Cohere API<br/>(Text Embeddings)"]
        QDRANT["Qdrant Cloud<br/>(Tenant-Filtered Vectors)"]
        GEMINI["Google Gemini API<br/>(Grounded Generation)"]
        NEON[("Neon PostgreSQL<br/>(Tenant, User, ChatSession, Message)")]
    end

    W -->|"Chat Query"| RAG
    UI --> APP
    APP --> AUTH
    APP --> ADMIN
    APP -->|"Upload PDF / Test Query"| INGEST
    APP -->|"Sandbox Query"| RAG

    INGEST -->|"Generate Embeddings"| COHERE
    INGEST -->|"Upsert w/ tenantId"| QDRANT

    RAG -->|"Embed Query"| COHERE
    RAG -->|"Filtered Similarity Search"| QDRANT
    RAG -->|"High-Confidence Context"| GEMINI
    RAG -->|"Persist Session & Messages"| PRISMA_BE

    ADMIN --> PRISMA_FE
    PRISMA_FE --> NEON
    PRISMA_BE --> NEON
```

---

## How It Works

### Query Resolution & Human Handoff Flow

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant Widget as Resolvr Widget / Sandbox
    participant API as Express RAG Backend
    participant Cohere as Cohere Embeddings
    participant Qdrant as Qdrant Vector DB
    participant Gemini as Gemini API
    participant DB as Neon PostgreSQL

    Customer->>Widget: Submits support question
    Widget->>API: POST query + tenantId + sessionId
    API->>DB: Log user Message in ChatSession
    API->>Cohere: Convert query into vector
    Cohere-->>API: Query embedding
    API->>Qdrant: Similarity search (filter: tenantId)
    Qdrant-->>API: Top-K document chunks + scores

    alt High Retrieval Confidence
        API->>Gemini: Prompt with strict doc context
        Gemini-->>API: Grounded answer (< 2s)
        API->>DB: Save assistant response
        API-->>Widget: Return answer + confidence score
    else Low Confidence / Out-of-Scope
        API->>DB: Log fallback escalation state
        API-->>Widget: Lock auto-reply & flag for human handoff
    end
```

---

## Multi-Tenant Database Schema

Both `resolvr-frontend` and `resolvr-backend` share a unified Prisma v5 schema against Neon PostgreSQL. All relational entities use UUID primary keys with cascade deletion rules to maintain strict tenant boundaries.

```mermaid
erDiagram
    Tenant ||--o{ User : "owns"
    Tenant ||--o{ ChatSession : "has"
    ChatSession ||--o{ Message : "contains"

    Tenant {
        string id PK "UUID"
        string name
        string domain UK
        datetime createdAt
    }

    User {
        string id PK "UUID"
        string email UK
        string password
        string name
        string tenantId FK
        datetime createdAt
    }

    ChatSession {
        string id PK "UUID"
        string tenantId FK "onDelete: Cascade"
        datetime createdAt
    }

    Message {
        string id PK "UUID"
        string sessionId FK "onDelete: Cascade"
        string role "user | assistant"
        string content
        datetime createdAt
    }
```

---

## Application Routes

| Area | Route | Purpose |
| :--- | :--- | :--- |
| **Public** | `/` | Landing page with interactive Ground Truth / Out-of-Scope widget preview |
| **Public** | `/workflow`, `/vision` | Product pipeline overview and technical approach |
| **Client Workspace** | `/dashboard` | Tenant workspace home and summary telemetry |
| **Client Workspace** | `/dashboard/knowledge` | Upload and manage company PDF documentation |
| **Client Workspace** | `/dashboard/sandbox` | Live triage sandbox to test questions against the retrieval engine |
| **Client Workspace** | `/dashboard/deploy` | Copy embeddable widget setup for external websites |
| **Super Admin** | `/admin` | Live PostgreSQL overview of all onboarded tenants and session counts |
| **Super Admin** | `/admin/tenant/[tenantId]` | Per-tenant drill-down showing users and full chat histories |
| **Auth** | `/admin/login`, `/admin/register` | Account authentication flows |

---

## Tech Stack Overview

| Category | Stack | Role in Resolvr |
| :--- | :--- | :--- |
| **Frontend** | Next.js 16 (App Router), React, TypeScript | Full-stack UI, server components, API routes |
| **Styling & Auth** | Tailwind CSS, ShadCN UI, NextAuth | Responsive UI components and session protection |
| **Backend** | Node.js, Express.js, TypeScript | PDF ingestion, chunking, RAG orchestration |
| **Vector & LLM** | Cohere, Qdrant, Google Gemini API | Embeddings, tenant-filtered search, grounded generation |
| **Database** | Neon PostgreSQL, Prisma ORM (`v5.22.0`) | Multi-tenant relational persistence & live admin telemetry |
| **Hosting** | Vercel (Frontend), Render (Backend), Neon (DB) | Git-connected deployments & serverless Postgres |

---

## Engineering Decisions & Fixes

<details>
<summary><strong>1. Enforcing 100% Tenant Isolation Across Two Databases</strong></summary>

<br />

Multi-tenant AI apps can fail if either the relational layer or the vector store leaks cross-company context. Resolvr isolates tenants at both layers:
- **PostgreSQL (Relational):** Every `User` and `ChatSession` requires a foreign key to `Tenant`, and every `Message` links to a `ChatSession` with `onDelete: Cascade`.
- **Qdrant (Vector):** Document chunks are tagged with the owning `tenantId` at ingestion time, and every similarity search filters strictly by that tenant's payload ID.

</details>

<details>
<summary><strong>2. Pinning Prisma to v5.22.0 Across the Monorepo</strong></summary>

<br />

Newer Prisma CLI versions (`v7+` / `v8 RC`) removed inline `url = env(...)` datasource configuration in `schema.prisma` and altered default CLI commands. Because the frontend and backend share the exact same Neon database and schema definition, both apps are pinned to `prisma@5.22.0` and `@prisma/client@5.22.0` so schema validation, client generation, and TypeScript types stay identical everywhere.

</details>

<details>
<summary><strong>3. Fixing Vercel Build Prerendering (P2021) on Dynamic DB Pages</strong></summary>

<br />

During Next.js 16 production builds on Vercel, prerendering `/admin` queries `prisma.tenant.findMany()`. Two steps guarantee clean production builds:
- Overriding the Vercel build command to `npx prisma generate && npm run build` so the Prisma client is always compiled before Turbopack runs.
- Syncing tables to Neon via `npx prisma db push` before the initial build so `public.Tenant` and related tables exist when Next.js collects page data.

</details>

<details>
<summary><strong>4. Repository Folder Structure</strong></summary>

```text
Resolvr/
├── resolvr-frontend/              # Next.js 16 app (Vercel Root Directory)
│   ├── prisma/
│   │   └── schema.prisma          # Shared Neon schema (Prisma v5.22.0)
│   └── src/
│       ├── app/
│       │   ├── page.tsx           # Landing page & interactive widget demo
│       │   ├── dashboard/         # Client workspace (knowledge, sandbox, deploy)
│       │   ├── admin/             # Super Admin console & tenant drill-down
│       │   └── api/               # Auth & server route handlers
│       ├── components/            # Reusable UI & widget components
│       └── lib/                   # Prisma client singleton & utilities
│
└── resolvr-backend/               # Express RAG service
    ├── prisma/
    │   ├── schema.prisma          # Backend schema definition
    │   └── migrations/            # SQL migration history
    └── server.ts                  # Express server, ingestion & RAG endpoints
```

</details>

---

## Local Development Setup

<details>
<summary><strong>Click to expand full setup instructions & environment variables</strong></summary>

### Prerequisites
- Node.js 18+
- A **Neon PostgreSQL** database
- API keys for **Google Gemini**, **Cohere**, and **Qdrant Cloud**

### 1. Clone the repository
```bash
git clone [https://github.com/Shreyansh3108/Resolvr.git](https://github.com/Shreyansh3108/Resolvr.git)
cd Resolvr
```

### 2. Configure & run the Backend (`resolvr-backend`)
```bash
cd resolvr-backend
npm install
```

Create `resolvr-backend/.env`:
```env
PORT=5000
DATABASE_URL_NEON="your_neon_postgresql_connection_string"
GEMINI_API_KEY="your_gemini_api_key"
COHERE_API_KEY="your_cohere_api_key"
QDRANT_URL="your_qdrant_cluster_url"
QDRANT_PORT=443
QDRANT_API_KEY="your_qdrant_api_key"
```

Generate the Prisma client and start the backend:
```bash
npx prisma generate
npm run dev
```

### 3. Configure & run the Frontend (`resolvr-frontend`)
```bash
cd resolvr-frontend
npm install
```

Create `resolvr-frontend/.env`:
```env
DATABASE_URL="your_neon_postgresql_direct_url"
DATABASE_URL_POOLED="your_neon_postgresql_pooled_url"
```

Create `resolvr-frontend/.env.local`:
```env
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your_nextauth_secret"
```

Generate the Prisma client, sync the database schema, and start the dev server:
```bash
npx prisma generate
npx prisma db push
npm run dev
```

Visit `http://localhost:3000` for the app and `http://localhost:3000/admin` for the Super Admin console.

</details>

<details>
<summary><strong>Vercel Production Configuration Checklist</strong></summary>

| Setting | Value |
| :--- | :--- |
| **Root Directory** | `resolvr-frontend` |
| **Framework Preset** | `Next.js` |
| **Build Command** | `npx prisma generate && npm run build` |
| **Required Env Vars** | `DATABASE_URL`, `DATABASE_URL_POOLED`, `NEXTAUTH_URL`, `NEXTAUTH_SECRET` |

</details>

---

## Roadmap & Active Improvements

- [x] Multi-tenant PDF ingestion pipeline with Cohere embeddings and Qdrant filtering
- [x] Live triage sandbox with confidence-gated Gemini responses
- [x] Super Admin telemetry console connected to Neon PostgreSQL via Prisma v5
- [x] Production frontend deployment on Vercel (`https://resolvr-zeta.vercel.app/`)
- [ ] Deploy Express RAG backend to Render and wire production API base URL
- [ ] Redirect post-logout sessions cleanly back to `/` or `/admin/login` instead of `404`
- [ ] Render Markdown formatting cleanly inside widget chat bubbles (bolding, bullet lists, code paths)
- [ ] Add webhook notification option for flagged human handoff sessions

---

<div align="center">

Built by **[Shreyansh Dwivedi](https://github.com/Shreyansh3108)** • [Live App](https://resolvr-zeta.vercel.app/)

</div>
