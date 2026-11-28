# 🏢 Sahayak B2B
### Marketplace & Trade Management Platform

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=600&size=26&duration=3000&pause=1000&color=2563EB&center=true&vCenter=true&width=750&lines=Connecting+Businesses+Through+Technology;Discover.+Connect.+Trade.+Grow.;A+Smarter+B2B+Marketplace;Simplifying+Business+Transactions" alt="Sahayak B2B Animated Heading"/>
</p>

<p align="center">
  <a href="https://github.com/venkatavarshith999/SAHAYAK-B2B">
    <img src="https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github" alt="GitHub Repository"/>
  </a>
  <a href="https://sahayak-ai-customer-website.vercel.app/">
    <img src="https://img.shields.io/badge/Related%20Platform-Sahayak%20AI-blue?style=for-the-badge" alt="Sahayak AI"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-B2B%20Marketplace-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/Focus-Business%20Trade-16A34A?style=flat-square"/>
  <img src="https://img.shields.io/badge/Platform-Web%20Application-orange?style=flat-square"/>
  <img src="https://img.shields.io/badge/Status-Active%20Development-purple?style=flat-square"/>
</p>

---

## 🚀 About Sahayak B2B

**Sahayak B2B** is a business-to-business marketplace and trade management platform designed to connect businesses, suppliers, manufacturers, wholesalers, distributors, retailers, farmers, artisans, and institutional buyers through a common digital platform.

The platform aims to simplify the way businesses discover suppliers, explore products, communicate with potential partners, request quotations, negotiate prices, and manage bulk purchasing requirements.

Traditional business transactions often depend on personal contacts, offline communication, and scattered information. Sahayak B2B aims to bring these activities into one organised digital marketplace.

Our goal is to make business connections easier, improve product discovery, and support smoother trade interactions between buyers and sellers.

### 🎯 Our Vision

To create a connected digital business ecosystem where businesses can discover reliable partners, exchange trade information, and grow through technology.

**Discover Businesses. Connect with Partners. Simplify Trade. Grow Together.**

## 🌐 Project Links

| Resource | Link |
|---|---|
| B2B GitHub Repository | https://github.com/venkatavarshith999/SAHAYAK-B2B |
| Related Sahayak AI Website | https://sahayak-ai-customer-website.vercel.app/ |

> **Note:** The Sahayak AI link above is the related customer-facing AI platform. It is not presented as the deployed Sahayak B2B website.

## 💼 Who Can Use Sahayak B2B?

Sahayak B2B is intended to support different types of businesses and commercial users.

| User Category | Purpose |
|---|---|
| Retailers | Discover products and connect with suppliers |
| Wholesalers | Reach retailers and manage bulk enquiries |
| Distributors | Connect with manufacturers and business buyers |
| Manufacturers | Showcase products and find business customers |
| Farmers | Connect with buyers and explore market opportunities |
| Artisans | Present products and reach potential business partners |
| Institutional Buyers | Find suppliers for large-scale purchasing |
| Suppliers | Showcase offerings and receive business enquiries |

## ✨ Key Features

### 1. Business Marketplace
- A common platform for business discovery.
- Connect buyers and sellers.
- Explore business opportunities.
- Discover products and services.
- Support different business categories.

### 2. Business Profiles
- Create business profiles.
- Present business information.
- Display business categories and offerings.
- Help potential partners understand business capabilities.
- Improve business visibility.

### 3. Product and Service Discovery
- Explore available products and services.
- Discover potential suppliers.
- Browse business offerings.
- Make product discovery easier.
- Support business-to-business purchasing requirements.

### 4. Buyer and Seller Connectivity
- Connect buyers with sellers.
- Discover potential business partners.
- Support business enquiries.
- Improve communication between businesses.
- Encourage long-term business relationships.

### 5. Bulk Orders and Quotations
- Support bulk purchasing requirements.
- Request product quotations.
- Share purchasing requirements.
- Compare supplier offers.
- Simplify business purchasing discussions.

### 6. Business Communication
- Support buyer-seller communication.
- Exchange business enquiries.
- Discuss product requirements.
- Coordinate potential transactions.
- Improve communication between business partners.

### 7. Trade Management
- Organise business enquiries.
- Support purchasing and selling workflows.
- Improve visibility into business interactions.
- Provide a foundation for more structured trade operations.

*Feature availability depends on the current implementation in the repository. Planned capabilities are described separately in the roadmap.*

## 🏗️ Platform Architecture

Sahayak B2B is organised around business users, marketplace functionality, backend services, and data management.

```text
                  SAHAYAK B2B
                       |
                       ▼
                USER INTERFACE
                       |
          ┌────────────┼────────────┐
          |            |            |
          ▼            ▼            ▼
        BUYERS       SELLERS    BUSINESSES
          |            |            |
          └────────────┼────────────┘
                       |
                       ▼
                  BACKEND API
                       |
          ┌────────────┼────────────┐
          |            |            |
          ▼            ▼            ▼
      USER MODULE  MARKETPLACE  TRADE MODULE
                       |
                       ▼
                    DATABASE
                       |
                       ▼
              BUSINESS DATA STORAGE
```

*This is a conceptual high-level architecture. Refer to the actual source code for the implemented modules, routes, and database structure.*

## 🧠 Technology Stack

Verified directly against `package.json`, `backend/package.json`, `frontend/package.json`, `backend/prisma/schema.prisma`, and `netlify.toml`:

| Category | Technology |
|---|---|
| Frontend | Vite 5 + Vanilla JavaScript (ES Modules) + Custom SaaS CSS Design System |
| Programming Language | JavaScript (ES Modules, Node.js 20+ / 24) |
| Backend | Express 4 (`backend/src/server.js`), Zod validation, Multer uploads, Helmet, CORS |
| Database | PostgreSQL + Prisma 6 ORM (`backend/prisma/schema.prisma`) |
| Authentication | HttpOnly SHA-256 Sessions, Argon2id password hashing, Google OAuth 2.0, CSRF Guard, RBAC |
| AI & Negotiation | Google Gemini (`@google/genai`) Role-Aware Business Copilot + KAEN Negotiation Engine |
| Deployment | Netlify (`netlify.toml`, `@netlify/server`, `@netlify/database`) — [sahayak-b2b.netlify.app](https://sahayak-b2b.netlify.app/) |
| Version Control | Git and GitHub |

## 🔄 Business Workflow

The intended marketplace workflow is:

```text
      BUSINESS REGISTRATION
                |
                ▼
       CREATE BUSINESS PROFILE
                |
                ▼
       EXPLORE MARKETPLACE
                |
                ▼
       DISCOVER PRODUCTS
                |
                ▼
       CONNECT WITH SUPPLIERS
                |
                ▼
       SEND BUSINESS ENQUIRY
                |
                ▼
       REQUEST QUOTATION
                |
                ▼
       NEGOTIATE REQUIREMENTS
                |
                ▼
       PROCEED WITH TRADE
```

## 📁 Project Structure

The following is an illustrative structure for organising a B2B marketplace application. Actual folders and filenames may differ from the current repository.

```text
SAHAYAK-B2B/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── pages/
│       ├── services/
│       ├── hooks/
│       ├── context/
│       └── App.jsx
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   ├── config/
│   └── server.js
│
├── package.json
├── .gitignore
└── README.md
```

## ⚙️ Getting Started

Follow these steps to run the project locally. The commands below are a general guide; use the actual package locations and scripts defined in the repository.

### Prerequisites

Install the following:

- Node.js
- npm
- Git
- Visual Studio Code (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/venkatavarshith999/SAHAYAK-B2B.git
```

### 2. Navigate to the Project

```bash
cd SAHAYAK-B2B
```

### 3. Install Dependencies

If the repository has separate frontend and backend applications, install dependencies in each directory:

```bash
cd frontend
npm install
```

```bash
cd ../backend
npm install
```

If the repository uses a different folder structure, follow its actual `package.json` files.

### 4. Configure Environment Variables

Create the required `.env` file in the relevant application directory.

Example placeholders:

```env
PORT=
DATABASE_URL=
MONGODB_URI=
JWT_SECRET=
API_BASE_URL=
```

Only configure variables that are required by the actual project. Never commit API keys, passwords, database credentials, or other secrets to GitHub.

### 5. Start the Application

Use the development scripts specified in the respective `package.json` files.

A common example is:

```bash
npm run dev
```

### 6. Build for Production

If a frontend production build script is available:

```bash
npm run build
```

## 🔐 Security and Reliability

Security and reliable business information handling are important for a B2B marketplace.

Recommended practices include:

- Secure user authentication.
- Role-based access control for business users.
- Input validation and error handling.
- Protected backend routes.
- Secure database access.
- Environment-based secret management.
- Safe handling of business information.
- Appropriate access controls for business enquiries and transactions.

## 🛣️ Future Roadmap

Sahayak B2B aims to improve its marketplace and trade management capabilities over time.

| Improvement | Objective |
|---|---|
| Verified Business Profiles | Improve trust between buyers and sellers |
| Advanced Product Search | Make product discovery easier |
| Smart Supplier Matching | Connect buyers with relevant suppliers |
| Quotation Management | Simplify quotation requests and responses |
| Negotiation Module | Support structured price discussions |
| Bulk Order Management | Improve bulk purchasing workflows |
| Business Messaging | Improve buyer-seller communication |
| Order Tracking | Provide better visibility into order progress |
| Reviews and Ratings | Help businesses evaluate potential partners |
| Analytics Dashboard | Provide useful business insights |
| Multilingual Interface | Make the platform more accessible |
| AI-Based Recommendations | Improve product and supplier discovery |

## 🎯 Project Objectives

1. Digitise business-to-business connections.
2. Make supplier and product discovery easier.
3. Connect buyers, sellers, manufacturers, and distributors.
4. Support bulk purchasing requirements.
5. Simplify business enquiries and quotation workflows.
6. Improve business communication.
7. Build a scalable digital marketplace for business growth.

## 🔗 Relationship with Sahayak AI

Sahayak B2B and Sahayak AI are separate platforms with different primary purposes.

| Platform | Primary Purpose |
|---|---|
| Sahayak AI | AI Assistance for Every Profession |
| Sahayak B2B | Marketplace & Trade Management |

Sahayak AI focuses on providing AI-powered assistance to users, while Sahayak B2B focuses on business discovery, buyer-seller connectivity, and trade-related activities.

Both projects contribute to the broader Sahayak ecosystem while maintaining separate applications and responsibilities.

**Sahayak AI Website:** https://sahayak-ai-customer-website.vercel.app/

## 🤝 Contributing

Contributions and suggestions are welcome.

To contribute:

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Test your implementation.
5. Submit a Pull Request with a clear description.

## 👨‍💻 Project Team

Add the current B2B project contributors and their responsibilities here.

## 🎓 Academic Information

**Programme:** B.Tech – Computer Science and Engineering  
**Specialisation:** Product Engineering with AI  
**Institution:** SRM University-AP

## 📜 License

Add the appropriate open-source license to this repository before specifying reuse and distribution permissions.

---

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=600&size=23&duration=3000&pause=1000&color=2563EB&center=true&vCenter=true&width=700&lines=Connecting+Businesses;Simplifying+Trade;Creating+Opportunities;Sahayak+B2B+%E2%80%94+Grow+Together" alt="Sahayak B2B Closing Animation"/>
</p>

<p align="center">
  **SAHAYAK B2B — Marketplace & Trade Management**
  <br/>
  Connecting businesses and creating opportunities through technology.
</p>
