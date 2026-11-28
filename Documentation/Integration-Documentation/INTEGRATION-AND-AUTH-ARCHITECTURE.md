# Sahayak Eco System — Authentication & Integration Architecture

## 1. Authentication Architecture (Independent per Platform)

| Security Aspect | Sahayak AI (`Sahayak-AI/`) | Sahayak B2B (`Sahayak-B2B/`) |
|---|---|---|
| **Password Hashing** | `bcrypt` | `argon2` (Argon2id) |
| **Session / Token** | Stateless JWT (`HS256`, `PyJWT`) + MongoDB `revoked_tokens` blacklist | Server-side PostgreSQL `UserSession` with SHA-256 hashed tokens in `HttpOnly` cookies |
| **Google Sign-In** | Google Identity Services ID token verification (`google-auth`) | Google OAuth 2.0 authorization code flow (`google-auth-library`) |
| **Multi-Factor Auth** | TOTP 2FA (`app/totp.py`) | Organization verification + RBAC + login history audit |
| **Access Control** | User-scoped resource isolation + `X-Admin-Key` | Multi-portal RBAC (`Retailer`, `Seller`, `Manufacturer`, `Worker`, `Logistics`, `Super Admin`) + organization isolation |
| **Transport & Abuse Controls** | CORS allowlist, per-IP sliding-window rate limiting, security headers | Helmet, CORS + CSRF origin protection, `express-rate-limit`, Zod schema validation |

---

## 2. Current Implementation Status vs. Future Ecosystem Integration

> **Honest Status Separation:** In accordance with capstone engineering standards, implemented functionality is clearly separated from planned future integrations.

### Currently Implemented & Verified
- **Sahayak AI (Independent Production App):**
  - Multilingual AI chat (`English`, `Telugu`, `Hindi`), Voice Assistant, Image Vision Analysis (Gemini), Document Upload & PyMuPDF RAG Q&A, Language & Translation, Agriculture Market (Agmarknet), Weather Updates, Government Schemes & Eligibility, JWT + Google Sign-In + TOTP 2FA, and Customer Requests UI/API.
  - Includes an **outbound webhook sync module** (`Sahayak-AI/backend/app/routers/customer_requests_router.py` with `INTER_SERVICE_SECRET` HMAC signing and `B2B_API_BASE_URL` config) designed to forward customer requests when a matching B2B receiver endpoint is configured.
- **Sahayak B2B (Independent Production App):**
  - Five dedicated role portals, organization onboarding & verification, product catalogues, RFQs, quotations, KAEN multi-round negotiation engine, order management, logistics fleet/shipment tracking, workforce management, Gemini AI business copilot, and Super Admin audit console.

### Planned / Future Ecosystem Integrations (Not Yet Live End-to-End)
1. **Unified Ecosystem SSO (Single Sign-On):** Shared OpenID Connect / OAuth identity bridge allowing a user authenticated in Sahayak AI to seamlessly access Sahayak B2B without re-registering.
2. **Contextual AI-to-Business Referral & Search Transfer:** Passing opt-in, consented product/supplier intent from a Sahayak AI chat answer directly into Sahayak B2B supplier discovery (pre-filling category, budget, and location).
3. **Bi-Directional Customer Request ↔ B2B RFQ Sync:** Completing and verifying live production webhook receivers between Sahayak AI `customer_requests` and Sahayak B2B `PurchaseRequest`/`Rfq` tables with signed HMAC-SHA256 verification and idempotency keys.
4. **WhatsApp Business API & Telephony IVR Channels:** Extending Sahayak AI's FastAPI pipeline to WhatsApp messaging and basic-phone IVR calls for low-connectivity users.
5. **Unified Ecosystem Analytics Dashboard:** Aggregated, privacy-preserving telemetry across both platforms for NGOs, administrators, and marketplace operations.
