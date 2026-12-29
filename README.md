<a href="https://imumesh.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="100%" alt="Umesh Prajapati, full-stack engineer in Ahmedabad. I ship products, and the systems under them.">
  </picture>
</a>

<p align="center">
  <a href="https://imumesh.com"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/itsumeshp/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://imumesh.com/contact"><b>Contact</b></a> &nbsp;·&nbsp;
  <a href="mailto:itsumeshp@gmail.com"><b>Email</b></a>
</p>

Full-stack software engineer in Ahmedabad with 5+ years building production web platforms, internal operations tools, and developer CLIs across **PHP/Laravel**, **TypeScript/React**, **Python/FastAPI**, and **Go**. Currently at **Bytes Technolab**, working onsite with **DB Corp (Divya Bhaskar)** on enterprise media, order management, and campaign systems.

---

## Featured Build: rowpull

**[rowpull](https://github.com/itsumeshp/rowpull)** ([releases](https://github.com/itsumeshp/rowpull/releases)) is a Go CLI that extracts one MySQL record and its related rows into a local SQL file or database, with personal data masked by default.

It walks foreign-key graphs and Laravel polymorphic relations in a read-only transaction, shifts timestamps consistently, masks PII columns, and blocks exports if masked values leak into unmasked fields.

<p align="center">
  <a href="https://github.com/itsumeshp/rowpull">
    <img src="https://raw.githubusercontent.com/itsumeshp/rowpull/HEAD/.github/demo.gif" width="660" alt="Terminal demo: rowpull finds 37 linked rows in 15 tables for one order, shows what it will hide, and writes orders-48213.sql">
  </a>
</p>

---

## Public Repositories

| Repository | Focus | Stack |
|---|---|---|
| **[rowpull](https://github.com/itsumeshp/rowpull)** | MySQL row subsetting, schema/relation discovery, PII masking, and leak checks | `Go` `MySQL` `CLI` |
| **[apna-mandi](https://github.com/itsumeshp/apna-mandi)** | Multi-category grocery storefront with SSR, search, wishlist, and checkout flows | `TypeScript` `TanStack Start` `React 19` `Tailwind v4` |
| **[dbadmin](https://github.com/itsumeshp/dbadmin)** | Admin panel UI starter with typed routing, sidebar layout, auth screens, and shared API error handling | `TypeScript` `React 19` `TanStack` `Redux Toolkit` |
| **[laravel-websockets](https://github.com/itsumeshp/laravel-websockets)** | Real-time one-to-one messaging with private channels and Sanctum auth | `Laravel` `Vue` `WebSockets` |
| **[laravel-11-starter](https://github.com/itsumeshp/laravel-11-starter)** | Application starter with RBAC, DataTables, activity logging, and exports | `PHP` `Laravel` `Blade` |
| **[laravel-tips](https://github.com/itsumeshp/laravel-tips)** | Concise Eloquent and query notes distilled from production work | `Laravel` `Eloquent` |

---

## Open Source Contributions

Active pull requests and fixes across ecosystem tools:

- **[laravel/ai #1327](https://github.com/laravel/ai/pull/1327)**: preserve input order for batch embeddings on the remaining providers
- **[dedoc/scramble #1401](https://github.com/dedoc/scramble/pull/1401)**: add PHPDoc `object{...}` shape parsing and class resolution for OpenAPI schema generation
- **[dedoc/scramble #1402](https://github.com/dedoc/scramble/pull/1402)**: encode numeric validation property names (`0`, `1`, ...) as a JSON object instead of an array
- **[modelcontextprotocol/php-sdk #834](https://github.com/modelcontextprotocol/php-sdk/pull/834)**: prevent OAuth discovery from logging the initial authorization server as a server change
- **[parekh-akhil/speakmux #34](https://github.com/parekh-akhil/speakmux/pull/34)**: add Listen gateway demo recording and README documentation

---

## Production Systems & Experience

Over 5 years across **Bytes Technolab** (2024–Present, onsite at DB Corp / Divya Bhaskar), **WebMob Technologies** (2023–2024), and **RainStream Technologies** (2021–2023):

| System | Engineering Work | Stack |
|---|---|---|
| **OMS & MDM Platforms, DB Corp** | Enterprise order management, logistics, and master-data interfaces with React Router 7, TanStack Query, Sentry, Redis caching, and GCP deployments | `React 19` `React Router` `Python` `PostgreSQL` `Redis` `GCP` |
| **Publishing & Contest Systems** | Queue-backed contest engine (100K+ entries/event, automated draws, AI-assisted coupon checks), multilingual editorial CMS, and financial reporting | `Laravel` `CodeIgniter` `MySQL` `Redis` |
| **Typed SaaS & Accounting PWAs** | OpenAPI-typed FastAPI + SQLAlchemy backends paired with React/TanStack frontends, PDF/Excel reporting, and Vitest/Playwright/pytest coverage | `FastAPI` `SQLAlchemy` `PostgreSQL` `React` `Playwright` |
| **Lead Management & Wellness SaaS** | Multi-tenant RBAC CRM pipelines, typed GraphQL APIs, in-app purchase verification, and real-time FCM notifications | `Laravel` `GraphQL` `Vue` `AWS` |
| **Developer CLIs & Billing** | Local CLI tools in Go and Laravel Zero for safe DB subsetting and git-to-timesheet automation, plus Stripe and Tap webhook billing | `Go` `Laravel Zero` `Stripe` `Tap Payments` |

---

## Tech Stack

| Area | Technologies |
|---|---|
| **Backend & APIs** | ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white) |
| **Frontend** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=20232A) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React Router](https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white) ![TanStack](https://img.shields.io/badge/TanStack-FF4154?style=flat-square&logo=tanstack&logoColor=white) ![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| **Data, Infra & QA** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) |

---

## GitHub Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=itsumeshp&theme=github_dark">
    <img height="185" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=itsumeshp&theme=github" alt="GitHub profile summary and 12-month contribution graph for itsumeshp">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=itsumeshp&theme=github_dark">
    <img height="185" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=itsumeshp&theme=github" alt="Top programming languages across public repositories for itsumeshp">
  </picture>
</p>

<p align="center">
  <sub>Cards reflect activity on this public GitHub account; enterprise, client, and agency builds also run across private and local repositories.</sub>
</p>

---

## Contact

Open to freelance engagements, backend architecture work, and technical collaborations. Reach out via [imumesh.com/contact](https://imumesh.com/contact) or [itsumeshp@gmail.com](mailto:itsumeshp@gmail.com).
