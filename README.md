# 🌐 SAHAYAK ECOSYSTEM
### One Ecosystem. Two Independent Platforms. One Vision for Accessible AI & B2B Trade.

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Montserrat&weight=700&size=30&duration=2600&pause=900&color=2563EB&center=true&vCenter=true&width=880&height=70&lines=Welcome+to+SAHAYAK+ECOSYSTEM;Sahayak+AI+%7C+AI+Assistance+for+Every+Profession;Sahayak+B2B+%7C+Marketplace+%26+Trade+Management;Two+Independent+Platforms.+One+Unified+Vision." alt="Sahayak Ecosystem Animated Banner"/>
</p>

<p align="center">
  <strong>Intelligent Multilingual Assistance for People. Structured Marketplace & Trade Management for Businesses.</strong>
</p>

<p align="center">
  <a href="https://sahayak-ai-customer-website.vercel.app/">
    <img src="https://img.shields.io/badge/Live_App-Sahayak_AI-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Sahayak AI Live"/>
  </a>
  <a href="https://sahayak-b2b.netlify.app/">
    <img src="https://img.shields.io/badge/Live_App-Sahayak_B2B-7C3AED?style=for-the-badge&logo=netlify&logoColor=white" alt="Sahayak B2B Live"/>
  </a>
  <a href="https://github.com/jayasankartanguturi/SAHAYAK-AI-CUSTOMER-WEBSITE">
    <img src="https://img.shields.io/badge/Original_Repo-Sahayak_AI-181717?style=for-the-badge&logo=github" alt="Sahayak AI Repo"/>
  </a>
  <a href="https://github.com/venkatavarshith999/SAHAYAK-B2B">
    <img src="https://img.shields.io/badge/Original_Repo-Sahayak_B2B-181717?style=for-the-badge&logo=github" alt="Sahayak B2B Repo"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 18"/>
  <img src="https://img.shields.io/badge/Vite-5_%26_6-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4"/>
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.12"/>
  <img src="https://img.shields.io/badge/FastAPI-0.115+-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Node.js-20%2B_%2F_24-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Express-4.21-000000?style=flat-square&logo=express&logoColor=white" alt="Express 4"/>
  <img src="https://img.shields.io/badge/MongoDB_Atlas-Document_DB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB Atlas"/>
  <img src="https://img.shields.io/badge/PostgreSQL-Prisma_6_ORM-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL + Prisma 6"/>
  <img src="https://img.shields.io/badge/Google_Gemini-AI_%26_Vision-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Google Gemini"/>
</p>

---

## ✨ About Sahayak Ecosystem

**Sahayak Ecosystem** is a unified B.Tech academic capstone repository that brings together **two independent, production-deployed digital platforms** under a shared vision—while strictly preserving each platform's separate frontend, backend, database, authentication system, dependencies, and deployment pipeline.

<table>
<tr>
<td width="50%" valign="top">

### 🤖 Sahayak AI
**AI Assistance for Every Profession**

A multilingual, multimodal AI assistance platform built for citizens, farmers, fishermen, students, artisans, street vendors, and small business owners—offering grounded AI chat, Gemini Vision image analysis, voice interaction, PDF document RAG, live Agmarknet mandi prices, weather, and government scheme guidance.

- **Directory:** [`Sahayak-AI/`](./Sahayak-AI)
- **Live Frontend:** [sahayak-ai-customer-website.vercel.app](https://sahayak-ai-customer-website.vercel.app/)
- **Live Backend Health:** [sahayak-ai-customer-website.onrender.com/api/health](https://sahayak-ai-customer-website.onrender.com/api/health)
- **Original Repository:** [jayasankartanguturi/SAHAYAK-AI-CUSTOMER-WEBSITE](https://github.com/jayasankartanguturi/SAHAYAK-AI-CUSTOMER-WEBSITE)

</td>
<td width="50%" valign="top">

### 🏢 Sahayak B2B
**Marketplace & Trade Management**

An AI-assisted B2B trading and procurement platform connecting retailers/buyers, wholesalers/sellers, manufacturers, workers, logistics partners, and super admins—featuring multi-portal RBAC, product catalogues, RFQs & quotations, the KAEN multi-round negotiation engine, order & shipment management, and a role-aware Gemini Business Copilot.

- **Directory:** [`Sahayak-B2B/`](./Sahayak-B2B)
- **Live Platform:** [sahayak-b2b.netlify.app](https://sahayak-b2b.netlify.app/)
- **Original Repository:** [venkatavarshith999/SAHAYAK-B2B](https://github.com/venkatavarshith999/SAHAYAK-B2B)

</td>
</tr>
</table>

> **Architectural Independence:** `Sahayak-AI` and `Sahayak-B2B` do **not** share a database, backend process, or frontend bundle. Each application runs, builds, tests, and deploys independently.

---

# 🏗️ Ecosystem Architecture

```mermaid
flowchart TB
    subgraph Users["End Users & Businesses"]
        U1["Citizens, Farmers, Fishermen, Students, Artisans, Vendors"]
        U2["Retailers, Wholesalers, Manufacturers, Workers, Logistics, Admins"]
    end

    subgraph AI["Platform 1: Sahayak AI (Sahayak-AI/)"]
        AIFE["React 18 + Vite 6 + Tailwind CSS v4\n(Vercel)"]
        AIBE["Python 3.12 + FastAPI + Uvicorn\n(Render)"]
        AIDB[("MongoDB Atlas\n(pymongo[srv])")]
        AIGEM["Google Gemini API\n(google-genai: Text & Vision)"]
        AIEXT["Agmarknet 2.0 + data.gov.in\n& Open-Meteo Weather"]
        AIFE --> AIBE
        AIBE --> AIDB
        AIBE --> AIGEM
        AIBE --> AIEXT
    end

    subgraph B2B["Platform 2: Sahayak B2B (Sahayak-B2B/)"]
        B2BFE["Vite 5 + Vanilla JS ES Modules\n(Netlify)"]
        B2BBE["Node.js 20+/24 + Express 4\n(Netlify Server / Node)"]
        B2BDB[("PostgreSQL + Prisma 6 ORM\n(Relational DB)")]
        B2BGEM["Google Gemini API\n(@google/genai Copilot)"]
        KAEN["KAEN Multi-Round\nNegotiation Engine"]
        B2BFE --> B2BBE
        B2BBE --> B2BDB
        B2BBE --> B2BGEM
        B2BBE --> KAEN
    end

    U1 --> AIFE
    U2 --> B2BFE
    AIBE -. "Optional / Future Signed Bridge\n(Not coupled in core runtime)" .-> B2BBE
```

---

# 🚀 Platform Breakdown

## 01. 🤖 Sahayak AI — *AI Assistance for Every Profession*

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Montserrat&weight=600&size=21&duration=2500&pause=900&color=2563EB&center=true&vCenter=true&width=720&lines=Multilingual+AI+Chat+(English%2C+Telugu%2C+Hindi);Gemini+Vision+Image+Analysis+%26+PDF+Document+RAG;Live+Agmarknet+2.0+Mandi+Prices+%26+Weather;Government+Schemes+%26+Profession-Specific+Guidance" alt="Sahayak AI Capabilities"/>
</p>

### Verified Implemented Capabilities (`Sahayak-AI/`)
| Module | Verified Implementation |
|---|---|
| 💬 **AI Assistant & Chat** | `chat_router.py` — Grounded multilingual chat (`English`, `Telugu`, `Hindi`) via `google-genai` (`gemini-3.5-flash-lite` + fallback chain) with persistent conversation history |
| 🖼️ **Image Vision Analysis** | `media_router.py` — Gemini Vision analysis for JPG/PNG/WEBP/GIF uploads with magic-byte validation and crop/document/general guidance |
| 📄 **Document Assistant (RAG)** | `media_router.py` + `rag.py` — PDF text extraction via PyMuPDF (`fitz`), summarization, and document Q&A |
| 🎙️ **Voice & Translation** | `chat_router.py` + Web Speech API — Voice Q&A (`/api/voice/assist`) and multilingual translation (`/api/translate`) |
| 🌾 **Live Agriculture Markets** | `agriculture_router.py` + `agmarknet_service.py` — Live Agmarknet 2.0 market catalog (`220+` AP markets), daily commodity prices, and cross-market comparison |
| 🏛️ **Schemes, Weather & Alerts** | `services_router.py` + `weather_service.py` — Government scheme discovery & eligibility checks, Open-Meteo weather, and emergency helplines |
| 🔐 **Auth & User Data** | `auth_router.py` + `user_data_router.py` — JWT Bearer auth, bcrypt password hashing, TOTP 2FA, Google Sign-In, saved answers, reminders, notifications, and support requests |

### Planned / Future Enhancements (Not Yet Implemented)
- WhatsApp AI Assistant & Phone IVR / Missed-Call AI access
- Dedicated native mobile application
- Expanded regional language voice packs

---

## 02. 🏢 Sahayak B2B — *Marketplace & Trade Management*

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Montserrat&weight=600&size=21&duration=2500&pause=900&color=7C3AED&center=true&vCenter=true&width=720&lines=6+Dedicated+Role-Based+B2B+Portals;Product+Catalogues%2C+RFQs+%26+Quotations;KAEN+Multi-Round+Negotiation+Engine;Fleet+Logistics%2C+Orders+%26+Gemini+Business+Copilot" alt="Sahayak B2B Capabilities"/>
</p>

### Verified Implemented Capabilities (`Sahayak-B2B/`)
| Module | Verified Implementation |
|---|---|
| 👥 **Multi-Portal RBAC** | 6 role-resolved portals: Retailer/Buyer, Wholesaler/Seller, Manufacturer, Worker, Logistics Partner, and Super Admin (`portalResolver.js` + RBAC middleware) |
| 🏢 **Organizations & Verification** | `org.routes.js` + `admin.routes.js` — Organization profiles, GSTIN/PAN verification, branches, worker invitations, and tamper-evident admin audit logs |
| 📦 **Seller Catalogue & Manufacturing** | `seller.routes.js` — SKU catalogue, MOQ & bulk pricing tiers, stock tracking, and production order stages |
| 📋 **Buyer Discovery, RFQs & Quotes** | `buyer.routes.js` + `rfq.routes.js` — Verified supplier discovery, saved suppliers, purchase requests, RFQ broadcasting, and quotation comparison |
| 🤝 **KAEN Negotiation & Partnerships** | `kaen.routes.js` + `partnership.routes.js` — Structured multi-round negotiation engine with concession floors, dual-party confirmation, and partnership workflows |
| 🚚 **Orders, Logistics & Workforce** | `order.routes.js` + `logistics.routes.js` + `worker.routes.js` — Order fulfillment, fleet vehicle & shipment tracking, proof-of-delivery notes, worker tasks, attendance, and leave requests |
| ✨ **AI Business Copilot & Messaging** | `ai.routes.js` + `chat.routes.js` — `@google/genai` role-aware copilot with retry/fallback/rate-limiting (`gemini-3.6-flash` → `3.5-flash` → `3.5-flash-lite`) + direct B2B messaging |
| 🔐 **Enterprise Security** | `auth.routes.js` — Argon2id password hashing, HttpOnly SHA-256 session cookies, Google OAuth 2.0, CSRF origin validation, Helmet headers, and Zod schema validation |

---

# 🛠️ Verified Technology Stack

Every entry below is verified directly against `package.json`, `requirements.txt`, `prisma/schema.prisma`, `render.yaml`, `netlify.toml`, and `vercel.json`.

| Layer | Sahayak AI (`Sahayak-AI/`) | Sahayak B2B (`Sahayak-B2B/`) |
|---|---|---|
| **Frontend** | React `18.3.1`, Vite `6.0.5`, React Router `7.18.5`, Tailwind CSS `4.0.0`, Framer Motion `11.15.0`, Lucide React | Vite `5.4.0`, Vanilla JavaScript (ES Modules), Custom SaaS CSS Design System |
| **Backend** | Python `3.12`, FastAPI `>=0.115.0`, Uvicorn `>=0.32.0`, Pydantic `>=2.9.0` | Node.js `20+` / `24`, Express `4.21.2`, Zod `3.24.1`, Multer `1.4.5` |
| **Database** | MongoDB Atlas (`pymongo[srv] >=4.10.0`) | PostgreSQL + Prisma `6.0.0` ORM (`backend/prisma/schema.prisma`) |
| **Authentication** | PyJWT `>=2.9.0`, bcrypt `>=4.2.0`, TOTP 2FA, `google-auth` | HttpOnly Sessions, Argon2id (`argon2 0.41.1`), `google-auth-library 9.15.1`, RBAC, CSRF Guard, Helmet |
| **AI & Document Engine** | `google-genai >=1.0.0` (Text & Vision), PyMuPDF (`pymupdf`) | `@google/genai ^1.0.0` (Role-aware Copilot) + KAEN Negotiation Engine |
| **External APIs** | Agmarknet 2.0, `data.gov.in`, Open-Meteo Weather | Google OAuth 2.0, Google Gemini API |
| **Hosting & Config** | Frontend: **Vercel** (`vercel.json`) · Backend: **Render** (`render.yaml`) | **Netlify** (`netlify.toml` + `@netlify/server` + `@netlify/database`) |

---

# 📂 Repository Structure

```text
SahayakEcoSystem/
├── Sahayak-AI/                          # Complete Sahayak AI platform (107 files)
│   ├── frontend/                        # React 18 + Vite 6 + Tailwind CSS v4 (Vercel)
│   ├── backend/                         # Python 3.12 + FastAPI + MongoDB + Gemini (Render)
│   ├── interviewer notes/               # Field research notes
│   ├── render.yaml                      # Render deployment specification
│   └── README.md                        # Sahayak AI documentation
│
├── Sahayak-B2B/                         # Complete Sahayak B2B platform (92 files)
│   ├── frontend/                        # Vite 5 + Vanilla JS ES Modules SPA
│   ├── backend/                         # Express 4 + Prisma 6 + PostgreSQL + KAEN + Gemini
│   ├── netlify/                         # Netlify server & database migrations
│   ├── netlify.toml                     # Netlify build & server configuration
│   ├── package.json                     # Workspace scripts (setup, dev, build:netlify)
│   └── README.md                        # Sahayak B2B documentation
│
├── Documentation/                       # Central Ecosystem Documentation (8 files)
│   ├── Architecture/                    # ECOSYSTEM-ARCHITECTURE.md
│   ├── API-Documentation/               # API-REFERENCE.md
│   ├── Database-Documentation/          # DATABASE-ARCHITECTURE.md
│   ├── Deployment/                      # DEPLOYMENT-ARCHITECTURE.md
│   ├── Integration-Documentation/       # INTEGRATION-AND-AUTH-ARCHITECTURE.md
│   └── Capstone-Reports/                # Capstone PDF reports & slides
│
├── Sahayak_Capstone_Improvements/       # Latest Improved Capstone Report (PDF)
├── Sahayak_Presentation/                # Sahayak Eco System Pitch Deck (PDF + PPTX)
├── README.md                            # Master ecosystem guide (this file)
└── .gitignore                           # Protects .env, node_modules, dist, .venv
```

### 📚 Key Documents & Presentations
- **Architecture Overview:** [`Documentation/Architecture/ECOSYSTEM-ARCHITECTURE.md`](./Documentation/Architecture/ECOSYSTEM-ARCHITECTURE.md)
- **API Reference:** [`Documentation/API-Documentation/API-REFERENCE.md`](./Documentation/API-Documentation/API-REFERENCE.md)
- **Database Architecture:** [`Documentation/Database-Documentation/DATABASE-ARCHITECTURE.md`](./Documentation/Database-Documentation/DATABASE-ARCHITECTURE.md)
- **Deployment Guide:** [`Documentation/Deployment/DEPLOYMENT-ARCHITECTURE.md`](./Documentation/Deployment/DEPLOYMENT-ARCHITECTURE.md)
- **Integration & Auth Architecture:** [`Documentation/Integration-Documentation/INTEGRATION-AND-AUTH-ARCHITECTURE.md`](./Documentation/Integration-Documentation/INTEGRATION-AND-AUTH-ARCHITECTURE.md)
- **Capstone Report (PDF):** [`Sahayak_Capstone_Improvements/Sahayak_AI_B2B_Improved_Capstone_Report.pdf`](./Sahayak_Capstone_Improvements/Sahayak_AI_B2B_Improved_Capstone_Report.pdf)
- **Ecosystem Presentation:** [`Sahayak_Presentation/Sahayak_Eco_System_PPT.pdf`](./Sahayak_Presentation/Sahayak_Eco_System_PPT.pdf) ([`.pptx` download](./Sahayak_Presentation/Sahayak_Eco_System_PPT.pptx))

---

# ⚙️ Getting Started (Run Independently)

### Prerequisites
- **Git**, **Node.js 20+ / 24**, **npm**, **Python 3.12**
- **MongoDB** (local or MongoDB Atlas) for `Sahayak-AI`
- **PostgreSQL** for `Sahayak-B2B`
- **Google Gemini API Key** (configured via `.env`, never committed)

### Clone the Repository
```bash
git clone https://github.com/jayasankartanguturi/SahayakEcoSystem.git
cd SahayakEcoSystem
```

### 1. Run Sahayak AI (`Sahayak-AI/`)
```bash
# Backend (FastAPI on http://localhost:8000)
cd Sahayak-AI/backend
cp .env.example .env   # Fill in GEMINI_API_KEY, MONGODB_URI, JWT_SECRET
python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# Frontend (Vite on http://localhost:5173) — in a new terminal
cd Sahayak-AI/frontend
cp .env.example .env
npm install
npm run dev
```

### 2. Run Sahayak B2B (`Sahayak-B2B/`)
```bash
cd Sahayak-B2B
cp backend/.env.example backend/.env   # Fill in DATABASE_URL, SESSION_SECRET, CSRF_SECRET, GEMINI_API_KEY
npm run setup                          # Installs backend + frontend dependencies & generates Prisma client
npm run db:migrate                     # Runs PostgreSQL Prisma migrations

# Start Backend (Express on http://localhost:4000)
npm run dev:backend

# Start Frontend (Vite on http://localhost:5173) — in a new terminal
npm run dev:frontend
```

---

# 🔗 Original Repositories & Live Deployments

| Platform | Original GitHub Repository | Live Deployment |
|---|---|---|
| **Sahayak AI** | [jayasankartanguturi/SAHAYAK-AI-CUSTOMER-WEBSITE](https://github.com/jayasankartanguturi/SAHAYAK-AI-CUSTOMER-WEBSITE) | [sahayak-ai-customer-website.vercel.app](https://sahayak-ai-customer-website.vercel.app/) (API on Render) |
| **Sahayak B2B** | [venkatavarshith999/SAHAYAK-B2B](https://github.com/venkatavarshith999/SAHAYAK-B2B) | [sahayak-b2b.netlify.app](https://sahayak-b2b.netlify.app/) |

---

# 🔐 Security Practices
- Environment templates are provided in [`Sahayak-AI/backend/.env.example`](./Sahayak-AI/backend/.env.example), [`Sahayak-AI/frontend/.env.example`](./Sahayak-AI/frontend/.env.example), and [`Sahayak-B2B/backend/.env.example`](./Sahayak-B2B/backend/.env.example). **Never commit real `.env` files or API keys.**
- Separate authentication, password hashing (`bcrypt` / `Argon2id`), rate limiting, input validation (`Pydantic` / `Zod`), and strict CORS policies are enforced in each platform independently.

---

# 👨‍💻 Project Team & Academic Details

| Detail | Information |
|---|---|
| **Institution** | SRM University-AP |
| **Programme** | B.Tech — Computer Science and Engineering (Product Engineering with AI) |
| **Project Type** | Academic Capstone Project |
| **Contributors** | **Jayasankar Tanguturi** (`Sahayak AI` & Master Ecosystem) · **Kundrapu Venkata Varshith** (`Sahayak B2B` & Ecosystem Co-Lead) |

---

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Montserrat&weight=700&size=24&duration=2500&pause=1000&color=2563EB&center=true&vCenter=true&width=850&height=65&lines=SAHAYAK+ECOSYSTEM;Sahayak+AI+%2B+Sahayak+B2B;Built+with+Verified+Engineering+for+People+and+Businesses." alt="Sahayak Ecosystem Closing Animation"/>
</p>

<p align="center">
  <strong>🤖 Sahayak AI + 🏢 Sahayak B2B = 🌐 Sahayak Ecosystem</strong>
</p>
