# Feature Documentation

A closer look at each feature area. (Behaviour and design only — no implementation details.)

---

## 🔐 Authentication

A single, secure account is the entry point to everything.

- **Email & password** sign-up and sign-in, with friendly validation and clear error states.
- **Persistent sessions** — users stay signed in across launches; sessions are stored securely on the
  device.
- **One identity, many capabilities** — the same login can be a customer, a verified provider, or
  operations, without separate accounts.
- **Language-first onboarding** — the very first screen lets the user choose Arabic, English, Bengali,
  or Hindi, and the entire app (including layout direction) adapts immediately.

## 👤 User profiles (customer)

The customer profile is the home base for identity, preferences, and growth into the provider side.

- **Account summary** — name and contact at a glance.
- **Language preference** — switch languages anytime; Arabic flips the whole app to right-to-left.
- **Garage** — save vehicles once and reuse them to book faster, with a default vehicle for one-tap
  selection.
- **Become a Provider** — a clear call-to-action that starts the verification journey, and a
  **pending** state while operations review the application.
- **Switch to Provider Mode** — for approved providers, an instant toggle into the provider workspace.

## 🧰 Provider profiles

The provider profile is a credibility and control surface.

- **Reputation at a glance** — rating, jobs completed, and earnings.
- **Verification-gated** — provider abilities appear only after an application is approved.
- **Switch to Customer Mode** — return to the customer marketplace instantly, on the same account.
- **Presence controls** — go online/offline and signal availability for new work.

## 🔁 Marketplace workflow

The coordination layer that matches demand to supply.

- **Transparent quoting** — the price is computed by the server and shown before a request is sent.
- **Offer-based dispatch** — each request is offered to the best-positioned available provider, with a
  countdown; unanswered offers roll onward automatically.
- **Shared lifecycle** — a single, transparent state machine keeps customer and provider in sync from
  *searching* to *completed*.
- **Operations oversight** — a dispatch/admin view to verify providers and keep requests flowing.

## 🔎 Service discovery

How customers find and request the right help.

- **Service catalogue** — tow, battery, flat-tyre assistance, tyre replacement, oil change, AC service,
  each with a starting price.
- **Emergency shortcut** — a prominent Emergency Tow path for the most urgent situations.
- **Guided, service-aware forms** — each service asks only for what it needs (e.g. which tyre), keeping
  requests fast and accurate.
- **Location tools** — automatic GPS pickup detection plus place search, and drop-off selection for
  tows.

## 📱 Mobile experience

The qualities that make Saedni feel right in the field.

- **Premium dark design system** — high-contrast and legible in bright sun or at night.
- **Multilingual & RTL** — four languages with correct mirroring, not an afterthought.
- **One-handed flows** — large targets, minimal typing, short paths to the goal.
- **Device-aware polish** — safe-area and system-navigation handling so the UI never collides with the
  hardware.
- **Resilient data** — caching and background refresh keep the app responsive on imperfect connections.

---

➡️ Next: [Development Journey](06-development-journey.md).
