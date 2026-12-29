# Bernardo Silva | Software Engineer Portfolio

[![Portfolio](https://img.shields.io/badge/Portfolio-Live-1399FF?style=for-the-badge&logo=githubpages&logoColor=white)](https://gestama04.github.io/CURRICULO-DIGITAL/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Bernardo%20Silva-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eng-bernardo-silva)
[![GitHub](https://img.shields.io/badge/GitHub-gestama04-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/gestama04)

> A responsive portfolio focused on full-stack software engineering, React / Next.js, React Native, TypeScript, and production delivery.

## Overview

I am a Software Engineer based in Portugal, focused on Full-Stack TypeScript, React / Next.js, and React Native. My work combines production web and mobile products, real-time and cloud-backed architectures, AI-assisted workflows, automated testing, and reliable deployments.

The portfolio presents:

- **Outlier**, a live bilingual daily & real-time multiplayer web game and PWA (Next.js, Fastify, Socket.IO, PostgreSQL, Redis, and 150 automated tests in CI)
- **VitaStreak**, a published Android application available on Google Play
- **MindGuess**, a tested TypeScript application with 75 automated tests
- **My Inventory**, a final-year mobile project awarded 17/20
- Three corporate websites built from scratch (HTML5/CSS3/Bootstrap prototypes delivered with custom HTML/CSS/JS embeds in Wix) and five multilingual production platforms operated across European projects (**OPEN STAGE**, **MedEduSynth**, **TwinRehab**, **PondiFarm**, and **Digital Twin Campus**)
- Production experience across React Native healthcare applications, Azure API integrations (HL7 FHIR R4), DNS/CNAME routing, TLS/SSL certificates, Apache, cPanel, and cache/CDN operations

## Featured Projects

### [Outlier](https://github.com/gestama04/outlier)

Live bilingual (PT/EN) daily and real-time multiplayer “beat the crowd” web game and installable PWA built as a TypeScript monorepo. Features Bayesian-smoothed rarity scoring, a 3-layer deterministic + AI validation pipeline with self-learning cache, Redis-backed Socket.IO rooms, and 5 Architecture Decision Records (ADRs).

**Stack:** Next.js 15, React 19, TypeScript, Tailwind CSS, Fastify 5, Socket.IO, PostgreSQL (Neon), Drizzle ORM, Redis (Upstash), Zod, Groq & Gemini APIs, Vitest, Playwright, Turborepo, GitHub Actions, Vercel, and Render.

- 148 Vitest unit/integration tests + 2 Playwright E2E suites running in GitHub Actions (PostgreSQL 17 & Redis 7)
- [Play Live](https://outlier-lac.vercel.app)
- [Source repository](https://github.com/gestama04/outlier)
- [Architecture ADRs](https://github.com/gestama04/outlier/tree/main/docs/adr)

### [VitaStreak](https://github.com/gestama04/VitaStreak)

Production Android application for supplement routine management, featuring secure authentication, flexible schedules, local notifications, bilingual localization, adherence tracking, AI-assisted label extraction, and a native home-screen widget.

**Stack:** React Native, Expo, TypeScript, Supabase, PostgreSQL, Edge Functions, Row Level Security, Google Gemini API, Cloudinary, EAS, and Google Play Console.

- [Google Play](https://play.google.com/store/apps/details?id=com.gestama.vitastreak&hl=en_US)
- [Source repository](https://github.com/gestama04/VitaStreak)

### [MindGuess](https://github.com/gestama04/MindGuess)

Modular React Native guessing game powered by a local deterministic probabilistic inference engine. It uses weighted probability updates, entropy, expected information gain, validated datasets, and reproducible seeded simulations.

**Stack:** React Native, Expo SDK 54, TypeScript, Node.js, Zod, and npm Workspaces.

- 75 automated tests
- 34/34 correct identifications across 34 validated candidates
- 55 structured questions and an average of 6.97 questions per simulation
- [Source repository](https://github.com/gestama04/MindGuess)

### [My Inventory](https://github.com/gestama04/My-Inventory)

Final-year mobile inventory application using Firebase and Google Gemini for image-assisted product identification and structured field extraction.

**Stack:** React Native, Expo, TypeScript, Firebase Authentication, Cloud Firestore, Cloud Functions, Google Gemini API, Cloudinary, QR codes, and PDF/Excel/JSON workflows.

- Final grade: **17/20**
- Over **99% field-level extraction accuracy** across recorded evaluation cases
- Technical foundation for VitaStreak's AI workflow
- [Source repository](https://github.com/gestama04/My-Inventory)

## Professional Experience

### Software Engineer | EUC Inovação Portugal
*Remote · November 2025 – Present*

- **Healthcare Mobile App (IRHIS — React Native & TypeScript):** Delivered Figma-aligned post-login UI and role-based Profile & Settings flows for Patients and Doctors in a distributed team (Git, Jira), implementing persistent dark mode, 2FA state fixes, cross-device safe-area layouts, and a 4-step patient onboarding wizard (token validation, consent, legal basis, password creation) with consistent backend error-code handling.
- **TwinRehab Lab ↔ Azure Integration (HL7 FHIR R4):** Advocated for and implemented a secure client-to-API ingestion workflow (deterministic JSON serialization, Web Crypto SHA-256 integrity hashing, and in-memory-only key handling) feeding an Azure Function + Azure SQL pipeline, successfully executing G1/G2 cohort ingestion (90/90 synthetic digital twins accepted on the first attempt, validated downstream as 180 error-free HL7 FHIR R4 artifacts).
- **Cloud Networking & Web Infrastructure:** Configured DNS/CNAME routing from custom domains to Azure API Management (`api.twinrehab.care`), generated and delivered `.pfx` TLS/SSL certificates to cover an Azure Managed Certificate outage, and enforced HTTPS/301, cache, and SEO directives via Apache `.htaccess` across Linux/cPanel hosts.
- **Multilingual Web Platforms & Frontend Engineering:** Built and maintained 3 corporate websites (prototyped in HTML5/CSS3/Bootstrap/JS and delivered with custom HTML/CSS/JS embeds in Wix) and operated 5 multilingual production web platforms (**OPEN STAGE**, **MedEduSynth**, **TwinRehab**, **PondiFarm**, **Digital Twin Campus**)—refactoring bloated Base64 assets, fixing mobile/dark-mode regressions and JavaScript state bugs, and verifying releases with SHA-256 checksums.
- **Forms, Analytics & Payment Integrations:** Implemented conditional PDF CV upload validation and dynamic character counters across 5 locales, integrated GDPR-compliant cookieless Umami funnel analytics with automatic UTM capture into Formspree Professional (bilingual autoresponses), configured Stripe sandbox checkout links, and authored technical feasibility and compliance roadmaps across 10+ web assets.

## Technical Focus

| Area | Technologies |
| --- | --- |
| Frontend & mobile | TypeScript, JavaScript, React, Next.js (App Router, PWA), React Native, Expo, Expo Router, Tailwind CSS, HTML5, CSS3, Bootstrap, responsive design, accessibility, Figma |
| Backend, real-time, data & AI | Node.js, Fastify, REST APIs, Socket.IO, PostgreSQL, Drizzle ORM, SQL, Redis, Supabase (RLS, Edge Functions), Firebase, Web Crypto API, HL7 FHIR R4, Zod, Groq & Google Gemini APIs, Cloudinary |
| Testing, tooling & delivery | Vitest, Playwright (E2E), Jest, Node.js Test Runner, GitHub Actions (CI/CD), Docker, pnpm/npm Workspaces, Turborepo, Vercel, Render, Neon, Upstash, EAS, Google Play Console |
| Cloud & web operations | Microsoft Azure (API Management, Functions), DNS/CNAME, HTTPS/SSL (`.pfx`), Apache/`.htaccess`, cPanel, Umami Analytics, Stripe, SEO, canonical metadata, `hreflang` |

## Certifications

- **Cisco Networking Academy:** Junior Cybersecurity Analyst; Network Technician Career Path (2025)
- **Recode & CDI Portugal:** Front-End Development — HTML, CSS, JS & Bootstrap; Web Servers — IIS, Apache & Nginx (2025)

## CV Download

- [Download CV (English, PDF)](assets/docs/CV_Bernardo_Silva_English.pdf)

## Portfolio Structure

```text
CURRICULO-DIGITAL/
├── index.html              # Homepage and project overview
├── experiencias.html       # Experience and project details
├── competencias.html       # Technical skills and evidence
├── formacao.html           # Education and certifications
├── contacto.html           # Contact form and contact details
├── css/                    # Page-specific and shared styles
├── js/                     # Navigation and interaction scripts
├── assets/
│   ├── docs/               # CVs and certificates
│   ├── images/             # Project and profile assets
│   └── favicon/            # Browser icons and manifest
├── sitemap.xml
└── README.md
```

## Features

- Responsive cinematic interface with light and dark themes
- Accessible navigation, focus states, and readability controls
- Project archive and featured-project evidence
- Direct links to published work, repositories, and CVs
- Formspree contact form with validation and spam protection
- SEO, Open Graph metadata, JSON-LD, and XML sitemap
- GitHub Pages deployment with no build step

## Run Locally

No package installation or build process is required.

```bash
git clone [https://github.com/gestama04/CURRICULO-DIGITAL.git](https://github.com/gestama04/CURRICULO-DIGITAL.git)
cd CURRICULO-DIGITAL
```

Open `index.html` directly in a browser, or use the Visual Studio Code Live Server extension.

## Deployment

The site is deployed to GitHub Pages from the repository's main branch.

**Live website:** [gestama04.github.io/CURRICULO-DIGITAL](https://gestama04.github.io/CURRICULO-DIGITAL/)

## Contact

- **Email:** [benigestama@gmail.com](mailto:benigestama@gmail.com)
- **LinkedIn:** [linkedin.com/in/eng-bernardo-silva](https://www.linkedin.com/in/eng-bernardo-silva)
- **GitHub:** [github.com/gestama04](https://github.com/gestama04)
- **Live Demo (Outlier):** [outlier-lac.vercel.app](https://outlier-lac.vercel.app)

---

**Bernardo Silva** · Software Engineer · Full-Stack · TypeScript · React / Next.js · React Native
