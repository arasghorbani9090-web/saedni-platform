# Product Overview

Saedni is **two experiences on a single account**, powered by **one marketplace engine**. This page
walks through every core capability.

---

## 1. Customer application

The customer app is built for someone who is stressed, in a hurry, and possibly standing in the sun.
Every flow is short and reassuring.

- **Home / service discovery** — a clean grid of services (tow, battery, flat tyre, tyre replacement,
  oil change, AC) with starting prices, plus a prominent **Emergency Tow** shortcut for the most urgent
  case.
- **Guided request** — pick a vehicle from the garage, confirm pickup (and drop-off for tows), add
  optional photos and notes, and choose a payment preference.
- **Instant transparent quote** — a price is calculated and shown *before* the request is sent.
- **Live request status** — once submitted, the customer watches the request move from *searching* to
  *accepted* and on through the job lifecycle, and can contact the assigned provider.

## 2. Provider application

The provider app is a focused earning tool.

- **Presence** — go online/offline and signal availability.
- **Incoming offers** — receive nearby job offers with the key details and a countdown, and accept or
  decline.
- **Active job** — navigate to the customer and advance the job through its stages to completion.
- **Workspace** — a dashboard with rating, jobs completed, and earnings at a glance.

## 3. Role switching

A signature feature. **One login is both a customer and a provider.**

- The active mode (Customer or Provider) is remembered **on the device**.
- Approved providers switch between the customer marketplace and the provider workspace **instantly**,
  with a single tap — no logging out, no second app, no second account.
- A customer who is not yet a provider sees a **Become a Provider** path instead (see onboarding below).

This replaced an earlier design where becoming a provider permanently converted the account — a real
production lesson described in the [Development Journey](06-development-journey.md).

## 4. Location-based services

Location is at the heart of the marketplace.

- **Automatic pickup detection** via GPS, with a manual place-search fallback.
- **Distance-aware matching** — requests are matched to the **nearest suitable, available provider**.
- **Navigation hand-off** — providers are guided to the pickup (and drop-off) location.

## 5. Service requests

Each service has a tailored request flow so the provider arrives prepared.

- Service-specific details (for example, which tyre, or a tow reason).
- Optional **photos** so the provider understands the problem before arriving.
- **Notes** and a **payment preference** (cash or card).
- A clear price breakdown — base, distance (for tows), and any zone surcharge.

## 6. Provider onboarding

Becoming a provider is a verified, multi-step path — not an instant switch.

1. A customer applies through **Become a Provider**.
2. The application enters a **pending verification** state.
3. **Operations review and approve** the provider.
4. Once approved, the user can **freely switch** between customer and provider modes.

This keeps quality and trust high on the supply side while still being self-service to start.

## 7. Marketplace workflow

The engine that ties it together is **offer-based dispatch**:

1. A customer submits a request with a transparent, server-calculated price.
2. The system identifies the best-positioned available provider and sends them a time-boxed **offer**.
3. If the offer is declined or expires, it rolls to the next best provider automatically.
4. On acceptance, the job is assigned and both sides move through the shared lifecycle:
   *accepted → en route → arrived → in progress → completed.*

Operations can oversee active requests and assignments to keep the marketplace flowing.

## 8. Mobile-first UX

Saedni is designed for the field, not the desk.

- A **premium dark interface** that is easy to read in bright sun and at night.
- **Multilingual and RTL-ready** — Arabic (default), English, Bengali, Hindi — with correct layout
  mirroring.
- **One-handed, low-friction flows** with large touch targets and minimal typing.
- Careful handling of device specifics (safe areas, system navigation) for a polished feel.

---

➡️ Next: [Technical Architecture](04-technical-architecture.md) · [Feature Documentation](05-features.md).
