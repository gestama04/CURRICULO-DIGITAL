# Bernardo Silva | Software Engineer Portfolio

[![Portfolio](https://img.shields.io/badge/Portfolio-Live-1399FF?style=for-the-badge&logo=githubpages&logoColor=white)](https://gestama04.github.io/CURRICULO-DIGITAL/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Bernardo%20Silva-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eng-bernardo-silva)
[![GitHub](https://img.shields.io/badge/GitHub-gestama04-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/gestama04)

> A responsive portfolio focused on software engineering, React Native, TypeScript, frontend development, and production delivery.

## Overview

I am a Software Engineer based in Portugal, focused on React Native, TypeScript, and modern frontend development. My work combines mobile products, responsive web interfaces, authenticated backend workflows, AI-assisted features, testing, and production infrastructure.

The portfolio presents:

- Corporate websites built from scratch (HTML5/CSS3/Bootstrap prototypes delivered with custom HTML/CSS in Wix)
- Five multilingual HTML/CSS/JS production platforms operated across European projects (including OPEN STAGE, MedEduSynth, TwinRehab, PondiFarm, and Digital Twin Campus)
- VitaStreak, a published Android application available on Google Play
- MindGuess, a tested TypeScript application with 75 automated tests
- My Inventory, a final-year project awarded 17/20
- Professional experience with deployments, DNS, HTTPS/SSL, Apache, cPanel, and cache/CDN operations

## Featured Projects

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
- **Cloud Networking, Security & Governance:** Configured DNS/CNAME routing from custom domains to Azure API Management (`api.twinrehab.care`), generated and delivered `.pfx` TLS/SSL certificates to cover an Azure Managed Certificate outage, enforced HTTPS/301 and cache/SEO rules via Apache `.htaccess` across Linux/cPanel hosts, and audited/managed access governance for the company's GitHub organization.
- **Multilingual Web Platforms & Frontend Engineering:** Built and maintained 3 corporate websites (prototyped in HTML5/CSS3/Bootstrap/JS and delivered with custom HTML/CSS/JS embeds in Wix) and operated 5 multilingual production web platforms (**OPEN STAGE**, **MedEduSynth**, **TwinRehab**, **PondiFarm**, **Digital Twin Campus**)—refactoring bloated Base64 assets, fixing mobile/dark-mode regressions and JavaScript state bugs, and verifying releases with SHA-256 checksums.
- **Forms, Analytics & Payment Integrations:** Implemented conditional PDF CV upload validation and dynamic character counters across 5 locales, integrated GDPR-compliant cookieless Umami funnel analytics with automatic UTM capture into Formspree Professional (bilingual autoresponses), configured Stripe sandbox checkout links, and authored technical feasibility and compliance roadmaps across 10+ web assets.

## Technical Focus

| Area | Technologies |
| --- | --- |
| Mobile & frontend | React Native, Expo, Expo Router, React, TypeScript, JavaScript, HTML5, CSS3, Bootstrap, responsive design, accessibility, Figma |
| Backend, data & AI integrations | Node.js, REST APIs, Supabase, PostgreSQL, SQL, Row Level Security, Edge Functions, Firebase, Cloud Firestore, Cloud Functions, Google Gemini API, structured outputs, Zod, Cloudinary |
| Testing, tooling & delivery | Automated Testing, Jest, Node.js Test Runner, npm Workspaces, Git, GitHub, Docker, CI/CD fundamentals, EAS, Google Play Console, Linux/Ubuntu |
| Web operations | SEO, canonical metadata, hreflang, DNS, HTTPS/SSL, Apache, cPanel, hosting, deployments |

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
git clone https://github.com/gestama04/CURRICULO-DIGITAL.git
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

---

**Bernardo Silva** · Software Engineer · React Native · TypeScript · Frontend
