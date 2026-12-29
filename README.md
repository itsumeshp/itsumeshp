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

## Open Source Contributions

Active pull requests and fixes across ecosystem tools:

- **[laravel/ai #1327](https://github.com/laravel/ai/pull/1327)**: preserve input order for batch embeddings on the remaining providers
- **[dedoc/scramble #1401](https://github.com/dedoc/scramble/pull/1401)**: add PHPDoc `object{...}` shape parsing and class resolution for OpenAPI schema generation
- **[dedoc/scramble #1402](https://github.com/dedoc/scramble/pull/1402)**: encode numeric validation property names (`0`, `1`, ...) as a JSON object instead of an array
- **[modelcontextprotocol/php-sdk #834](https://github.com/modelcontextprotocol/php-sdk/pull/834)**: prevent OAuth discovery from logging the initial authorization server as a server change
- **[parekh-akhil/speakmux #34](https://github.com/parekh-akhil/speakmux/pull/34)**: add Listen gateway demo recording and README documentation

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

## Production Systems & Experience

Over 5 years across **Bytes Technolab** (2024–Present, onsite at DB Corp / Divya Bhaskar), **WebMob Technologies** (2023–2024), and **RainStream Technologies** (2021–2023):

| System | Engineering Work | Stack |
|---|---|---|
| **OMS & MDM Platforms, DB Corp** | Enterprise order management, logistics, and master-data interfaces with React Router 7, TanStack Query, Sentry, Redis caching, and GCP deployments | `React 19` `React Router` `Python` `PostgreSQL` `Redis` `GCP` |
| **Publishing & Contest Systems** | Queue-backed contest engine (100K+ entries/event, automated draws, AI-assisted coupon checks), multilingual editorial CMS, and financial reporting | `Laravel` `CodeIgniter` `MySQL` `Redis` |
| **Typed SaaS & Accounting PWAs** | OpenAPI-typed FastAPI + SQLAlchemy backends paired with React/TanStack frontends, PDF/Excel reporting, and Vitest/Playwright/pytest coverage | `FastAPI` `SQLAlchemy` `PostgreSQL` `React` `Playwright` |

---

## Tech Stack

**Core:** PHP, Laravel, TypeScript, React, Next.js, Vue, Python, FastAPI, Go, GraphQL

**Data and infrastructure:** MySQL, PostgreSQL, Redis, Docker, AWS, Google Cloud, Sentry, Playwright

---

## GitHub Activity

<p align="center">
  <a href="https://commit-history.com/itsumeshp">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://commit-history.com/embed/itsumeshp?theme=dark">
      <img src="https://commit-history.com/embed/itsumeshp" alt="Commit history chart for itsumeshp">
    </picture>
  </a>
</p>

<p align="center">
  <sub>Most of my client and company work is in private repositories.</sub>
</p>

---

## Contact

Open to freelance engagements, backend architecture work, and technical collaborations. Reach out via [imumesh.com/contact](https://imumesh.com/contact) or [itsumeshp@gmail.com](mailto:itsumeshp@gmail.com).
