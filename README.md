# SAHAYAK ECO SYSTEM

**Sahayak Eco System** is a unified digital ecosystem consisting of two independent platforms: **Sahayak AI**, an AI-powered customer assistance platform, and **Sahayak B2B**, a business and trade management platform. Both applications operate independently while sharing a common long-term ecosystem vision.

[![Sahayak AI Live](https://img.shields.io/badge/Sahayak_AI-Live_on_Vercel-7650E8?style=for-the-badge)](https://sahayak-ai-customer-website.vercel.app/)
[![Sahayak AI API](https://img.shields.io/badge/Sahayak_AI_API-Live_on_Render-46E3B7?style=for-the-badge)](https://sahayak-ai-customer-website.onrender.com/api/health)
[![Sahayak B2B Live](https://img.shields.io/badge/Sahayak_B2B-Live_on_Netlify-00C7B7?style=for-the-badge)](https://sahayak-b2b.netlify.app/)

---

## Project Overview

People and small businesses face two connected bottlenecks:
1. **Access to clear, contextual assistance** across languages, professions, documents, crop/product photos, weather, and government schemes — addressed by **Sahayak AI**.
2. **Access to trustworthy trade connections** for supplier discovery, product catalogues, RFQs, price/MOQ comparison, structured negotiation, and logistics — addressed by **Sahayak B2B**.

This master repository preserves the complete, unmodified source code of both independent platforms side by side alongside unified ecosystem architecture documentation for **SRM University AP — B.Tech CSE Capstone Evaluation** and future ecosystem development.

---

## Platforms Included

### 1. Sahayak AI (`Sahayak-AI/`)
An AI-powered multilingual customer assistance platform for farmers, fishermen, students, artisans, street vendors, shopkeepers, and citizens.
- **Core Features:** Multilingual AI Chat (English, Telugu, Hindi), Gemini Vision Image Analysis, Voice Assistant, PDF/Document Assistant (PyMuPDF + RAG), Language & Translation, Agriculture Market (Agmarknet), Weather & Market Updates, Government Schemes & Eligibility Checker, JWT + Google Sign-In + TOTP 2FA.
- **Live Website:** https://sahayak-ai-customer-website.vercel.app
- **Live Backend Health:** https://sahayak-ai-customer-website.onrender.com/api/health
- **Original Repository:** https://github.com/jayasankartanguturi/SAHAYAK-AI-CUSTOMER-WEBSITE

### 2. Sahayak B2B (`Sahayak-B2B/`)
An AI-enabled B2B business and trade marketplace connecting retailers/buyers, wholesalers/sellers, manufacturers, workers, logistics partners, and platform administrators.
- **Core Features:** Five Role-Based Portals, Business Registration & Verification, Product Catalogue & MOQ Management, RFQ & Quotation Workflows, KAEN Multi-Round Negotiation Engine, Order & Logistics Shipment Tracking, Role-Aware Gemini AI Business Copilot, Argon2id + HttpOnly Session Auth + Google OAuth 2.0 + Audit Logging.
- **Live Website:** https://sahayak-b2b.netlify.app
- **Original Repository:** https://github.com/venkatavarshith999/SAHAYAK-B2B

---

## Ecosystem Architecture

```mermaid
flowchart TB
    subgraph AI["Sahayak AI (Sahayak-AI/)"]
        A1["Frontend: React 18 + Vite 6 + Tailwind v4\n(Vercel)"]
        A2["Backend: Python 3.12 + FastAPI\n(Render)"]
        A3[("MongoDB Atlas")]
        A4["Google Gemini API · Agmarknet · Open-Meteo"]
        A1 --> A2
        A2 --> A3
        A2 --> A4
    end

    subgraph B2B["Sahayak B2B (Sahayak-B2B/)"]
        B1["Frontend: Vite 5 + Vanilla JS\n(Netlify)"]
        B2["Backend: Node.js + Express 4\n(Netlify Server)"]
        B3[("PostgreSQL + Prisma 6")]
        B4["Google Gemini API · KAEN Engine"]
        B1 --> B2
        B2 --> B3
        B2 --> B4
    end

    A2 -. "Future Ecosystem Bridge\n(Opt-in Referral & Signed Webhook Sync)" .-> B2
```

---

## Technology Stack

| Layer | Sahayak AI (`Sahayak-AI/`) | Sahayak B2B (`Sahayak-B2B/`) |
|---|---|---|
| **Frontend** | React 18, Vite 6, Tailwind CSS v4, React Router v7 | Vite 5, Vanilla JS (ES Modules), Custom CSS Design System |
| **Backend** | Python 3.12, FastAPI, Uvicorn, PyMuPDF | Node.js 20+/24, Express 4, Zod, Multer |
| **Database** | MongoDB Atlas (`pymongo[srv]`) | PostgreSQL + Prisma 6 ORM (35 models) |
| **AI Services** | Google Gemini API (`google-genai`) + RAG | Google Gemini API (`@google/genai`) + KAEN Negotiation Engine |
| **Authentication** | JWT (`PyJWT`), `bcrypt`, TOTP 2FA, Google Sign-In | HttpOnly Sessions, `argon2`, Google OAuth 2.0, RBAC |
| **Deployment** | Vercel (Frontend) + Render (Backend) | Netlify (`netlify.toml` + `netlify/server/`) |

---

## Repository Structure

```text
SAHAYAK-ECO-SYSTEM/
├── Sahayak-AI/                                 # Complete Sahayak AI repository (107 files)
│   ├── frontend/                               # React + Vite customer web app
│   ├── backend/                                # Python + FastAPI backend + pytest suite
│   ├── interviewer notes/                      # Field validation interview notes
│   ├── Sahayak_Capstone_Improvements/          # Improved capstone report PDF
│   ├── render.yaml                             # Render backend blueprint
│   ├── ARCHITECTURE.md / DEPLOYMENT.md
│   └── README.md
│
├── Sahayak-B2B/                                # Complete Sahayak B2B repository (92 files)
│   ├── frontend/                               # Vite + Vanilla JS multi-portal frontend
│   ├── backend/                                # Node.js + Express + Prisma + KAEN + tests
│   ├── netlify/                                # Netlify server deployment adapters
│   ├── Sahayak_Capstone_Improvements/          # Improved capstone report PDF
│   ├── netlify.toml                            # Netlify build & server config
│   ├── package.json                            # Workspace scripts
│   └── README.md
│
├── Documentation/                              # Shared Ecosystem Documentation
│   ├── Architecture/ECOSYSTEM-ARCHITECTURE.md
│   ├── API-Documentation/API-REFERENCE.md
│   ├── Database-Documentation/DATABASE-ARCHITECTURE.md
│   ├── Deployment/DEPLOYMENT-ARCHITECTURE.md
│   ├── Integration-Documentation/INTEGRATION-AND-AUTH-ARCHITECTURE.md
│   └── Capstone-Reports/                       # Capstone PPT & Report PDFs
│
├── .gitignore
└── README.md
```

> **Git History Note:** This master repository contains a clean snapshot of all tracked source files from both original repositories without modifying or deleting the original repositories. Full commit histories remain preserved in the original repositories linked above.

---

## Local Development Setup

Each platform is installed and run independently.

### A. Run Sahayak AI Locally

```bash
# 1. Backend (Python 3.12 + FastAPI)
cd Sahayak-AI/backend
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # Fill in GEMINI_API_KEY, MONGODB_URI, DATA_GOV_API_KEY, etc.
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload

# 2. Frontend (React + Vite) — in a second terminal
cd Sahayak-AI/frontend
npm install
cp .env.example .env
npm run dev            # http://localhost:5173
```

### B. Run Sahayak B2B Locally

```bash
cd Sahayak-B2B
npm run install:all
cp backend/.env.example backend/.env   # Fill in DATABASE_URL, SESSION_SECRET, GEMINI_API_KEY, etc.
npm run db:generate
npm run db:migrate

# Terminal 1 — Express Backend (http://localhost:4000)
npm run dev:backend

# Terminal 2 — Vite Frontend (http://localhost:5173)
npm run dev:frontend
```

---

## Environment Configuration

Never commit real `.env` files, API keys, database passwords, or OAuth secrets. See the detailed variable checklists in [DEPLOYMENT-ARCHITECTURE.md](Documentation/Deployment/DEPLOYMENT-ARCHITECTURE.md) and each platform's `.env.example`:
- `Sahayak-AI/backend/.env.example` & `Sahayak-AI/frontend/.env.example`
- `Sahayak-B2B/backend/.env.example`

---

## Deployment Information

- **Sahayak AI Frontend:** Vercel → https://sahayak-ai-customer-website.vercel.app
- **Sahayak AI Backend:** Render → https://sahayak-ai-customer-website.onrender.com
- **Sahayak B2B Platform:** Netlify → https://sahayak-b2b.netlify.app

---

## Future Integration Roadmap

1. **Consent-Based AI-to-Business Referral:** Surface optional Sahayak B2B supplier discovery links at the end of relevant Sahayak AI product/sourcing responses.
2. **Unified Ecosystem SSO:** OpenID Connect identity bridge across Sahayak AI and Sahayak B2B.
3. **End-to-End Signed Request Sync:** Connect Sahayak AI customer requests with Sahayak B2B RFQs via HMAC-SHA256 webhooks.
4. **Omnichannel Access:** WhatsApp Business API and Phone IVR integration for Sahayak AI.
5. **Cross-Platform Analytics:** Aggregated ecosystem insights for NGOs and administrators.

---

## Team & Original Repositories

- **T. Jaya Sankar** (CTO) — [SAHAYAK-AI-CUSTOMER-WEBSITE](https://github.com/jayasankartanguturi/SAHAYAK-AI-CUSTOMER-WEBSITE)
- **K.V. Varshith** (CEO) — [SAHAYAK-B2B](https://github.com/venkatavarshith999/SAHAYAK-B2B)
- **Institution:** SRM University AP — B.Tech Computer Science and Engineering
