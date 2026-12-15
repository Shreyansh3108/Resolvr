<div align="center">

<!-- Animated Gradient Wave Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:4F46E5,100:7C3AED&height=210&section=header&text=RESOLVR&fontSize=64&fontColor=ffffff&fontAlignY=38&desc=Autonomous%20B2B%20Support%20Infrastructure&descAlignY=60&descSize=18&animation=fadeIn" width="100%" alt="Resolvr Banner" />

<!-- Animated Typing Tagline -->
<a href="https://resolvr-zeta.vercel.app/">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=18&duration=3000&pause=1000&color=4F46E5&center=true&vCenter=true&width=720&lines=Upload+internal+docs+%26+embed+an+AI+support+widget;Multi-tenant+RAG+with+Cohere%2C+Qdrant+%26+Gemini+(%3C2s);Confidence-gated+replies+%2B+PostgreSQL+human+handoff" alt="Resolvr Typing Tagline" />
</a>

<br />

<!-- Primary Action Buttons -->
[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-resolvr--zeta.vercel.app-4F46E5?style=for-the-badge&logo=vercel&logoColor=white)](https://resolvr-zeta.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/SOURCE_CODE-Shreyansh3108%2FResolvr-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Shreyansh3108/Resolvr)
[![Deployment](https://img.shields.io/badge/STATUS-LIVE_PRODUCTION-10B981?style=for-the-badge)](https://resolvr-zeta.vercel.app/)

<br />

<!-- Balanced 2-Row Tech Stack Pills -->
![Next.js 16](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
<br />
![Neon PostgreSQL](https://img.shields.io/badge/Neon_PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma v5.22](https://img.shields.io/badge/Prisma_v5.22-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant_Vector_DB-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![Cohere](https://img.shields.io/badge/Cohere_Embeddings-39594D?style=flat-square)
![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

<br /><br />

<!-- Quick Navigation -->
[Live Demo](https://resolvr-zeta.vercel.app/) •
[Triage Demo](#grounded-vs-out-of-scope-behavior) •
[Capabilities](#core-capabilities) •
[Architecture](#system-architecture) •
[How It Works](#how-it-works) •
[Database Schema](#multi-tenant-database-schema) •
[Routes](#application-routes) •
[Local Setup](#local-development-setup)

<br />

<!-- Key Metrics Strip -->
<table>
  <tr>
    <td align="center" width="25%"><strong>&lt; 2s</strong><br /><sub>End-to-End RAG Latency</sub></td>
    <td align="center" width="25%"><strong>100%</strong><br /><sub>Tenant Data Isolation</sub></td>
    <td align="center" width="25%"><strong>4-Model</strong><br /><sub>Prisma v5 Postgres Schema</sub></td>
    <td align="center" width="25%"><strong>Zero-Guess</strong><br /><sub>Confidence-Gated Handoff</sub></td>
  </tr>
</table>

</div>

---

> [!IMPORTANT]
> **Why Resolvr exists:** Standard AI chat widgets guess when they do not know an answer. In B2B support, a made-up refund policy or wrong server troubleshooting command breaks customer trust. Resolvr grounds every reply strictly in a company's uploaded PDFs, checks retrieval confidence, and flags out-of-scope conversations for human review with the full chat history logged in PostgreSQL.

---

## Visual Showcase

<!--
  Tip: Drop your PNGs or a short `docs/demo.gif` into a `docs/` folder at the repo root,
  then replace the italic placeholders with:
  <img src="docs/landing.png" width="100%" alt="Landing Page" />
-->

| Public Landing & Widget Preview | Live Triage Sandbox |
| :---: | :---: |
| *Add `docs/landing.png` or `docs/demo.gif`* | *Add `docs/sandbox.png`* |
| **Interactive Ground Truth vs. Out-of-Scope preview** | **Real-time Q&A testing against uploaded PDF manuals** |

| Client Workspace Dashboard | Super Admin Telemetry Console (`/admin`) |
| :---: | :---: |
| *Add `docs/dashboard.png`* | *Add `docs/admin.png`* |
| **PDF ingestion, sandbox testing, and embed setup** | **Cross-tenant overview of active companies & chat logs** |

---

## Grounded vs. Out-of-Scope Behavior

Resolvr scores vector similarity before generating a response. Watch how the triage gate routes real support queries tested against an uploaded hosting manual:

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=14&duration=2600&pause=1600&color=34D399&background=0F172A&center=true&vCenter=true&width=780&height=52&lines=%3E+Q%3A+%22Starter+Plan+storage+limit%3F%22+%E2%86%92+%5B0.842%5D+50GB+NVMe+SSD+(%3C2s);%3E+Q%3A+%22504+Gateway+Timeout+log%3F%22+%E2%86%92+%5B0.910%5D+%2Fvar%2Flog%2Fnginx%2Ferror.log;%3E+Q%3A+%22Give+me+a+60%25+discount%3F%22+%E2%86%92+%5B0.214%5D+OUT-OF-SCOPE+%E2%86%92+Human+Handoff" alt="Live Triage Terminal Simulation" />
</div>

<br />

| Mode | Confidence | Customer Query | Engine Behavior | Result |
| :--- | :---: | :--- | :--- | :--- |
| ![Ground Truth](https://img.shields.io/badge/GROUND_TRUTH-10B981?style=flat-square) | ![0.842](https://img.shields.io/badge/0.842-PASS-10B981?style=flat-square) | *"What is the Starter Plan storage limit?"* | Matches exact doc chunk in Qdrant | Returns grounded reply in `< 2s`: *"50GB of NVMe SSD storage with up to 5 Gbps mitigation..."* |
| ![Ground Truth](https://img.shields.io/badge/GROUND_TRUTH-10B981?style=flat-square) | ![0.910](https://img.shields.io/badge/0.910-PASS-10B981?style=flat-square) | *"What log file should I check for a 504 timeout?"* | Retrieves troubleshooting section | Returns exact file path: `/var/log/nginx/error.log` |
| ![Handoff](https://img.shields.io/badge/OUT_OF_SCOPE-F59E0B?style=flat-square) | ![0.214](https://img.shields.io/badge/0.214-FLAG-F59E0B?style=flat-square) | *"Can you give me a custom 60% discount?"* | Fails confidence threshold | Stops guessing, triggers human handoff, and logs full thread to PostgreSQL |

<details>
<summary><strong>Inspect Sample Grounded vs. Escalation Response Payloads</strong></summary>

```json
// High-Confidence Grounded Reply
{
  "status": "resolved",
  "confidence": 0.842,
  "answer": "The Starter Plan provides 50GB of NVMe SSD storage with up to 5 Gbps DDoS mitigation.",
  "escalated": false
}
```

```json
// Low-Confidence / Out-of-Scope Handoff
{
  "status": "escalated",
  "confidence": 0.214,
  "answer": "This request falls outside the verified documentation. Your conversation has been logged for human support review.",
  "escalated": true
}
```

</details>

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
      <h3>Live Triage Sandbox &amp; Widget</h3>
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

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=13&duration=2800&pause=1400&color=4F46E5&background=EEF2FF&center=true&vCenter=true&width=760&height=42&lines=INGEST%3A+PDF+Upload+%E2%86%92+Chunker+%E2%86%92+Cohere+Embeddings+%E2%86%92+Qdrant+(tenantId);QUERY%3A+Widget+%E2%86%92+Express+RAG+%E2%86%92+Confidence+Gate+%E2%86%92+Gemini+or+Handoff;TELEMETRY%3A+Every+ChatSession+%26+Message+synced+to+Neon+PostgreSQL" alt="Resolvr Pipeline Ticker" />
</div>

<br />

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'curve': 'basis', 'nodeSpacing': 28, 'rankSpacing': 52}, 'themeVariables': {'primaryColor': '#EEF2FF', 'primaryTextColor': '#0F172A', 'primaryBorderColor': '#6366F1', 'lineColor': '#64748B', 'clusterBkg': '#F8FAFC', 'clusterBorder': '#CBD5E1', 'fontSize': '13px'}}}%%
flowchart LR
    subgraph FE["1. Frontend & Widget · Vercel"]
        direction TB
        UP["Next.js Workspace<br/>PDF Upload"]
        WD["Widget & Sandbox<br/>Chat Interface"]
        AD["Super Admin<br/>/admin Telemetry"]
    end

    subgraph BE["2. Express RAG Service"]
        direction TB
        ING["PDF Parser &<br/>Text Chunker"]
        RAG["RAG Query &<br/>Confidence Engine"]
    end

    subgraph AI["3. AI & Data Layer"]
        direction TB
        COH["Cohere API<br/>Embeddings"]
        QDR["Qdrant Cloud<br/>Tenant Vectors"]
        GEM["Gemini API<br/>Grounded LLM"]
        DB[("Neon PostgreSQL<br/>Prisma v5.22")]
    end

    UP -->|"Upload PDF"| ING
    ING --> COH --> QDR
    WD -->|"Chat Query"| RAG
    RAG -->|"Tenant Search"| QDR
    RAG -->|"Grounded Context"| GEM
    RAG -->|"Log Turns"| DB
    AD -->|"Live Queries"| DB

    style UP fill:#EEF2FF,stroke:#4F46E5,color:#1E1B4B
    style WD fill:#EEF2FF,stroke:#4F46E5,color:#1E1B4B
    style AD fill:#EEF2FF,stroke:#4F46E5,color:#1E1B4B
    style ING fill:#F1F5F9,stroke:#475569,color:#0F172A
    style RAG fill:#F1F5F9,stroke:#475569,color:#0F172A
    style COH fill:#DCFCE7,stroke:#16A34A,color:#14532D
    style QDR fill:#FFE4E6,stroke:#E11D48,color:#881337
    style GEM fill:#F3E8FF,stroke:#7C3AED,color:#4C1D95
    style DB fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
```

---

## How It Works

```mermaid
%%{init: {'theme': 'base', 'sequence': {'mirrorActors': false, 'actorMargin': 45, 'messageMargin': 32}, 'themeVariables': {'actorBkg': '#EEF2FF', 'actorBorder': '#4F46E5', 'actorTextColor': '#0F172A', 'signalColor': '#475569', 'activationBkgColor': '#E0E7FF', 'activationBorderColor': '#4F46E5', 'labelBoxBkgColor': '#F8FAFC', 'labelBoxBorderColor': '#CBD5E1'}}}%%
sequenceDiagram
    autonumber
    participant W as Widget / Sandbox
    participant API as Express API
    participant V as Cohere + Qdrant
    participant G as Gemini API
    participant DB as Neon DB

    W->>+API: POST query (tenantId, sessionId)
    API->>DB: Save user message
    API->>+V: Embed query & search (filter: tenantId)
    V-->>-API: Top-K chunks + similarity score

    alt High Retrieval Confidence
        rect rgb(236, 253, 245)
            API->>+G: Generate reply strictly from chunks
            G-->>-API: Grounded answer (< 2s)
            API->>DB: Save assistant reply
            API-->>W: Return answer + confidence score
        end
    else Low Confidence / Out-of-Scope
        rect rgb(255, 251, 235)
            API->>DB: Flag session for human handoff
            API-->>W: Lock auto-reply & trigger handoff
        end
    end
    deactivate API
```

---

## Multi-Tenant Database Schema

Both `resolvr-frontend` and `resolvr-backend` share a unified Prisma v5 schema against Neon PostgreSQL using UUID primary keys and cascade deletion rules:

```mermaid
%%{init: {'theme': 'base', 'er': {'entityPadding': 12}, 'themeVariables': {'primaryColor': '#EEF2FF', 'primaryBorderColor': '#4F46E5', 'primaryTextColor': '#0F172A', 'lineColor': '#64748B', 'attributeBackgroundColorOdd': '#FFFFFF', 'attributeBackgroundColorEven': '#F8FAFC'}}}%%
erDiagram
    direction LR
    Tenant ||--o{ User : "owns"
    Tenant ||--o{ ChatSession : "has (cascade)"
    ChatSession ||--o{ Message : "logs (cascade)"

    Tenant {
        uuid id PK
        string name
        string domain UK
    }
    User {
        uuid id PK
        string email UK
        uuid tenantId FK
    }
    ChatSession {
        uuid id PK
        uuid tenantId FK
        datetime createdAt
    }
    Message {
        uuid id PK
        uuid sessionId FK
        string role
        string content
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

## Engineering Decisions & Fixes

<details>
<summary><strong>1. Enforcing 100% Tenant Isolation Across Two Databases</strong></summary>

<br />

Multi-tenant AI apps fail if either the relational layer or the vector store leaks cross-company context. Resolvr isolates tenants at both layers:
- **PostgreSQL (Relational):** Every `User` and `ChatSession` requires a foreign key to `Tenant`, and every `Message` links to a `ChatSession` with `onDelete: Cascade`.
- **Qdrant (Vector):** Document chunks are tagged with the owning `tenantId` at ingestion time, and every similarity search filters strictly by that tenant's payload ID.

</details>

<details>
<summary><strong>2. Pinning Prisma to v5.22.0 Across the Monorepo</strong></summary>

<br />

Newer Prisma CLI versions (`v7+` / `v8 RC`) removed inline `url = env(...)` datasource configuration in `schema.prisma` and changed CLI commands. Because the frontend and backend share the exact same Neon database and schema, both apps are pinned to `prisma@5.22.0` and `@prisma/client@5.22.0` so schema validation, client generation, and TypeScript types stay identical everywhere.

</details>

<details>
<summary><strong>3. Fixing Vercel Build Prerendering (P2021) on Dynamic DB Pages</strong></summary>

<br />

During Next.js 16 production builds on Vercel, prerendering `/admin` queries `prisma.tenant.findMany()`. Two steps keep production builds reliable:
- Overriding the Vercel build command to `npx prisma generate && npm run build` so the Prisma client is always compiled before Turbopack runs.
- Syncing tables to Neon via `npx prisma db push` prior to initial production builds so `public.Tenant` and related tables exist when Next.js collects page data.

</details>

<details>
<summary><strong>4. Monorepo Folder Structure</strong></summary>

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
<summary><strong>Click to expand setup instructions &amp; environment variables</strong></summary>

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

Generate the Prisma client, sync tables to Neon, and launch the dev server:
```bash
npx prisma generate
npx prisma db push
npm run dev
```

Open `http://localhost:3000` for the app and `http://localhost:3000/admin` for the Super Admin console.

</details>

<details>
<summary><strong>Vercel Production Configuration</strong></summary>

| Setting | Value |
| :--- | :--- |
| **Root Directory** | `resolvr-frontend` |
| **Framework Preset** | `Next.js` |
| **Build Command** | `npx prisma generate && npm run build` |
| **Required Env Vars** | `DATABASE_URL`, `DATABASE_URL_POOLED`, `NEXTAUTH_URL`, `NEXTAUTH_SECRET` |

</details>

---

## Roadmap

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=13&duration=2600&pause=1400&color=4F46E5&background=F8FAFC&center=true&vCenter=true&width=700&height=40&lines=STATUS%3A+Frontend+Live+on+Vercel+%E2%80%A2+4+of+8+Milestones+Shipped;UP+NEXT%3A+Render+Backend+Deploy+%E2%80%A2+Logout+Redirect+%E2%80%A2+Markdown+Bubbles" alt="Roadmap Status Ticker" />
</div>

<br />

- [x] Multi-tenant PDF ingestion pipeline with Cohere embeddings and Qdrant filtering
- [x] Live triage sandbox with confidence-gated Gemini responses
- [x] Super Admin telemetry console connected to Neon PostgreSQL via Prisma v5
- [x] Production frontend deployment on Vercel (`https://resolvr-zeta.vercel.app/`)
- [ ] Deploy Express RAG backend to Render and wire production API base URL
- [ ] Redirect post-logout sessions cleanly back to `/` or `/admin/login` instead of `404`
- [ ] Render Markdown formatting cleanly inside widget chat bubbles
- [ ] Add webhook notification option for flagged human handoff sessions

<div align="center">

<br />

Built by **[Shreyansh Dwivedi](https://github.com/Shreyansh3108)** • [Live Demo](https://resolvr-zeta.vercel.app/)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7C3AED,50:4F46E5,100:0F172A&height=100&section=footer&animation=fadeIn" width="100%" alt="Footer Wave" />

</div>
