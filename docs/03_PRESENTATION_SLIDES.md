# 03 — Presentation Slides Overview

> **Deck Files in Repository:**
> - **Inline PDF Preview:** [`Sahayak_Presentation/Sahayak_Eco_System_PPT.pdf`](../Sahayak_Presentation/Sahayak_Eco_System_PPT.pdf) (8 slides)
> - **PowerPoint Source (`.pptx`):** [`Sahayak_Presentation/Sahayak_Eco_System_PPT.pptx`](../Sahayak_Presentation/Sahayak_Eco_System_PPT.pptx)

This document provides a structured slide-by-slide summary of the official 8-slide **Sahayak Ecosystem** Capstone Presentation Deck.

---

## Slide-by-Slide Breakdown

### Slide 01 — Project Introduction: SAHAYAK AI & Sahayak Business
- **Title:** *Universal AI Assistant & Business Marketplace*
- **Vision:** Making intelligent assistance and business connections accessible to everyone.
- **Two Pillars:**
  1. **Sahayak AI** — Universal AI Assistant (Multilingual AI · Voice | Image | Documents)
  2. **Sahayak Business (Sahayak B2B)** — Business and Trade Marketplace (Supplier Discovery)
- **Institution & Department:** SRM University-AP · Computer Science and Engineering
- **Team:** Jayasankar Tanguturi (CTO) · Varshith Kundrapu (CEO)

---

### Slide 02 — The Problem: Problems We Identified
Highlights the two core real-world gaps:
1. **Information Accessibility:** Language barriers, scattered reliable information, lack of profession-specific assistance, complex government schemes/eligibility, and limited convenient AI services.
2. **Business Connectivity:** Difficulty finding reliable suppliers and wholesalers, lack of centralized product catalogues, friction comparing prices and MOQs, negotiation challenges, and limited buyer-seller connectivity.

---

### Slide 03 — Validation: Field Research and Validation
- **People Interviewed:** Students & faculty, local retailers & shop owners, wholesalers & suppliers, farmers & general public.
- **Locations:** SRM University-AP, Vijayawada, Guntur, and nearby local markets/communities.
- **Questions Asked (Q1–Q6):** Information reliability, regional-language AI preference, voice/image/document utility, government scheme & mandi price discovery, supplier reliability, and price/MOQ comparison.
- **Full Field Evidence:** See [`02_FIELD_EVIDENCE.md`](./02_FIELD_EVIDENCE.md).

---

### Slide 04 — Sahayak AI Solution: Universal AI Assistant
- **Tagline:** *One Platform. Multiple Assistance Services. Accessible Everywhere.*
- **Core Modules Presented:**
  - Multilingual AI Assistance (regional languages)
  - Text, Voice, Image, and Document Assistance
  - Profession-Based Assistance
  - Government Schemes & Eligibility
  - Agriculture Information (mandi prices & updates) & Weather Information
  - Saved Answers & Conversation History

---

### Slide 05 — Sahayak Business Solution: Business & Trade Marketplace
Structured around a 5-stage B2B trade lifecycle:
1. **01 DISCOVER:** Retailer Discovery & Wholesaler Discovery
2. **02 SOURCE:** Supplier Discovery & Product Catalogue
3. **03 COMPARE:** MOQ Comparison & Price Comparison
4. **04 CONNECT:** Buyer-Seller Connectivity & Negotiation
5. **05 TRANSACT:** Order Management & B2C Discovery

---

### Slide 06 — Technical Architecture
Presents the layered system architecture:
- **Frontend Layer:** React + Vite (`Sahayak-AI`) and Vite + ES Modules (`Sahayak-B2B`)
- **Backend Layer:** Python/FastAPI (`Sahayak-AI`) and Node.js/Express (`Sahayak-B2B`)
- **Data & AI Integration Layer:** Google Gemini API, MongoDB Atlas (`Sahayak-AI`), PostgreSQL + Prisma (`Sahayak-B2B`), Agmarknet API, JWT/Google Sign-In & HttpOnly Sessions/Google OAuth
- **Deployment:** Vercel + Render (`Sahayak-AI`) and Netlify (`Sahayak-B2B`)
- **Detailed Verified Architecture:** See [`04_SYSTEM_ARCHITECTURE.md`](./04_SYSTEM_ARCHITECTURE.md).

---

### Slide 07 — Progress: Implementation and Testing
- **Implemented:** Customer website, user authentication, Google Gemini AI integration, MongoDB Atlas connectivity, external agricultural data services (Agmarknet), AI conversation & document features, and production deployment.
- **Testing Conducted:** Frontend functionality, backend API, database connectivity, authentication, AI response, and deployment/integration verification.
- **Known Limitations & Future Improvements:** Expand voice & document workflows, implement planned WhatsApp & Phone Call IVR integrations, broaden external APIs, and refine AI response accuracy.

---

### Slide 08 — Team Contribution and Future Roadmap
- **Jayasankar Tanguturi (CTO — Technical Leadership):** System architecture, frontend & backend development, AI & API integration, database connectivity, authentication, and deployment.
- **Varshith Kundrapu (CEO — Business & Product Leadership):** Business strategy, product vision, business model & marketplace planning, product requirements, and project management.
- **6-Step Future Roadmap:**
  1. Complete all planned AI assistant features
  2. Expand multilingual capabilities
  3. Implement WhatsApp AI integration
  4. Implement Phone Call IVR integration
  5. Complete Sahayak Business expansion
  6. Integrate both platforms via secure ecosystem APIs
