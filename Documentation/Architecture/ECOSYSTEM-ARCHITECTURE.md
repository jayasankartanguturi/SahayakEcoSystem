# Sahayak Eco System — Architecture Overview

## 1. Overall Sahayak Ecosystem Architecture

**Sahayak Eco System** brings together two **independent, production-deployed platforms** under one master repository while preserving each platform's separate frontend, backend, database, authentication system, and deployment pipeline:

1. **Sahayak AI (`Sahayak-AI/`)** — Multilingual AI-powered customer assistance platform for citizens, farmers, fishermen, students, artisans, street vendors, and small business owners.
2. **Sahayak B2B (`Sahayak-B2B/`)** — AI-assisted B2B business and trade management platform connecting buyers/retailers, wholesalers/sellers, manufacturers, workers, logistics partners, and super admins.

```mermaid
flowchart TB
    subgraph Users["End Users & Businesses"]
        U1["Citizens, Farmers, Students, Artisans"]
        U2["Retailers, Wholesalers, Manufacturers, Logistics, Admins"]
    end

    subgraph AI["Platform 1: Sahayak AI (Independent)"]
        AIFE["React 18 + Vite 6 + Tailwind CSS v4\n(Vercel)"]
        AIBE["Python 3.12 + FastAPI + Uvicorn\n(Render)"]
        AIDB[("MongoDB Atlas\n(Document DB)")]
        AIGEM["Google Gemini API\n(Text & Vision)"]
        AIAG["Agmarknet 2.0 + data.gov.in\n& Open-Meteo Weather"]
        AIFE --> AIBE
        AIBE --> AIDB
        AIBE --> AIGEM
        AIBE --> AIAG
    end

    subgraph B2B["Platform 2: Sahayak B2B (Independent)"]
        B2BFE["Vite 5 + Vanilla JS ES Modules\n(Netlify)"]
        B2BBE["Node.js 20+ / Express 4\n(Netlify Server / Node)"]
        B2BDB[("PostgreSQL + Prisma 6 ORM\n(Relational DB)")]
        B2BGEM["Google Gemini API\n(@google/genai)"]
        KAEN["KAEN Multi-Round\nNegotiation Engine"]
        B2BFE --> B2BBE
        B2BBE --> B2BDB
        B2BBE --> B2BGEM
        B2BBE --> KAEN
    end

    U1 --> AIFE
    U2 --> B2BFE
    AIBE -. "Optional / Future Ecosystem Bridge\n(Signed Webhook / Referral Link)" .-> B2BBE
```

> **Architectural Boundary:** The two applications do **not** share a database, backend process, or frontend bundle. Each operates independently with its own dependencies, environment variables, and deployment host.

---

## 2. Sahayak AI Application Architecture (`Sahayak-AI/`)

- **Frontend (`Sahayak-AI/frontend/`):** React 18, Vite 6, React Router v7, Tailwind CSS v4, Lucide icons, Framer Motion, Web Speech API (`useSpeechRecognition` + `speechSynthesis`), and client-side i18n (`English`, `Telugu`, `Hindi`).
- **Backend (`Sahayak-AI/backend/`):** Python 3.12 + FastAPI (`app/main.py`) organized into modular routers (`auth_router`, `chat_router`, `media_router`, `services_router`, `user_data_router`, `admin_router`, `customer_requests_router`, `agriculture_router`).
- **AI & Knowledge Pipeline:**
  - `google-genai` SDK calling Gemini models (default `gemini-3.5-flash-lite` with ordered fallback chain) for chat, voice assist, image vision analysis, document summarization, and translation.
  - PyMuPDF (`fitz`) for PDF text extraction + in-memory TF-IDF/keyword RAG store (`app/rag.py`) backed by MongoDB document persistence.
- **External Data Services:**
  - Agmarknet 2.0 catalog (`api.agmarknet.gov.in`) + Open Government Data (`api.data.gov.in`) with MongoDB snapshot caching (`app/services/agmarknet_service.py`).
  - Open-Meteo geocoding & weather service (`app/weather_service.py`).
- **Security Middleware:** Sliding-window per-IP rate limiting, security headers (`X-Request-ID`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`), strict image/PDF magic-byte validation, JWT + TOTP 2FA + Google Sign-In.

---

## 3. Sahayak B2B Application Architecture (`Sahayak-B2B/`)

- **Frontend (`Sahayak-B2B/frontend/`):** Vite 5 + Vanilla JavaScript (ES Modules) SPA with custom purple-and-white SaaS CSS design system (`design-system.css`, `components.css`, `animations.css`), client router (`router.js`), centralized store (`store.js`), and role-based portal resolver (`portalResolver.js`).
- **Dedicated Role Portals:** Retailer/Buyer, Wholesaler/Seller, Manufacturer, Worker, Logistics Partner, and Super Admin.
- **Backend (`Sahayak-B2B/backend/`):** Node.js 20+ + Express 4 (`src/server.js`) with 14 modular route files (`auth`, `org`, `buyer`, `seller`, `worker`, `logistics`, `rfq`, `order`, `partnership`, `chat`, `kaen`, `ai`, `notification`, `admin`).
- **KAEN Negotiation Engine (`backend/src/kaen/`):** Structured multi-round B2B price and terms negotiation engine with concession curves and dual-party confirmation.
- **AI Business Copilot (`backend/src/ai/geminiProvider.js`):** `@google/genai` integration with retry, timeout, rate limiting, and fallback models (`gemini-3.6-flash` → `gemini-3.5-flash` → `gemini-3.5-flash-lite`).
- **Security:** Argon2id password hashing, HttpOnly session cookies with SHA-256 hashed session token storage, Google OAuth 2.0, CSRF origin validation, Helmet headers, Zod request validation, RBAC + organization-level isolation, and tamper-evident admin audit logs.

---

## 4. Technology Stack Comparison

| Layer | Sahayak AI (`Sahayak-AI/`) | Sahayak B2B (`Sahayak-B2B/`) |
|---|---|---|
| **Frontend Framework** | React 18 + Vite 6 + Tailwind CSS v4 | Vite 5 + Vanilla JS (ES Modules) + Custom CSS |
| **Backend Runtime** | Python 3.12 + FastAPI + Uvicorn | Node.js 20+ / 24 + Express 4 |
| **Primary Database** | MongoDB Atlas (`pymongo[srv]`) | PostgreSQL + Prisma 6 ORM |
| **AI SDK** | `google-genai` (Python) | `@google/genai` (Node.js) |
| **AI Capabilities** | Multilingual Chat, Vision Image Analysis, Voice Assist, PDF RAG & Summary, Translation | Role-aware B2B AI Copilot + KAEN Negotiation Engine |
| **Authentication** | JWT Bearer Tokens + bcrypt + TOTP 2FA + Google ID Token | HttpOnly Sessions + Argon2id + Google OAuth 2.0 + RBAC |
| **External Data APIs** | Agmarknet 2.0, data.gov.in, Open-Meteo | Google OAuth 2.0, Gemini API |
| **Production Hosting** | Frontend: Vercel · Backend: Render | Netlify (`netlify.toml` + `netlify/server/`) |
| **Live Production URL** | https://sahayak-ai-customer-website.vercel.app | https://sahayak-b2b.netlify.app |
