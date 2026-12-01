<div align="center">

# BAYINA | بَيّنة

### *Where Finance Meets Analytics*

**Institutional Financial Advisory, Enterprise Data Analytics & Executive Business Intelligence Platform**

[![Live Website](https://img.shields.io/badge/Live-bayina.org-104263?style=for-the-badge&logo=vercel&logoColor=white)](https://www.bayina.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

</div>

---

## Overview

**BAYINA (بَيّنة)** is the official web platform for a financial advisory, data analytics, and business intelligence firm operating across Egypt and the Middle East. The platform presents BAYINA's institutional capabilities, showcases real-world executive dashboard examples, and provides a guided multi-step consultation scoping flow for prospective clients.

Built as a modern, SEO-optimized Single Page Application (SPA) with **React 19**, **TypeScript**, **Tailwind CSS v4**, and **Vite 8**, the site focuses on clean executive aesthetics, fast performance, and responsive usability across desktop and mobile devices.

---

## Key Features

- **Executive Landing Experience (`/`)**
  - Hero showcase with dashboard preview and core value proposition bar.
  - **Interactive Dashboard Carousel (*Real Examples*)**: Switch between sample executive dashboards (*Overview*, *Profit & Loss*, *Balance Sheet*, and *Cash Flow*).
  - Core solutions overview and advisory technology stack showcase (Excel, Power Query, Power Pivot, Power BI, SQL, and Python).
- **Company Story & Philosophy (`/about`)**
  - Dedicated sections detailing BAYINA's mission, methodology (*What We Do*, *Why We Do It*), and unified business perspective (*One Business*).
- **Interactive Service Explorer (`/services` & `/services/:categoryId`)**
  - Deep-linkable catalog across 3 core pillars and **22 specialized capabilities**:
    - **Finance (`/services/finance`)** — Financial Statement Analysis, Management Reporting, FP&A, Cash Flow Intelligence, Profitability Analysis, and Financial Modeling.
    - **Data Analytics (`/services/analytics`)** — Sales, Customer, Inventory, Procurement, HR, Marketing, Operations, Expense, and Production Analytics.
    - **Business Intelligence (`/services/bi`)** — Executive & Department Intelligence, Live Business Dashboards, KPI Intelligence, Reporting Automation, Performance Intelligence, and Decision Support.
  - Structured engagement workflow overview.
- **6-Step Consultation & Project Scoping Wizard (`/request`)**
  - Guided multi-step intake flow: *About You → About Your Business → What Do You Need? → Your Data → Tell Us About Your Need → Preferred Outcome*.
  - Per-step client-side validation with real-time error clearing.
  - Zero-backend email delivery via FormSubmit AJAX endpoint, plus `localStorage` submission backup and a confirmation summary view.
- **Dynamic Route-Level SEO & Social Sharing**
  - Automatic synchronization of `<title>`, `<meta name="description">`, canonical `<link>`, and Open Graph tags per route via `RouteSeoSync`.
  - Pre-configured JSON-LD structured data (`Organization` & `WebSite`), `sitemap.xml`, `robots.txt`, and `site.webmanifest`.
- **Responsive Navigation & UX**
  - Smart auto-hiding sticky header on scroll, slide-out mobile navigation drawer, and automatic scroll-to-top on route changes.

---

## Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Core Framework** | React 19, TypeScript 6, React Compiler (`babel-plugin-react-compiler`) |
| **Build Tool** | Vite 8 (`@vitejs/plugin-react`, `@rolldown/plugin-babel`) |
| **Styling** | Tailwind CSS v4 (`@tailwindcss/vite`), Plus Jakarta Sans & Inter typography |
| **Routing** | React Router v7 (`react-router-dom`) |
| **Form Delivery** | Serverless AJAX submission via FormSubmit + `localStorage` persistence |
| **Linting & Quality** | ESLint 10, `typescript-eslint`, `eslint-plugin-react-hooks` |
| **Deployment** | Vercel (`vercel.json` SPA rewrites) & Netlify (`public/_redirects`) |

---

## Project Structure

```text
.
├── frontend/
│   ├── public/                 # Static assets, favicons, manifest, robots.txt, sitemap.xml, _redirects
│   ├── src/
│   │   ├── assets/             # Brand logos, dashboard previews, and SVG icons
│   │   ├── components/
│   │   │   ├── about/          # About page sections
│   │   │   ├── cta/            # Shared call-to-action banner
│   │   │   ├── examples/       # Interactive dashboard examples carousel
│   │   │   ├── hero/           # Landing hero, dashboard preview, features bar
│   │   │   ├── layout/         # Sticky header, mobile drawer, footer
│   │   │   ├── process/        # Process components
│   │   │   ├── request/        # 6-step service request wizard, stepper, validation & success card
│   │   │   ├── routing/        # RouteSeoSync, ScrollToTop, HashRedirect
│   │   │   ├── services/       # Deep-linkable services explorer & catalog data
│   │   │   ├── solutions/      # Core solutions section
│   │   │   ├── technology/     # Advisory tech stack showcase
│   │   │   └── ui/             # Reusable UI primitives
│   │   ├── pages/              # HomePage, AboutPage, ServicesPage, RequestPage
│   │   ├── types/              # Shared TypeScript interfaces
│   │   ├── App.tsx             # Router and application shell
│   │   └── main.tsx            # Application entry point
│   ├── index.html              # Base HTML with SEO, OG, Twitter Cards & JSON-LD
│   ├── package.json            # Dependencies and scripts
│   ├── vercel.json             # Vercel SPA routing configuration
│   └── vite.config.ts          # Vite, React Compiler & Tailwind v4 configuration
└── README.md
```

---

## Getting Started

### Prerequisites

- **Node.js** `v20+` (LTS recommended)
- **npm** `v10+`

### Installation & Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/Mahmoud3zb/--------BAYYINA.git
   cd --------BAYYINA/frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:5173`.

### Available Scripts

Run these commands from inside the `frontend/` directory:

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Vite development server with HMR |
| `npm run build` | Type-checks with `tsc -b` and builds the production bundle into `dist/` |
| `npm run preview` | Serves the production build locally for verification |
| `npm run lint` | Runs ESLint across the codebase |

---

## Deployment

The project is pre-configured for SPA deployment on **Vercel** or **Netlify**:

- **Root Directory:** `frontend`
- **Build Command:** `npm run build`
- **Output Directory:** `dist`

SPA fallback routing is already handled via `frontend/vercel.json` (Vercel) and `frontend/public/_redirects` (Netlify).

---

## Contact

- **Website:** [www.bayina.org](https://www.bayina.org)
- **Email:** [bayina.advisory@gmail.com](mailto:bayina.advisory@gmail.com)
- **LinkedIn:** [linkedin.com/company/bayina](https://www.linkedin.com/company/bayina/)

---

<div align="center">
  <sub>© BAYINA. All Rights Reserved.</sub>
</div>

