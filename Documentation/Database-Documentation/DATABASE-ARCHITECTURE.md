# Sahayak Eco System — Database Architecture

The Sahayak Eco System intentionally uses **two completely separate databases** matched to each platform's data model. The databases are **not** combined.

---

## 1. Sahayak AI — MongoDB Atlas (Document Database)

- **Driver:** `pymongo[srv]` + `certifi` TLS (`Sahayak-AI/backend/app/database.py`)
- **Database Name:** `sahayak_ai` (configurable via `MONGODB_DB_NAME`)
- **Resilience:** Automatic reconnection on transient failures (`ping_or_reconnect()`) and local development in-memory fallback when MongoDB is intentionally omitted outside production.

### Collections
| Collection | Purpose |
|---|---|
| `users` | Citizen accounts, hashed passwords (bcrypt), Google OAuth IDs, TOTP 2FA secrets, onboarding profession/location |
| `revoked_tokens` | Revoked JWT JTIs with expiration timestamps |
| `conversations` | Per-user chat thread metadata (title, profession, language, archived flag) |
| `messages` | Chronological user & assistant messages, RAG sources, response mode |
| `documents` | Uploaded PDF/TXT/MD/CSV metadata, summaries, and extracted text for RAG re-hydration |
| `saved_answers` | User-bookmarked AI guidance responses |
| `reminders` | Personal user reminders |
| `notifications` | User-scoped alerts and status updates |
| `support_requests` | Citizen help & escalation tickets |
| `feedback` | User feedback submissions |
| `user_preferences` | Language, profession, font size, and UI settings |
| `customer_requests` | Structured customer assistance requests |
| `agriculture_prices` | Persisted real Agmarknet mandi price records (deduplicated upsert by state/market/commodity/variety/date) |

---

## 2. Sahayak B2B — PostgreSQL + Prisma 6 ORM (Relational Database)

- **Schema File:** `Sahayak-B2B/backend/prisma/schema.prisma`
- **Migrations:** `Sahayak-B2B/backend/prisma/migrations/`
- **Enums (7):** `UserRole`, `AccountStatus`, `PortalType`, `BusinessType`, `WorkerRoleType`, `BranchType`, `InvitationStatus`

### Prisma Models (35 Total)
- **Identity & Access:** `User`, `OAuthAccount`, `UserSession`, `LoginHistory`, `PasswordResetToken`, `EmailVerificationToken`
- **Organization & Verification:** `Organization`, `Branch`, `OrganizationMembership`, `WorkerInvitation`, `BusinessProfile`, `BusinessVerification`, `VerificationDocument`
- **Catalogue & Procurement:** `Product`, `ProductionOrder`, `SavedSupplier`, `PurchaseRequest`, `PartnershipRequest`, `Rfq`, `Quotation`, `Order`
- **KAEN Negotiation:** `NegotiationSession`, `NegotiationRound`
- **Workforce & Logistics:** `WorkerTask`, `AttendanceRecord`, `LeaveRequest`, `Vehicle`, `Shipment`
- **AI & Messaging:** `Conversation`, `Message`, `AiUsage`, `BusinessConversation`, `BusinessMessage`, `Notification`
- **Governance:** `AdminAuditLog`

---

## 3. Why Two Databases?

- **Sahayak AI** handles flexible, heterogeneous multilingual conversations, variable RAG metadata, user preferences, and cached agricultural records — a natural fit for MongoDB's document model.
- **Sahayak B2B** enforces strict relational integrity across organizations, RBAC memberships, RFQs, quotations, multi-round KAEN negotiations, purchase orders, and audit logs — a natural fit for PostgreSQL with Prisma migrations.
