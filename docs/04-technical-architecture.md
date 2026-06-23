# Technical Architecture

> **Scope note.** These are **high-level** diagrams that communicate how the system is shaped and why.
> They intentionally omit source code, database schemas, function names, security rules, endpoints, and
> any credentials. The implementation is private.

---

## Design principles

1. **One codebase, two experiences.** The customer and provider apps ship from a single mobile codebase
   to maximise consistency and velocity.
2. **The server owns the truth.** Anything that must not be tampered with — pricing and dispatch — is
   computed on the backend, not the device.
3. **Least privilege by default.** Every data access is governed by row-level security, so users only
   ever see and touch what they are allowed to.
4. **Capability over identity.** What a user *can do* (e.g. take jobs) is derived from verified
   capability, not from a single fixed role — which is what makes instant role switching safe.
5. **Mobile-first and offline-aware.** The UI degrades gracefully on poor connections and is designed
   for one-handed field use.

---

## System overview

```mermaid
flowchart TB
    subgraph App["📱 Mobile application (React Native · Expo · TypeScript)"]
        direction LR
        CUST["Customer experience"]
        PROV["Provider experience"]
        MODE(["Mode switch<br/>stored on device"])
        CUST <--> MODE <--> PROV
    end

    subgraph BE["☁️ Managed backend (Supabase)"]
        direction TB
        AUTH["🔐 Authentication"]
        DATA["🗃️ Secure data API<br/>row-level security"]
        TRUST["⚙️ Trusted server logic<br/>pricing · dispatch"]
        GEO["📍 Geospatial matching<br/>nearest provider"]
        FILES["🖼️ Media storage<br/>request photos"]
    end

    EXT["🗺️ Location & maps services"]

    App -->|sign in / session| AUTH
    App -->|read / write<br/>permission-checked| DATA
    App -->|request quote / submit job| TRUST
    App -->|detect & search places| EXT
    App -->|upload photos| FILES
    TRUST --> GEO
    TRUST --> DATA
```

**How to read it:** the app never trusts itself with money or matching. It asks the backend for a
quote and to submit a job; the backend calculates the price, finds the right provider, and enforces
who is allowed to see or change each record.

---

## Role switching (the dual-mode model)

The most important architectural decision: **a single account can act as both customer and provider.**
The *active mode* is a lightweight, on-device preference — it is never written to the user's identity.
Provider **capability** comes from a verified, approved provider record.

```mermaid
flowchart LR
    L["👤 One account<br/>one login"] --> Q{Approved<br/>provider?}
    Q -- "No" --> CUST["Customer mode only"]
    CUST -- "Become a provider" --> PEND["⏳ Pending verification"]
    PEND -- "Operations approve" --> BOTH
    Q -- "Yes" --> BOTH["Customer ⇄ Provider"]
    BOTH -- "tap: switch · on-device" --> BOTH
```

- Switching modes is **instant** and **local** — it changes the on-device preference and the app
  re-routes to the matching experience.
- It never alters the account's identity record, so a user can move back and forth freely once
  approved.
- Customer abilities are always available; provider abilities unlock only after verification.

---

## Marketplace workflow — offer-based dispatch

```mermaid
sequenceDiagram
    autonumber
    participant C as Customer app
    participant S as Backend (trusted logic)
    participant M as Matching (geospatial)
    participant P as Provider app

    C->>S: Request quote (service + location)
    S-->>C: Transparent price (server-calculated)
    C->>S: Submit request
    S->>M: Find nearest available provider
    M-->>S: Best candidate
    S->>P: Time-boxed job offer
    alt Provider accepts
        P-->>S: Accept
        S-->>C: Provider assigned
    else Declined or expired
        S->>M: Next best candidate
        M-->>S: Roll the offer onward
    end
```

If no one accepts in time, the offer automatically rolls to the next best-positioned provider, so a
request keeps seeking help without the customer doing anything.

---

## Request lifecycle

Both sides share one clear state machine, which keeps the customer informed and the provider guided.

```mermaid
stateDiagram-v2
    [*] --> Searching
    Searching --> Accepted: provider accepts
    Accepted --> EnRoute: provider starts driving
    EnRoute --> Arrived: provider reaches pickup
    Arrived --> InProgress: service begins
    InProgress --> Completed: job done
    Searching --> Cancelled: customer cancels
    Searching --> Expired: no provider found in time
    Completed --> [*]
    Cancelled --> [*]
    Expired --> [*]
```

---

## Technology choices (and why)

| Concern | Choice | Why |
| --- | --- | --- |
| Cross-platform app | **React Native + Expo** | One team, two platforms, fast iteration and OTA-friendly delivery |
| Language | **TypeScript (strict)** | Safety across a large surface of flows and data |
| Navigation | **Expo Router** | File-based, typed routes; clean separation of customer/provider/ops areas |
| Styling | **NativeWind** | Utility-first styling with a custom, RTL-aware design system |
| Data & sync | **React Query** | Predictable caching, background refresh, polling where realtime isn't yet needed |
| Backend | **Supabase (managed Postgres)** | Auth, database, storage, and server-side logic in one trusted place |
| Authorization | **Row-level security** | Per-row permissions enforced at the database, not the client |
| Pricing & dispatch | **Server-side functions** | Tamper-proof, server-authoritative business rules |
| Geomatching | **PostGIS** | Efficient nearest-provider search |
| Localization | **i18next** | Arabic (RTL) default, plus English, Bengali, Hindi |

---

➡️ Next: [Feature Documentation](05-features.md) · [Development Journey](06-development-journey.md).
