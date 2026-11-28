# Sahayak Eco System — Deployment Architecture

Each platform retains its own independent hosting provider, build pipeline, and environment configuration.

---

## 1. Production Deployments

| Platform | Component | Provider | Production URL / Config |
|---|---|---|---|
| **Sahayak AI** | Frontend (React + Vite) | **Vercel** | https://sahayak-ai-customer-website.vercel.app (`Sahayak-AI/frontend/vercel.json`) |
| **Sahayak AI** | Backend (Python + FastAPI) | **Render** | https://sahayak-ai-customer-website.onrender.com (`Sahayak-AI/render.yaml`) |
| **Sahayak AI** | Database | **MongoDB Atlas** | `mongodb+srv://...` |
| **Sahayak B2B** | Frontend + Server (Vite + Express) | **Netlify** | https://sahayak-b2b.netlify.app (`Sahayak-B2B/netlify.toml`) |
| **Sahayak B2B** | Database | **PostgreSQL** | Managed PostgreSQL (`DATABASE_URL`) |

---

## 2. Sahayak AI Deployment Configuration

- **Render Backend (`Sahayak-AI/render.yaml`):**
  - Runtime: Python `3.12.7`
  - Root Directory: `backend` (or `Sahayak-AI/backend` if deploying from this master repo)
  - Build Command: `pip install -r requirements.txt`
  - Start Command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
  - Health Check Path: `/api/health`
- **Vercel Frontend (`Sahayak-AI/frontend/`):**
  - Build Command: `npm run build`
  - Output Directory: `dist`
  - SPA Rewrite: `vercel.json` rewrites `/(.*)` → `/index.html`

### Required Environment Variables (Sahayak AI — Never Commit Secrets)
- **Backend (Render):** `ENVIRONMENT=production`, `ALLOW_DEMO_MODE=false`, `TRUST_PROXY_HEADERS=true`, `MONGODB_URI`, `MONGODB_DB_NAME`, `GEMINI_API_KEY`, `GEMINI_MODEL=gemini-3.5-flash-lite`, `DATA_GOV_API_KEY`, `JWT_SECRET` (≥32 chars), `ADMIN_API_KEY` (≥24 chars), `INTER_SERVICE_SECRET` (≥32 chars), `GOOGLE_CLIENT_ID`, `CORS_ORIGINS`
- **Frontend (Vercel):** `VITE_API_BASE_URL=https://sahayak-ai-customer-website.onrender.com/api`, `VITE_GOOGLE_CLIENT_ID`

---

## 3. Sahayak B2B Deployment Configuration

- **Netlify (`Sahayak-B2B/netlify.toml`):**
  - Node Version: `24`
  - Build Command: `npm run build:netlify`
  - Publish Directory: `frontend/dist`
  - Server Entry: `netlify/server/`

### Required Environment Variables (Sahayak B2B — Never Commit Secrets)
- `DATABASE_URL` (PostgreSQL connection string)
- `NODE_ENV=production`, `PORT=4000`, `FRONTEND_ORIGIN`, `EXTRA_ALLOWED_ORIGINS`
- `SESSION_SECRET` (64-char hex), `CSRF_SECRET` (32-char hex), `SESSION_TTL_HOURS`
- `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`
- `GEMINI_API_KEY`, `GEMINI_MODEL`, `GEMINI_FALLBACK_MODELS`, `GEMINI_TIMEOUT_MS`, `GEMINI_MAX_RETRIES`, `GEMINI_RATE_LIMIT_PER_MIN`
