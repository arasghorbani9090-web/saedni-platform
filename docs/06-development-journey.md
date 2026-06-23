# Development Journey

How Saedni went from an idea to a production-ready MVP — the decisions, the dead ends, and the lessons
that only show up once real builds run on real phones.

---

## Phase 0 — Architecture before pixels

The first deliberate decision was to design the **data and trust model before building any UI**. Roadside
help involves money (pricing), trust (who is verified), and coordination (who gets which job) — all of
which are easy to get subtly, expensively wrong.

So the foundation came first: the domain model, permission boundaries, geospatial pricing zones, and
storage — reviewed and agreed before a single screen was designed. This paid for itself many times over,
because every later feature slotted into a model that already accounted for it.

**Lesson:** for a marketplace, the schema *is* the product strategy. Get the boundaries right early, or
pay for them later in refactors.

---

## Phase 1 — The customer journey, end to end

The customer flow was built as a complete vertical slice: discover a service → pick a vehicle → set a
GPS location → see a transparent quote → submit → track status → cancel if needed.

The pivotal decision here was **server-authoritative pricing**. The price a customer sees is never
calculated on the phone — the device asks the backend, which computes it from trusted rules. This means
pricing can never be tampered with from a modified client, and it can evolve (new zones, surcharges)
without shipping a new app.

**Lesson:** anything that represents money or fairness belongs on the server. The client should *ask*,
never *decide*.

---

## Phase 2 — The other side of the marketplace

A marketplace with only customers is a dead end, so the provider experience and the **dispatch engine**
came next: presence, nearby job offers, accept/decline, and a guided job lifecycle — plus an operations
view to verify providers and oversee requests.

Dispatch was designed as an **offer-based** system rather than a free-for-all: each request is offered
to the best-positioned available provider with a countdown, and rolls onward automatically if unanswered.
This keeps the experience fair to providers and reliable for customers, and it degrades gracefully —
even without realtime infrastructure, polling plus a server-side "tick" keeps the marketplace moving.

**Lesson:** you don't need realtime infrastructure to ship a working marketplace. A well-designed
poll-and-tick loop gets you to a verified MVP; realtime is an optimisation you add later, deliberately.

---

## Phase 3 — Getting onto a real device

Code that passes type-checks and runs in an emulator still has to survive a real phone. Producing
installable builds surfaced a class of issues that only exist in the real world:

- **A blank-screen launch.** A fresh build started to a black screen because backend configuration was
  not being carried into the packaged app. The fix was to make environment configuration an explicit,
  verified part of the build pipeline — and to **always launch the actual build on a real device**, not
  just trust a green CI check.
- **UI colliding with the hardware.** The bottom navigation and action buttons overlapped the phone's
  system navigation bar on some devices. The fix was to respect device **safe-area insets** everywhere a
  surface meets the screen edge — a small change with an outsized effect on perceived quality.

**Lesson:** "it compiles" and "it works on a phone" are different claims. Verify on hardware, every time.

---

## Phase 4 — The role-switching refactor (the big one)

The most instructive evolution was about **identity**.

The original design treated becoming a provider as a one-way switch: the moment a customer onboarded as
a provider, their account was *converted*. It worked in a demo and was completely wrong for real life. A
person is not permanently "a provider" — a mechanic still needs to book help for their own car. Worse,
the conversion was effectively a trap: once converted, there was no graceful way back to the customer
experience.

The refactor reframed the whole model around a single principle: **capability, not identity.**

- A single account can be **both** a customer and a provider.
- The **active mode** is a lightweight preference stored **on the device** — switching is instant and
  never rewrites the account's identity.
- Provider **capability** is derived from a **verified, approved provider record** — so the permission to
  take jobs is earned and checked, independent of any UI toggle.
- Onboarding became a proper journey: apply → **pending verification** → approved → switch freely.

Critically, this was delivered without a second app, a second database, or a second login — one codebase,
one account, one backend.

**Lesson:** model what a user *can do*, not what they *are*. Identity is sticky; capability is flexible —
and real people need flexibility.

---

## Architecture evolution at a glance

```mermaid
flowchart LR
    A["Role = identity<br/>one-way conversion"] -->|production reality| B["Capability model<br/>verified provider record"]
    B --> C["Dual-mode account<br/>instant on-device switch"]
    C --> D["Onboarding journey<br/>apply → verify → switch freely"]
```

---

## Production lessons, distilled

1. **Design the trust model first.** Pricing, permissions, and matching are the product — not details.
2. **Keep money and matching on the server.** The client asks; the server decides.
3. **Verify on real hardware.** Black screens and edge-collisions hide from emulators and CI.
4. **Model capability, not identity.** It is the difference between a demo and a product.
5. **Ship the simple mechanism first.** Poll-and-tick now; realtime later, on purpose.
6. **Own your build and release pipeline.** Configuration, signing, and infrastructure choices are
   product decisions with real user-facing consequences.

---

➡️ Next: [Portfolio Positioning](07-portfolio.md) · [Roadmap](../ROADMAP.md).
