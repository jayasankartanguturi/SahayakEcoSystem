# 01 — Problem Statement and Solution

> **Project:** SAHAYAK ECOSYSTEM (`Sahayak AI` + `Sahayak B2B`)  
> **Institution:** SRM University-AP — B.Tech Computer Science and Engineering (Product Engineering with AI)  
> **Co-Founders:** Jayasankar Tanguturi (CTO) · Kundrapu Venkata Varshith (CEO)

---

## 1. Executive Summary

**Sahayak Ecosystem** addresses two distinct, high-impact real-world gaps through **two independent, production-deployed platforms** under one shared vision:

> *"Sahayak connects people with intelligent assistance and connects businesses with real opportunities."*

1. **Sahayak AI (`Sahayak-AI/`)** — *AI Assistance for Every Profession*: Helps citizens, farmers, fishermen, students, artisans, street vendors, and small business owners access grounded, multilingual information, document understanding, image analysis, and public services.
2. **Sahayak B2B (`Sahayak-B2B/`)** — *Marketplace & Trade Management*: Helps retailers, wholesalers, manufacturers, distributors, logistics partners, and workers discover verified trade partners, compare pricing and MOQs, request quotations, negotiate terms, and manage orders.

---

## 2. Problems Identified

### Problem Area 01 — Information Accessibility Gap (Addressed by Sahayak AI)

| Challenge | Real-World Impact | Who Is Affected |
|---|---|---|
| **Language Barriers** | Digital tools and official portals are predominantly English-first, locking out regional-language users. | Farmers, fishermen, artisans, street vendors, rural & semi-urban citizens |
| **Fragmented Information** | Reliable information (government schemes, mandi prices, weather, local services) is scattered across disconnected websites and apps. | Students, citizens, agriculture & small-business workers |
| **Lack of Profession-Specific Guidance** | Generic search results and chatbots rarely tailor guidance to a user's profession, local context, or daily workflow. | Everyday professionals across sectors |
| **Complex Schemes & Documents** | Understanding eligibility criteria for government schemes or interpreting dense PDF documents/notices is difficult without expert help. | Citizens, families, small business owners |
| **Limited Multimodal Access** | Many users struggle with text-only interfaces and need voice, image, or document-upload workflows. | Non-technical and mobile-first users |

### Problem Area 02 — Business Connectivity & Trade Friction (Addressed by Sahayak B2B)

| Challenge | Real-World Impact | Who Is Affected |
|---|---|---|
| **Supplier & Wholesaler Discovery** | Retailers and buyers struggle to find verified, reliable wholesalers, distributors, and manufacturers. | Retailers, institutional buyers, small businesses |
| **No Centralized Product Catalogue** | Product availability, SKU details, and stock levels are fragmented across phone calls, chats, and paper lists. | Buyers and sellers across trade tiers |
| **Price & MOQ Comparison Friction** | Comparing unit prices, bulk pricing tiers, and Minimum Order Quantities (MOQs) across multiple suppliers is slow and opaque. | Retailers, wholesalers, procurement teams |
| **Unstructured Negotiation** | Price and payment-term negotiations lack auditability, structured rounds, and clear confirmation records. | Buyers, wholesalers, manufacturers |
| **Disconnected Order & Logistics Tracking** | Managing partnerships, RFQs, orders, workforce tasks, and fleet deliveries across separate tools creates operational bottlenecks. | Distributors, logistics partners, business owners |

---

## 3. Proposed & Implemented Solutions

### Solution 01 — Sahayak AI (`Sahayak-AI/`)

A multilingual, multimodal AI assistance web platform deployed on **Vercel** (frontend) and **Render** (FastAPI backend) with **MongoDB Atlas** and **Google Gemini**:

- **Multilingual Conversational AI:** Grounded chat in English, Telugu, and Hindi with persistent conversation history and saved answers.
- **Multimodal Assistance:**
  - **Voice Assistant** (Web Speech API + `/api/voice/assist`)
  - **Image Vision Analysis** (Gemini Vision for JPG/PNG/WEBP/GIF uploads)
  - **Document Assistant (RAG)** (PyMuPDF PDF extraction, summarization, and Q&A)
- **Profession & Public Utility Services:**
  - Profession-specific guidance flows
  - Live **Agmarknet 2.0** mandi commodity prices & cross-market comparison
  - Government scheme discovery and eligibility guidance
  - **Open-Meteo** local weather updates and emergency helplines
- **Security & Account Controls:** JWT authentication, bcrypt password hashing, Google Sign-In, TOTP 2FA, reminders, and notifications.

### Solution 02 — Sahayak B2B (`Sahayak-B2B/`)

A structured B2B marketplace and trade management platform deployed on **Netlify** with **Node.js/Express**, **PostgreSQL + Prisma 6 ORM**, and **Google Gemini**:

- **6 Dedicated Role-Based Portals:** Retailer/Buyer, Wholesaler/Seller, Manufacturer, Worker, Logistics Partner, and Super Admin with strict RBAC and organization-level isolation.
- **Business Profiles & Verification:** Organization onboarding, GSTIN/PAN verification documents, multi-branch support, and tamper-evident admin audit logs.
- **Product Catalogue & Manufacturing:** SKU management, stock & low-stock alerts, MOQ & bulk pricing tiers, and production order tracking.
- **RFQs, Quotations & KAEN Negotiation Engine:** Broadcast RFQs, compare supplier quotations, and run structured multi-round negotiations with concession floors and dual-party confirmation.
- **Orders, Logistics & Workforce:** End-to-end order lifecycle, vehicle fleet & shipment tracking with proof-of-delivery notes, worker tasks, attendance, and leave requests.
- **Role-Aware AI Business Copilot:** `@google/genai` assistant tailored to each portal's role and organization context.

---

## 4. Implemented vs. Future Roadmap Distinction

| Status | Sahayak AI | Sahayak B2B |
|---|---|---|
| **Implemented & Deployed** | Web app (Vercel), FastAPI backend (Render), MongoDB Atlas, Gemini Text & Vision, PDF RAG, Agmarknet 2.0 prices, Schemes, Weather, Voice & Translation, JWT + 2FA + Google Sign-In | Web & Express server (Netlify), PostgreSQL + Prisma 6, 6 Role Portals, Product Catalogue, RFQs & Quotes, KAEN Negotiation Engine, Partnerships, Orders, Logistics, Workforce, Gemini Business Copilot, Argon2id + HttpOnly Sessions + Google OAuth |
| **Planned / Future Scope** | WhatsApp AI Assistant, Phone Call IVR / Missed-Call AI, native mobile app, expanded regional voice packs | Advanced supplier matching, analytics dashboards, payment gateway integration, optional signed API bridge with Sahayak AI |

---

## 5. Reference Documents

- **Full Capstone Report (PDF):** [`Sahayak_Capstone_Improvements/Sahayak_AI_B2B_Improved_Capstone_Report.pdf`](../Sahayak_Capstone_Improvements/Sahayak_AI_B2B_Improved_Capstone_Report.pdf)
- **Field Evidence & Interviews:** [`02_FIELD_EVIDENCE.md`](./02_FIELD_EVIDENCE.md)
- **Presentation Slides Summary:** [`03_PRESENTATION_SLIDES.md`](./03_PRESENTATION_SLIDES.md)
- **System Architecture:** [`04_SYSTEM_ARCHITECTURE.md`](./04_SYSTEM_ARCHITECTURE.md)
