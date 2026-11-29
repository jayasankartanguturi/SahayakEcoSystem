# 02 — Field Evidence & User Validation

> **Purpose:** Documents the real-world field interviews, target stakeholder groups, survey questions, user feedback, and photographic field notes collected to validate both **Sahayak AI** and **Sahayak B2B**.

---

## 1. Field Study Scope

To validate real-world pain points before and during development, the Sahayak team conducted in-person interviews across academic, commercial, and agricultural communities in Andhra Pradesh.

| Parameter | Details |
|---|---|
| **Locations Covered** | SRM University-AP, Vijayawada, Guntur, and nearby local markets & communities |
| **Stakeholder Groups Interviewed** | • Students and university faculty<br>• Local retailers and shop owners<br>• Wholesalers and product suppliers<br>• Farmers and members of the general public |
| **Validation Goal** | Confirm whether language barriers, fragmented public information, and B2B supplier/MOQ discovery friction are genuine daily blockers |

---

## 2. Core Interview Questions Asked

1. **Q1 (Information Reliability):** *Do you face difficulties finding reliable information online?*
2. **Q2 (Regional Language AI):** *Would you prefer an AI assistant that communicates in your regional language?*
3. **Q3 (Multimodal Input):** *Would voice, image, and document-based assistance be useful in your daily work?*
4. **Q4 (Public & Agri Data):** *How do you currently find government schemes and agricultural market prices?*
5. **Q5 (Supplier Discovery):** *How difficult is it to find reliable wholesalers and suppliers?*
6. **Q6 (Price & MOQ Comparison):** *Would product price and Minimum Order Quantity (MOQ) comparison help your business?*

---

## 3. Key Findings & Validated User Insights

### Insights Driving Sahayak AI
- **Regional-language preference:** Users strongly preferred receiving explanations and guidance in their own regional languages (such as Telugu and Hindi) rather than navigating English-only portals.
- **Multimodal convenience:** Non-technical users and busy shopkeepers/farmers valued speaking (voice), uploading a photo (image analysis), or uploading a PDF notice (document assistant) over typing long queries.
- **Centralized public information:** Respondents relied on word-of-mouth or multiple fragmented websites for government schemes and daily mandi/commodity prices, confirming demand for integrated **Government Schemes**, **Agmarknet 2.0**, and **Weather** modules.

### Insights Driving Sahayak B2B
- **Supplier trust & verification:** Retailers and small shop owners reported difficulty identifying trustworthy wholesalers and manufacturers without personal referrals.
- **MOQ & bulk pricing transparency:** Buyers emphasized the need to compare unit prices, bulk pricing tiers, and Minimum Order Quantities (MOQs) side by side before committing.
- **Structured negotiation & order flow:** Both buyers and suppliers wanted a clearer workflow for RFQs, quotations, negotiation rounds, and delivery tracking—directly motivating the **RFQ**, **Quotation**, **KAEN Negotiation Engine**, and **Logistics** modules in `Sahayak-B2B`.

---

## 4. Field Interview Artifacts & Photographic Notes

Scanned/photographed handwritten interviewer notes from field sessions are archived directly in the repository:

| Artifact | Location in Repository | Preview |
|---|---|---|
| **Interviewer Notes — Person 1** | [`Sahayak-AI/interviewer notes/person 1.jpg`](../Sahayak-AI/interviewer%20notes/person%201.jpg) | Field interview notes & responses (Session 1) |
| **Interviewer Notes — Person 2** | [`Sahayak-AI/interviewer notes/person 2.jpg`](../Sahayak-AI/interviewer%20notes/person%202.jpg) | Field interview notes & responses (Session 2) |

<p align="center">
  <img src="../Sahayak-AI/interviewer%20notes/person%201.jpg" alt="Field Interview Notes - Person 1" width="46%" />
  &nbsp;
  <img src="../Sahayak-AI/interviewer%20notes/person%202.jpg" alt="Field Interview Notes - Person 2" width="46%" />
</p>

---

## 5. How Field Evidence Shaped Product Architecture

| Validated User Need | Resulting Implemented Feature | Platform |
|---|---|---|
| Regional language accessibility | English, Telugu & Hindi UI + Gemini multilingual chat & translation | `Sahayak-AI` |
| Voice, photo & PDF help | Web Speech Voice Assistant, Gemini Vision Image Analysis, PyMuPDF Document RAG | `Sahayak-AI` |
| Reliable mandi & scheme data | Live Agmarknet 2.0 prices, Government Schemes & Eligibility, Open-Meteo Weather | `Sahayak-AI` |
| Trusted supplier discovery | Verified Organization Profiles, GSTIN/PAN verification & Admin Approval Portal | `Sahayak-B2B` |
| Transparent pricing & MOQs | Seller Product Catalogue with MOQ & bulk tiers + RFQ/Quotation comparison | `Sahayak-B2B` |
| Fair, structured negotiation | KAEN Multi-Round Negotiation Engine with dual-party confirmation | `Sahayak-B2B` |
