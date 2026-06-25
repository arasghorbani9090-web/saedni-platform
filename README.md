<p align="center">
  <img src="assets/banner.svg" alt="Saedni — On-demand assistance and service marketplace" width="100%">
</p>

<h1 align="center">Saedni&nbsp;·&nbsp;ساعدني</h1>

<p align="center">
  <strong>An on-demand assistance and service marketplace platform connecting customers with service providers through a mobile-first experience.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-production--ready%20MVP-1f9d6b?style=flat-square" alt="status">
  <img src="https://img.shields.io/badge/platform-iOS%20%7C%20Android-15233a?style=flat-square" alt="platform">
  <img src="https://img.shields.io/badge/React%20Native-Expo-000020?style=flat-square&logo=expo" alt="expo">
  <img src="https://img.shields.io/badge/TypeScript-strict-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="typescript">
  <img src="https://img.shields.io/badge/backend-Supabase-3ecf8e?style=flat-square&logo=supabase&logoColor=white" alt="supabase">
  <img src="https://img.shields.io/badge/market-Qatar%20%F0%9F%87%B6%F0%9F%87%A6-8a1538?style=flat-square" alt="market">
</p>

<p align="center">
  <em>A product case study & portfolio. This repository contains documentation, design, and case-study material only — the application source code is private.</em>
</p>

---

> **Founder & Product Architect:** Aras Ghorbani
> **Category:** Mobile marketplace platform · **Stage:** Production-ready MVP
> **Built with:** React Native · Expo · Supabase · TypeScript

---

## 📖 Table of contents

- [Executive summary](#-executive-summary)
- [Screenshots](#-screenshots)
- [Product overview](#-product-overview)
- [Technology](#-technology)
- [Architecture](#-architecture)
- [Feature documentation](#-feature-documentation)
- [Development journey](#-development-journey)
- [Roadmap](#-roadmap)
- [About the founder](#-about-the-founder)
- [Documentation index](#-documentation-index)
- [License](#-license)

---

## 🚀 Executive summary

**Saedni** (Arabic: *ساعدني*, "help me") is a mobile-first marketplace that connects people who need
roadside and on-location automotive help with nearby, verified service providers — on demand.

A stranded driver opens the app, picks a service (tow, battery, tyre, oil, AC), confirms their
location, and receives a transparent up-front price. The request is dispatched to the closest
available provider, who accepts and is guided to the customer. One account can act as **both** a
customer and a provider, switching modes instantly.

The platform launches in **Qatar**, is **multilingual** (Arabic · English · Bengali · Hindi) with
full right-to-left support, and is priced in **QAR**.

➡️ Read the full [Executive Summary](docs/01-executive-summary.md) and [Founder Story](docs/02-founder-story.md).

---

## 📱 Screenshots

| Onboarding | Customer marketplace | Provider workspace |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01-welcome.png" width="240"> | <img src="docs/screenshots/02-customer-home.png" width="240"> | <img src="docs/screenshots/03-provider-profile.png" width="240"> |
| Language-first welcome & sign-in | Service discovery & instant quotes | Provider stats & mode switching |

➡️ Full annotated gallery: [docs/screenshots](docs/screenshots/README.md).

---

## 🧭 Product overview

Saedni is two experiences on a single account, backed by one marketplace engine.

| Capability | What it does |
| --- | --- |
| **Customer application** | Discover services, set location, get an instant transparent quote, request help, track status. |
| **Provider application** | Go online, receive nearby job offers, accept, navigate, and progress jobs to completion. |
| **Role switching** | One login is both customer **and** provider; switch modes instantly without re-registering. |
| **Location-based services** | GPS pickup detection, place search, and distance-aware matching of the nearest provider. |
| **Service requests** | A guided request flow per service type, with photos, notes, and payment preference. |
| **Provider onboarding** | Self-service application → admin verification → approved providers can take jobs. |
| **Marketplace workflow** | Offer-based dispatch matches each request to the best-positioned available provider. |
| **Mobile-first UX** | A premium dark interface, multilingual & RTL-ready, designed for one-handed use in the field. |

➡️ Detail: [Product Overview](docs/03-product-overview.md).

---

## 🛠 Technology

| Layer | Choice |
| --- | --- |
| **Mobile app** | React Native (Expo SDK 56), TypeScript (strict), Expo Router |
| **UI** | NativeWind (Tailwind for RN), custom design system, RTL-aware |
| **State / data** | React Query, typed data layer |
| **Backend** | Supabase — managed Postgres, authentication, storage |
| **Server logic** | Database functions for pricing & dispatch (server-authoritative), row-level security |
| **Geospatial** | PostGIS distance search for nearest-provider matching |
| **Localization** | i18next — Arabic (default/RTL), English, Bengali, Hindi |

> The application source code, database schema, and all credentials are kept **private**. This
> repository documents the product and its architecture at a high level only.

---

## 🏗 Architecture

A single mobile codebase serves both customer and provider experiences, talking to a managed backend
that owns all trusted logic (pricing, dispatch, permissions).

```mermaid
flowchart TB
    subgraph Mobile["📱 Mobile app — one codebase"]
        C["Customer experience"]
        P["Provider experience"]
        SW(["Role switch · on-device"])
        C <--> SW <--> P
    end

    subgraph Backend["☁️ Managed backend"]
        AUTH["Authentication"]
        API["Secure data API<br/>(row-level security)"]
        LOGIC["Pricing & dispatch<br/>(server-authoritative)"]
        GEO["Geospatial matching"]
        STORE["Media storage"]
    end

    Mobile --> AUTH
    Mobile --> API
    API --> LOGIC
    LOGIC --> GEO
    Mobile --> STORE
```

➡️ Full diagrams (marketplace workflow, role switching, dispatch): [Technical Architecture](docs/04-technical-architecture.md).

---

## ✨ Feature documentation

Authentication · User profiles · Provider profiles · Marketplace workflow · Service discovery ·
Mobile experience.

➡️ [Feature Documentation](docs/05-features.md).

---

## 🧪 Development journey

The story behind the build — challenges solved, technical decisions, how the architecture evolved,
and production lessons learned (including a real-world refactor from a one-way "role conversion" into
true dual-mode role switching).

➡️ [Development Journey](docs/06-development-journey.md).

---

## 🗺 Roadmap

Realtime tracking, in-app chat, push notifications, ratings & reputation, expanded service catalogue,
and regional growth.

➡️ [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md).

---

## 👤 About the founder

**Aras Ghorbani** — Founder & Product Architect.

Saedni was designed and built end-to-end as a production-ready MVP: product strategy, UX, mobile
engineering, backend architecture, and go-to-market for the Qatar roadside-assistance market.

➡️ [Portfolio Positioning](docs/07-portfolio.md).

---

## 📚 Documentation index

| Document | Description |
| --- | --- |
| [Executive Summary](docs/01-executive-summary.md) | What Saedni is, who it serves, and why it matters |
| [Founder Story](docs/02-founder-story.md) | The problem, the market opportunity, and the motivation |
| [Product Overview](docs/03-product-overview.md) | Every core capability, explained |
| [Technical Architecture](docs/04-technical-architecture.md) | High-level diagrams and design principles |
| [Feature Documentation](docs/05-features.md) | Deep dive into each feature area |
| [Development Journey](docs/06-development-journey.md) | Engineering narrative & lessons learned |
| [Portfolio Positioning](docs/07-portfolio.md) | Founder & product positioning |
| [Screenshots](docs/screenshots/README.md) | Annotated product gallery |
| [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md) | Where it's going · what's shipped |
| [Contributing](CONTRIBUTING.md) · [License](LICENSE) | How to engage · usage terms |

---

<p align="center">
  <sub>© 2026 Aras Ghorbani. Saedni and the Saedni logo are brand assets of the Saedni platform.<br/>
  This is a showcase repository — documentation and media only. Application source code is private.</sub>
</p>

## Source Code

The production source code is maintained in a private repository. The portfolio repository demonstrates the architecture, features, and technical design. Source code can be shared for employment or collaboration opportunities under appropriate confidentiality terms.
