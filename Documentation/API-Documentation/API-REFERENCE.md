# Sahayak Eco System — API Architecture & Route Reference

Both platforms expose independent RESTful JSON APIs. No backend routes are merged across the two services.

---

## 1. Sahayak AI REST API (FastAPI — `Sahayak-AI/backend/`)

- **Base URL (Local):** `http://localhost:8000`
- **Base URL (Production):** `https://sahayak-ai-customer-website.onrender.com`
- **Auth Mechanism:** `Authorization: Bearer <JWT>` (with optional `X-Admin-Key` for admin diagnostics)

| Router Module | Endpoints | Purpose |
|---|---|---|
| **System** (`app/main.py`) | `GET /api/health` | Production health, MongoDB status, Gemini model & Agmarknet readiness |
| **Auth** (`auth_router.py`) | `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/google`, `GET /api/auth/me`, `POST /api/auth/logout`, `POST /api/auth/change-password`, `GET /api/auth/2fa/status`, `POST /api/auth/2fa/setup`, `POST /api/auth/2fa/enable`, `POST /api/auth/2fa/disable`, `POST /api/auth/2fa/verify`, `PUT /api/user/onboarding` | Registration, email/password & Google Sign-In, TOTP 2FA, onboarding profile |
| **Chat & AI** (`chat_router.py`) | `POST /api/chat`, `POST /api/voice/assist`, `POST /api/translate`, `POST/GET /api/conversations`, `GET/PATCH/DELETE /api/conversations/{conv_id}`, `POST /api/conversations/{conv_id}/messages` | Grounded multilingual AI chat, voice Q&A, translation, persistent conversations |
| **Image & Documents** (`media_router.py`) | `POST /api/image/analyze`, `POST /api/documents/upload`, `GET /api/documents`, `DELETE /api/documents/{doc_id}`, `POST /api/documents/{doc_id}/ask` | Gemini Vision image analysis (JPG/PNG/WEBP/GIF), PyMuPDF PDF extraction, RAG Q&A |
| **Agriculture Market** (`agriculture_router.py`) | `GET /api/agriculture/markets`, `GET /api/agriculture/commodities`, `GET /api/agriculture/prices`, `GET /api/agriculture/compare` | Live Agmarknet 2.0 catalog, daily mandi prices, cross-market comparison |
| **Public Services** (`services_router.py`) | `GET /api/schemes`, `POST /api/schemes/eligibility`, `GET /api/weather`, `GET /api/market-updates`, `GET /api/emergency/alerts`, `GET /api/sources` | Government schemes & eligibility, Open-Meteo weather, emergency helplines, RAG sources |
| **User Data** (`user_data_router.py`) | `/api/profile`, `/api/preferences`, `/api/saved-answers`, `/api/reminders`, `/api/notifications`, `/api/support-requests`, `/api/feedback`, `DELETE /api/account/data` | User-scoped saved answers, reminders, notifications, support tickets, data deletion |
| **Customer Requests** (`customer_requests_router.py`) | `GET/POST /api/customer-requests`, `POST /api/customer-requests/{id}/reply`, `POST /api/customer-requests/retry-sync` | Customer service request management & signed webhook sync support |
| **Admin** (`admin_router.py`) | `/api/admin/*` | Admin metrics and operational overview |

---

## 2. Sahayak B2B REST API (Express — `Sahayak-B2B/backend/`)

- **Base URL (Local):** `http://localhost:4000`
- **Deployment:** Netlify (`https://sahayak-b2b.netlify.app`)
- **Auth Mechanism:** `HttpOnly` session cookies (SHA-256 hashed session token in PostgreSQL) + CSRF origin checks + RBAC middleware

| Route Module (`backend/src/routes/`) | Prefix | Purpose |
|---|---|---|
| `auth.routes.js` | `/api/auth` | Email/password login & registration, Google OAuth 2.0 callback, session management, email verification, password reset |
| `org.routes.js` | `/api/org` | Organization profiles, branches, memberships, business verification documents |
| `buyer.routes.js` | `/api/buyer` | Retailer/buyer supplier discovery, saved suppliers, purchase requests |
| `seller.routes.js` | `/api/seller` | Wholesaler/seller product catalogue management, pricing, MOQs, production orders |
| `worker.routes.js` | `/api/worker` | Worker login, task management, attendance, leave requests |
| `logistics.routes.js` | `/api/logistics` | Fleet vehicles, shipment tracking, delivery assignments, proof of delivery |
| `rfq.routes.js` | `/api/rfqs` | Request for Quotation creation, supplier quotations, comparison |
| `order.routes.js` | `/api/orders` | Order confirmation, fulfillment lifecycle, order history |
| `kaen.routes.js` | `/api/kaen` | KAEN structured multi-round negotiation sessions and counteroffer rounds |
| `partnership.routes.js` | `/api/partnerships` | Business partnership requests and supplier agreements |
| `chat.routes.js` | `/api/chat` | Business-to-business direct messaging |
| `ai.routes.js` | `/api/ai` | Gemini-powered role-aware AI business copilot and usage tracking |
| `notification.routes.js` | `/api/notifications` | Platform alerts and workflow notifications |
| `admin.routes.js` | `/api/admin` | Super admin verification approvals, user moderation, tamper-evident audit logs |
