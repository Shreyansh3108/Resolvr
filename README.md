# Resolvr

**Multi-tenant B2B AI customer support platform and embeddable chat widget.**

Resolvr lets companies upload their internal documentation (such as support manuals, refund policies, and troubleshooting guides) and embed an AI chat widget directly onto their websites. Customer questions are answered strictly from the company's uploaded docs. When a question falls outside the knowledge base or scores low on retrieval confidence, the agent stops guessing and flags the conversation for human handoff while keeping the full chat history stored in the dashboard.

**Live Demo:** [https://resolvr-zeta.vercel.app/](https://resolvr-zeta.vercel.app/)

---

## What It Does

Most generic chatbots either give vague answers or make things up when a customer asks a specific policy or technical question. Resolvr solves this by tying every response to a company's actual documentation:

- **Upload internal docs:** Companies upload PDF manuals and support guides into their tenant workspace.
- **Test in a live sandbox:** Teams can test real customer questions against the retrieval engine before putting the widget on their site.
- **Answer with confidence checks:** Customer queries are matched against company-specific document chunks. If the match confidence is high, the widget replies with a grounded answer.
- **Flag out-of-scope requests:** If the answer is not in the docs, the widget does not fabricate a response. It triggers a fallback state for human handoff, and the full conversation thread remains logged in PostgreSQL for review.
- **Monitor across tenants:** A Super Admin console tracks active tenants, chat sessions, and message logs in real time.

---

## How It Works

### 1. Document Ingestion Pipeline
1. A company uploads a PDF document (for example, a customer support manual) through the dashboard.
2. The Express backend parses the PDF text and splits it into searchable chunks.
3. Each chunk is converted into vector embeddings using the **Cohere API**.
4. Vectors are stored in **Qdrant** with the company's `tenantId` attached as metadata so records stay strictly isolated per tenant.

### 2. Query Resolution & Escalation Flow
1. A customer asks a question through the embeddable widget or the dashboard sandbox.
2. The backend embeds the query with **Cohere** and runs a tenant-filtered vector similarity search in **Qdrant**.
3. The top matching chunks and their similarity scores are evaluated:
   - **High confidence:** The chunks are passed to the **Gemini API** to generate a direct, grounded answer in under 2 seconds.
   - **Low confidence / Out-of-scope:** The agent avoids hallucinating and triggers the human handoff fallback.
4. Every conversation (`ChatSession`) and individual turn (`Message`) is written to **Neon PostgreSQL** via Prisma so support teams and admins can inspect the full thread.

---

## System Architecture

Resolvr is structured as a monorepo with a Next.js frontend and a Node.js/Express RAG backend sharing the same Neon PostgreSQL schema.

```text
                        ┌────────────────────────────────────┐
                        │      Customer Website / Browser    │
                        │    (Embeddable Resolvr Widget &    │
                        │      Client / Admin Dashboards)    │
                        └─────────────────┬──────────────────┘
                                          │
                                          ▼
                        ┌────────────────────────────────────┐
                        │   resolvr-frontend (Next.js 16)    │
                        │  • Public Pages & Auth (NextAuth)  │
                        │  • Client Workspace & Sandbox UI   │
                        │  • Super Admin Telemetry (/admin)  │
                        │  • Prisma ORM v5 (Read/Write DB)   │
                        └────────┬──────────────────┬────────┘
                                 │                  │
                         REST API│                  │Prisma Client
                                 ▼                  │
                 ┌───────────────────────────┐      │
                 │ resolvr-backend (Express) │      │
                 │ • PDF Parsing & Chunking  │      │
                 │ • RAG Query & Scoring     │      │
                 │ • Tenant-Scoped Retrieval │      │
                 └──────┬──────┬──────┬──────┘      │
                        │      │      │             │
           ┌────────────┘      │      └────────┐    │
           ▼                   ▼               ▼    ▼
  ┌─────────────────┐ ┌────────────────┐ ┌──────────────────────┐
  │ Cohere & Gemini │ │     Qdrant     │ │   Neon PostgreSQL    │
  │  • Embeddings   │ │ Vector Storage │ │ • Tenant             │
  │  • Grounded LLM │ │ (Filtered by   │ │ • User               │
  │    Responses    │ │   tenantId)    │ │ • ChatSession        │
  └─────────────────┘ └────────────────┘ │ • Message            │
                                         └──────────────────────┘
```

---

## Multi-Tenant Data Model

Both services stay in sync using Prisma v5 (`schema.prisma`) against Neon PostgreSQL. Every relational record is scoped by UUID and linked to a tenant:

- **`Tenant`**: Stores each onboarded company (`id`, `name`, `domain`, `createdAt`).
- **`User`**: Company accounts linked via `tenantId` (`id`, `email`, `password`, `name`, `createdAt`).
- **`ChatSession`**: Tracks every support conversation for a specific tenant (`id`, `tenantId`, `createdAt`). Cascade-deleted if a tenant is removed.
- **`Message`**: Stores every user and assistant message inside a session (`id`, `sessionId`, `role`, `content`, `createdAt`) so full conversation histories remain available for review and human handoff.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 16 (App Router), React, TypeScript, Tailwind CSS, ShadCN UI, NextAuth |
| **Backend** | Node.js, Express.js, TypeScript |
| **AI & Retrieval** | Cohere (Embeddings), Qdrant (Vector Search), Google Gemini API (Response Generation) |
| **Database & ORM** | Neon PostgreSQL, Prisma ORM (v5.22.0) |
| **Deployment** | Vercel (Frontend), Render (Backend), Neon (Managed Postgres) |

---

## Repository Structure

```text
Resolvr/
├── resolvr-frontend/           # Next.js 16 application (deployed on Vercel)
│   ├── prisma/
│   │   └── schema.prisma       # Shared PostgreSQL schema (Prisma v5)
│   └── src/
│       └── app/
│           ├── page.tsx        # Landing page with live widget preview
│           ├── dashboard/      # Client workspace (Knowledge Base, Sandbox, Embed)
│           ├── admin/          # Super Admin console & per-tenant telemetry
│           └── api/            # Next.js API routes & auth handlers
│
└── resolvr-backend/            # Node.js + Express RAG service
    ├── prisma/
    │   ├── schema.prisma       # Backend schema & SQL migrations
    │   └── migrations/
    └── server.ts               # Express server, ingestion & RAG endpoints
```

---

## Local Development Setup

### Prerequisites
- Node.js 18+
- A **Neon PostgreSQL** database URL
- API keys for **Google Gemini**, **Cohere**, and **Qdrant**

### 1. Clone the repository

```bash
git clone [https://github.com/Shreyansh3108/Resolvr.git](https://github.com/Shreyansh3108/Resolvr.git)
cd Resolvr
```

### 2. Set up the Backend (`resolvr-backend`)

```bash
cd resolvr-backend
npm install
```

Create a `.env` file inside `resolvr-backend/`:

```env
PORT=5000
DATABASE_URL_NEON="your_neon_postgresql_connection_string"
GEMINI_API_KEY="your_gemini_api_key"
COHERE_API_KEY="your_cohere_api_key"
QDRANT_URL="your_qdrant_cluster_url"
QDRANT_PORT=443
QDRANT_API_KEY="your_qdrant_api_key"
```

Generate the Prisma client and start the backend server:

```bash
npx prisma generate
npm run dev
```

### 3. Set up the Frontend (`resolvr-frontend`)

Open a second terminal from the repository root:

```bash
cd resolvr-frontend
npm install
```

Create a `.env` file inside `resolvr-frontend/`:

```env
DATABASE_URL="your_neon_postgresql_direct_url"
DATABASE_URL_POOLED="your_neon_postgresql_pooled_url"
```

Create a `.env.local` file inside `resolvr-frontend/`:

```env
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your_auth_secret"
```

Generate the Prisma client, sync the tables with Neon, and start the dev server:

```bash
npx prisma generate
npx prisma db push
npm run dev
```

Open `http://localhost:3000` for the main application and `http://localhost:3000/admin` for the Super Admin dashboard.

---

## Deployment Configuration

- **Vercel (Frontend):**
  - **Root Directory:** `resolvr-frontend`
  - **Framework Preset:** `Next.js`
  - **Build Command:** `npx prisma generate && npm run build`
  - **Environment Variables:** `DATABASE_URL`, `DATABASE_URL_POOLED`, `NEXTAUTH_URL`, `NEXTAUTH_SECRET`
- **Database Sync:** Both apps are pinned to **Prisma v5.22.0** so client generation and schema validation stay consistent across local development and production builds. Before the first production build, run `npx prisma db push` so the `Tenant`, `User`, `ChatSession`, and `Message` tables exist in Neon prior to Next.js prerendering.
