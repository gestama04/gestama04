# Hi, I'm Bernardo Silva 👋

## Software Engineer | Full-Stack, React / Next.js, React Native & TypeScript

Based in Lamego, Portugal 🇵🇹

I build production-ready web and mobile applications with TypeScript, React, Next.js, React Native, Node.js, PostgreSQL, Redis, AI-assisted workflows, automated testing, and reliable CI/CD pipelines.

I currently work as a **Software Engineer at EUC Inovação Portugal**, contributing to React Native healthcare software, engineering secure REST API integrations, and operating multilingual production web platforms.

---

## Current Work

### Software Engineer | EUC Inovação Portugal
*Remote · November 2025 – Present*

- **Healthcare Mobile App (IRHIS — React Native & TypeScript):** Delivered Figma-aligned post-login UI and role-based Profile & Settings flows for Patients and Doctors in a distributed team (Git, Jira), implementing persistent dark mode, 2FA state fixes, cross-device safe-area layouts, and a 4-step patient onboarding wizard (token validation, consent, legal basis, password creation) with consistent backend error-code handling.
- **TwinRehab Lab ↔ Azure Integration (HL7 FHIR R4):** Advocated for and implemented a secure client-to-API ingestion workflow (deterministic JSON serialization, Web Crypto SHA-256 integrity hashing, and in-memory-only key handling) feeding an Azure Function + Azure SQL pipeline, successfully executing G1/G2 cohort ingestion (90/90 synthetic digital twins accepted on the first attempt, validated downstream as 180 error-free HL7 FHIR R4 artifacts).
- **Cloud Networking, Security & Governance:** Configured DNS/CNAME routing from custom domains to Azure API Management (`api.twinrehab.care`), generated and delivered `.pfx` TLS/SSL certificates to cover an Azure Managed Certificate outage, enforced HTTPS/301 and cache/SEO rules via Apache `.htaccess` across Linux/cPanel hosts, and audited/managed access governance for the company's GitHub organization.
- **Multilingual Web Platforms & Frontend Engineering:** Built and maintained 3 corporate websites (prototyped in HTML5/CSS3/Bootstrap/JS and delivered with custom HTML/CSS/JS embeds in Wix) and operated 5 multilingual production web platforms (**OPEN STAGE**, **MedEduSynth**, **TwinRehab**, **PondiFarm**, **Digital Twin Campus**)—refactoring bloated Base64 assets, fixing mobile/dark-mode regressions and JavaScript state bugs, and verifying releases with SHA-256 checksums.
- **Forms, Analytics & Payment Integrations:** Implemented conditional PDF CV upload validation and dynamic character counters across 5 locales, integrated GDPR-compliant cookieless Umami funnel analytics with automatic UTM capture into Formspree Professional (bilingual autoresponses), configured Stripe sandbox checkout links, and authored technical feasibility and compliance roadmaps across 10+ web assets.

---

## Featured Projects

### 🎯 Outlier

A bilingual (PT/EN) daily and real-time multiplayer “beat the crowd” web game and installable PWA built as a TypeScript monorepo.

Outlier combines a deterministic matching engine, Bayesian-smoothed rarity scoring, Socket.IO live rooms backed by Redis, and a multi-provider AI fallback judge with a self-learning PostgreSQL cache.

**Tech Stack:** Next.js 15, React 19, TypeScript, Tailwind CSS, Fastify 5, Socket.IO, PostgreSQL (Neon), Drizzle ORM, Redis (Upstash), Zod, Groq & Gemini APIs, Vitest, Playwright, Turborepo, pnpm, GitHub Actions, Vercel, and Render.

- 148 Vitest unit/integration tests + 2 deterministic Playwright E2E suites running in GitHub Actions with PostgreSQL 17 and Redis 7 containers
- 3-layer hybrid validation pipeline (0 ms deterministic catalog + fuzzy matching, PostgreSQL/Redis cache, and Groq/Gemini structured JSON fallback)
- Server-authoritative real-time multiplayer rooms with reconnection, collision (`CLASH`) detection, and 60+ synchronized bilingual themes
- Documented through 5 Architecture Decision Records (ADRs)

[Play Live](https://outlier-lac.vercel.app) · [View repository](https://github.com/gestama04/outlier) · [Architecture ADRs](https://github.com/gestama04/outlier/tree/main/docs/adr)

---

### 💊 VitaStreak

A published Android application for supplement routine management.

VitaStreak includes secure authentication, flexible schedules, local notifications, bilingual localization, adherence tracking, AI-assisted label extraction, and a native Android home-screen widget.

**Tech Stack:** React Native, Expo, TypeScript, Supabase, PostgreSQL, Edge Functions, Row Level Security, Google Gemini API, Cloudinary, EAS, and Google Play Console.

- Reduced manual field entry by over 75% across recorded test cases
- Authenticated Gemini workflows with server-side API protection
- Released and maintained through EAS builds and Google Play Console

[View on Google Play](https://play.google.com/store/apps/details?id=com.gestama.vitastreak&hl=en_US) · [View repository](https://github.com/gestama04/VitaStreak)

---

### 🧠 MindGuess

A modular React Native guessing game powered by a local deterministic probabilistic inference engine.

The engine uses weighted probability updates, entropy, expected information gain, validated datasets, and reproducible seeded simulations to select useful questions dynamically.

**Tech Stack:** React Native, Expo SDK 54, TypeScript, Node.js, Zod, and npm Workspaces.

- 75 automated tests
- 34/34 correct identifications across 34 validated candidates
- 55 structured questions and an average of 6.97 questions per simulation
- Runtime validation with Zod, reproducible simulations, and development diagnostics

**Status:** Active development

[View repository](https://github.com/gestama04/MindGuess)

---

### 📦 My Inventory

A final-year mobile inventory application using AI-assisted product identification and structured field extraction.

**Tech Stack:** React Native, Expo, TypeScript, Firebase Authentication, Cloud Firestore, Cloud Functions, Google Gemini API, Cloudinary, QR codes, and PDF/Excel/JSON workflows.

- Final grade: **17/20**
- Over **99% field-level extraction accuracy** across recorded evaluation cases
- Technical foundation for VitaStreak's AI workflow

[View repository](https://github.com/gestama04/My-Inventory)

---

## Technical Skills

### Frontend & Mobile

- TypeScript & JavaScript
- React & Next.js (App Router, PWA)
- React Native, Expo & Expo Router
- Tailwind CSS, HTML5, CSS3 & Bootstrap
- Responsive Design, Accessibility & Figma

### Backend, Real-Time, Data & AI

- Node.js, Fastify & REST APIs
- Socket.IO (Real-Time WebSockets)
- PostgreSQL, Drizzle ORM, SQL & Supabase (RLS, Edge Functions)
- Redis (Upstash) & Firebase (Auth, Firestore, Cloud Functions)
- Zod, Structured Outputs & Web Crypto API
- Groq API & Google Gemini API (server-side AI workflows)
- Cloudinary

### Testing, Tooling & Infrastructure

- Vitest, Playwright (E2E), Jest & Node.js Test Runner
- GitHub Actions (CI/CD), Docker & Docker Compose
- pnpm Workspaces, npm Workspaces & Turborepo
- Vercel, Render, Neon, Upstash, EAS & Google Play Console
- Linux/Ubuntu, Azure API Management, DNS, HTTPS/SSL, Apache, cPanel & SEO

---

## Education

**Bachelor's Degree in Computer Engineering and Telecommunications**  
Polytechnic University of Viseu (ESTGL)  
2022 – 2025

---

## Certifications

- Junior Cybersecurity Analyst — Cisco Networking Academy
- Network Technician Career Path — Cisco Networking Academy
- Front-End Development — HTML, CSS, JavaScript & Bootstrap
- Web Servers — IIS, Apache & Nginx
- EF SET English Certificate — B2
- 5G & Wireless Technologies — NAU Platform
- Google Impulso IA

---

## Languages

- Portuguese: Native
- English: B2
- Spanish: A2

---

## Contact

- **Portfolio:** [gestama04.github.io/CURRICULO-DIGITAL](https://gestama04.github.io/CURRICULO-DIGITAL/)
- **LinkedIn:** [linkedin.com/in/eng-bernardo-silva](https://www.linkedin.com/in/eng-bernardo-silva)
- **GitHub:** [github.com/gestama04](https://github.com/gestama04)
- **Live Demo (Outlier):** [outlier-lac.vercel.app](https://outlier-lac.vercel.app)
- **Google Play (VitaStreak):** [VitaStreak](https://play.google.com/store/apps/details?id=com.gestama.vitastreak&hl=en_US)
- **Email:** [benigestama@gmail.com](mailto:benigestama@gmail.com)
