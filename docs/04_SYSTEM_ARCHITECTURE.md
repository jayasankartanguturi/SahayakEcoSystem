# 04 — System Architecture

> **Architectural Principle:** **Sahayak AI** (`Sahayak-AI/`) and **Sahayak B2B** (`Sahayak-B2B/`) are **two independent, production-deployed web applications** housed in a single ecosystem repository. They do **not** share a database, backend runtime, or frontend bundle.

---

## 1. High-Level Ecosystem Architecture

```mermaid
flowchart TB
    subgraph Users["End Users & Business Stakeholders"]
        U1["Citizens, Farmers, Fishermen, Students, Artisans, Vendors"]
        U2["Retailers, Wholesalers, Manufacturers, Workers, Logistics, Admins"]
    end

    subgraph AI["Platform 1: Sahayak AI (Sahayak-AI/)"]
        AIFE["Frontend: React 18 + Vite 6 + Tailwind CSS v4\nHosted on Vercel"]
        AIBE["Backend: Python 3.12 + FastAPI + Uvicorn\nHosted on Render"]
        AIDB[("MongoDB Atlas\npymongo[srv]")]
        AIGEM["Google Gemini API\n(google-genai: Text & Vision)"]
        AIEXT["External Data APIs\nAgmarknet 2.0 · data.gov.in · Open-Meteo"]
        AIFE --> AIBE
        AIBE --> AIDB
        AIBE --> AIGEM
        AIBE --> AIEXT
    end

    subgraph B2B["Platform 2: Sahayak B2B (Sahayak-B2B/)"]
        B2BFE["Frontend: Vite 5 + Vanilla JS ES Modules\nHosted on Netlify"]
        B2BBE["Backend: Node.js 20+/24 + Express 4\nHosted on Netlify Server"]
        B2BDB[("PostgreSQL + Prisma 6 ORM\nRelational Schema")]
        B2BGEM["Google Gemini API\n(@google/genai Copilot)"]
        KAEN["KAEN Engine\nMulti-Round Negotiation"]
        B2BFE --> B2BBE
        B2BBE --> B2BDB
        B2BBE --> B2BGEM
        B2BBE --> KAEN
    end

    U1 --> AIFE
    U2 --> B2BFE
    AIBE -. "Optional / Future Signed API Bridge\n(Decoupled in current production)" .-> B2BBE
```

---

## 2. Platform 1 — Sahayak AI Architecture (`Sahayak-AI/`)

### Component Stack (Verified from `package.json`, `requirements.txt`, `render.yaml`)
- **Frontend (`Sahayak-AI/frontend/`):** React `18.3.1`, Vite `6.0.5`, React Router `7.18.5`, Tailwind CSS `4.0.0`, Framer Motion `11.15.0`, Lucide React, Web Speech API (`useSpeechRecognition` + `speechSynthesis`), and client-side multilingual i18n (`English`, `Telugu`, `Hindi`).
- **Backend (`Sahayak-AI/backend/`):** Python `3.12`, FastAPI `>=0.115.0`, Uvicorn, Pydantic `>=2.9.0`.
- **Database:** MongoDB Atlas via `pymongo[srv] >=4.10.0`.
- **AI & Document Pipeline:**
  - `google-genai >=1.0.0` (default `gemini-3.5-flash-lite` with fallback chain) powering chat, voice Q&A, Gemini Vision image analysis, document summarization, and translation.
  - PyMuPDF (`pymupdf`) for PDF text extraction paired with an in-memory/MongoDB-backed RAG pipeline (`app/rag.py`).
- **External Integrations:** Agmarknet 2.0 (`api.agmarknet.gov.in`), Open Government Data (`api.data.gov.in`), and Open-Meteo weather API.

### Backend Router Modules (`Sahayak-AI/backend/app/routers/`)
| Router | Responsibility |
|---|---|
| `auth_router.py` | Registration, email/password login, Google Sign-In, JWT bearer auth, TOTP 2FA, onboarding |
| `chat_router.py` | Grounded multilingual AI chat, `/api/voice/assist`, `/api/translate`, persistent conversations |
| `media_router.py` | Gemini Vision `/api/image/analyze`, PDF upload/extraction/RAG Q&A (`/api/documents/*`) |
| `agriculture_router.py` | Agmarknet 2.0 markets, commodities, daily mandi prices, cross-market comparison |
| `services_router.py` | Government schemes & eligibility, Open-Meteo weather, emergency alerts, RAG sources |
| `user_data_router.py` | Profiles, preferences, saved answers, reminders, notifications, support tickets |
| `customer_requests_router.py` | Customer service request tracking & signed webhook sync |
| `admin_router.py` | Admin metrics and operational diagnostics |

---

## 3. Platform 2 — Sahayak B2B Architecture (`Sahayak-B2B/`)

### Component Stack (Verified from `package.json`, `backend/package.json`, `schema.prisma`, `netlify.toml`)
- **Frontend (`Sahayak-B2B/frontend/`):** Vite `5.4.0`, Vanilla JavaScript (ES Modules), custom purple-and-white SaaS CSS design system, client-side SPA router (`router.js`), centralized store (`store.js`), and role-based portal resolver (`portalResolver.js`).
- **Backend (`Sahayak-B2B/backend/`):** Node.js `20+` / `24`, Express `4.21.2`, Zod `3.24.1`, Multer `1.4.5`, Helmet `8.0.0`, `express-rate-limit`.
- **Database:** PostgreSQL with Prisma `6.0.0` ORM (`backend/prisma/schema.prisma`) covering users, organizations, branches, memberships, verification documents, products, production orders, RFQs, quotations, KAEN negotiation sessions/rounds, partnerships, orders, vehicles, shipments, worker tasks/attendance/leaves, B2B chats, AI usage, and tamper-evident admin audit logs.
- **AI & Negotiation Engines:**
  - `@google/genai ^1.0.0` (`backend/src/ai/geminiProvider.js`) with retry, timeout, rate limiting, and fallback models (`gemini-3.6-flash` → `gemini-3.5-flash` → `gemini-3.5-flash-lite`).
  - **KAEN Engine (`backend/src/kaen/`):** Structured multi-round negotiation with buyer/seller bounds, concession rules, and dual-party confirmation.

### Backend Route Modules (`Sahayak-B2B/backend/src/routes/`)
| Route File | Prefix | Responsibility |
|---|---|---|
| `auth.routes.js` | `/api/auth` | Argon2id login/register, HttpOnly SHA-256 sessions, Google OAuth 2.0, verification & resets |
| `org.routes.js` | `/api/org` | Organization profiles, branches, memberships, GSTIN/PAN verification uploads |
| `buyer.routes.js` | `/api/buyer` | Supplier discovery, saved suppliers, purchase requests |
| `seller.routes.js` | `/api/seller` | Product catalogue, MOQ/bulk pricing, stock, production orders |
| `rfq.routes.js` | `/api/rfqs` | RFQ broadcasting, supplier quotations, quote comparison |
| `kaen.routes.js` | `/api/kaen` | Multi-round KAEN negotiation sessions & counteroffers |
| `partnership.routes.js` | `/api/partnerships` | Business partnership requests & approval workflows |
| `order.routes.js` | `/api/orders` | Order creation, fulfillment lifecycle, order history |
| `logistics.routes.js` | `/api/logistics` | Fleet vehicles, driver assignment, shipment tracking, POD notes |
| `worker.routes.js` | `/api/worker` | Worker portal login, assigned tasks, attendance, leave requests |
| `chat.routes.js` | `/api/chat` | Direct business-to-business messaging |
| `ai.routes.js` | `/api/ai` | Role-aware Gemini Business Copilot & token usage logging |
| `notification.routes.js` | `/api/notifications` | Workflow & system notifications |
| `admin.routes.js` | `/api/admin` | Super Admin verification queue, moderation, hash-chained audit logs |

---

## 4. Security & Deployment Summary

| Dimension | Sahayak AI (`Sahayak-AI/`) | Sahayak B2B (`Sahayak-B2B/`) |
|---|---|---|
| **Authentication** | JWT Bearer (`PyJWT`) + `bcrypt` + TOTP 2FA + Google Sign-In | HttpOnly Session Cookies (SHA-256) + `Argon2id` + Google OAuth 2.0 |
| **Access Control** | User-scoped routes + `X-Admin-Key` diagnostics | Multi-portal RBAC (`UserRole`, `WorkerRoleType`) + Org isolation |
| **Request Protection** | Per-IP sliding-window rate limiter, Pydantic validation, file magic-byte checks | Helmet headers, CSRF origin guard, `express-rate-limit`, Zod schemas |
| **Production Hosting** | Frontend: **Vercel** · Backend: **Render** · DB: **MongoDB Atlas** | Frontend + Server: **Netlify** (`netlify.toml`) · DB: **PostgreSQL** |
| **Live URL** | https://sahayak-ai-customer-website.vercel.app/ | https://sahayak-b2b.netlify.app/ |

---

## 5. Additional Technical Documentation

- [`Documentation/Architecture/ECOSYSTEM-ARCHITECTURE.md`](../Documentation/Architecture/ECOSYSTEM-ARCHITECTURE.md)
- [`Documentation/API-Documentation/API-REFERENCE.md`](../Documentation/API-Documentation/API-REFERENCE.md)
- [`Documentation/Database-Documentation/DATABASE-ARCHITECTURE.md`](../Documentation/Database-Documentation/DATABASE-ARCHITECTURE.md)
- [`Documentation/Deployment/DEPLOYMENT-ARCHITECTURE.md`](../Documentation/Deployment/DEPLOYMENT-ARCHITECTURE.md)
- [`Documentation/Integration-Documentation/INTEGRATION-AND-AUTH-ARCHITECTURE.md`](../Documentation/Integration-Documentation/INTEGRATION-AND-AUTH-ARCHITECTURE.md)
