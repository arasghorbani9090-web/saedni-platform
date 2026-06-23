# Changelog

A high-level, product-facing history of the Saedni platform. This is a showcase changelog — it
describes capabilities and milestones, not internal implementation. It follows the spirit of
[Keep a Changelog](https://keepachangelog.com/).

---

## [MVP] — 2026-06

### Added
- **Dual-mode role switching** — one account can act as both customer and provider, switching instantly.
- **Provider onboarding with verification** — apply → pending review → approved → switch freely.
- **Provider application** — presence controls, nearby job offers, and a guided job lifecycle.
- **Offer-based dispatch** — nearest-provider, distance-aware matching with automatic roll-over.
- **Customer application** — service discovery, guided requests, transparent quotes, and live status.
- **Server-authoritative pricing** — tamper-proof quotes with zones and surcharges.
- **Location-based services** — GPS pickup detection and place search.
- **Operations console** — provider verification and request oversight.
- **Multilingual UI** — Arabic (default, RTL), English, Bengali, and Hindi.
- **Premium dark, mobile-first design system** and brand/app identity.

### Changed
- **Identity model reworked from "role conversion" to "capability".** Becoming a provider no longer
  permanently converts an account; provider ability is a verified capability, and mode is an on-device
  preference. (See the [Development Journey](docs/06-development-journey.md).)

### Fixed
- **Launch reliability** — environment configuration is now an explicit, verified part of the build,
  eliminating a blank-screen-on-launch issue in packaged builds.
- **Edge-to-edge UI** — navigation and action surfaces now respect device safe areas, so they no longer
  overlap the system navigation bar.

---

## Earlier milestones

### Foundation
- Domain model, permission boundaries, geospatial pricing zones, and storage designed and reviewed
  **before** UI work began.

### Customer journey
- End-to-end customer flow: discover → select vehicle → set location → quote → request → track → cancel.

### Marketplace engine
- Provider experience and dispatch engine, verified end-to-end on a live backend with real accounts.

---

> For what's next, see the [Roadmap](ROADMAP.md).
