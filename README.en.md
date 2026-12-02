# Axion

[🇧🇷 Português](README.md) · 🇺🇸 English

[![Core](https://github.com/renatomf/axion/actions/workflows/core.yml/badge.svg)](https://github.com/renatomf/axion/actions/workflows/core.yml)
[![Rails simulator](https://github.com/renatomf/axion/actions/workflows/rails-simulator.yml/badge.svg)](https://github.com/renatomf/axion/actions/workflows/rails-simulator.yml)
[![API contracts](https://github.com/renatomf/axion/actions/workflows/api.yml/badge.svg)](https://github.com/renatomf/axion/actions/workflows/api.yml)
[![CodeQL](https://github.com/renatomf/axion/actions/workflows/codeql.yml/badge.svg)](https://github.com/renatomf/axion/actions/workflows/codeql.yml)

### API-first billing and receivables, on Brazilian payment rails.

**Axion** is an open-source **billing and receivables** platform for businesses (tenants) that get paid through Pix: a **Stripe-style public API** (`/v1`), a **double-entry ledger** that is the authority over money, **signed webhooks** with retries and replay, and a **simulator of the Central Bank's rails** (SPI/DICT) that runs in its own process and fails on purpose. Engineered as if for production: Java 25, Spring Boot 4 and Spring Modulith, with every decision recorded in a design doc or ADR.

> [!IMPORTANT]
> **Work in progress.** The foundation (phase 0) and nearly all of phase 1 (financial integrity) are done on the backend; the web console, the mobile app and the public demo do not exist yet. This README describes **only what is already in the code**. The full plan is in the [roadmap](docs/roadmap.md).

> [!NOTE]
> Axion is a demonstration project. All money, payment rails and data are simulated. It is not a financial service and holds no real customer data.

## In numbers

| | |
|---|---|
| **Current phase** | Phase 1 — Financial integrity: blocks A to G done (domain, ledger, tenancy and access, idempotency, simulator, billing and settlement, events, webhooks, audit and notifications). Next: block H, the console |
| **Services** | `services/core` (modular monolith, 14 modules) and `services/rails-simulator` (simulated SPI/DICT with a chaos API) |
| **Tests** | About 1,800 test methods (JUnit 5, `@ParameterizedTest` and jqwik properties), against real PostgreSQL and Keycloak through Testcontainers; a fault-injection suite against the simulator's image; PIT mutation testing on the ledger (90% threshold) |
| **Database** | PostgreSQL 17, 71 Flyway migrations, one schema and one database role per module, per-tenant Row-Level Security |
| **Documented decisions** | 7 design docs (overview, ledger, tenancy, idempotency, simulator, billing, events and webhooks), 5 ADRs, runbooks and a domain glossary |
| **Process** | 900+ signed commits, one roadmap item (or slice) per PR, each with an issue, design docs before code, Conventional Commits |

---

## Architecture

### Overview (what runs today)

```mermaid
flowchart LR
    subgraph TENANT["Tenant's systems"]
        SYS["🏢 Tenant backend"]
    end

    subgraph STAFF["Tenant staff"]
        MEMBER["🧑‍💼 Member<br/>(OIDC token)"]
    end

    subgraph AXION["Axion"]
        CORE["⚙️ <b>services/core</b><br/>Java 25 · Spring Boot 4<br/>Spring Modulith<br/>/v1 (API key) · /internal (members)"]
        KC["🔐 Keycloak<br/>OIDC · MFA · step-up"]
        DB[("🗄️ PostgreSQL 17<br/>schema and role per module<br/>RLS per tenant<br/>append-only ledger")]
    end

    subgraph RAILS["Rails (simulated, separate process)"]
        SIM["🏛️ <b>services/rails-simulator</b><br/>SPI · DICT · payer<br/>chaos API"]
    end

    SYS -- "HTTPS · API key<br/>Idempotency-Key" --> CORE
    CORE -- "signed webhooks<br/>(HMAC-SHA256)" --> SYS
    MEMBER -- "Keycloak token" --> CORE
    MEMBER -. "SSE: live events" .- CORE
    CORE --> DB
    KC --- MEMBER
    SIM -- "signed callbacks<br/>(RFC 9421 · Ed25519)" --> CORE
```

The simulator is a **separate process on purpose**: it stands for external systems (the Central Bank and other banks), and a real network boundary makes failures real — timeouts, duplicated, out-of-order or lost responses, outages ([simulator design](docs/design-docs/2026-11-21-rails-simulator.md)).

### Modular monolith with Spring Modulith

The core is a **modular monolith** ([ADR 0002](docs/adr/0002-modular-monolith.md)): each module exposes a public API (`LedgerApi`, `BillingApi`, `WebhooksApi`…) and hides the rest. Boundaries are verified in tests by **Spring Modulith** and **ArchUnit** (pure domain, constructor injection, injected `Clock`); a forbidden import breaks the build.

| Module | Responsibility |
|---|---|
| **ledger** | Double-entry ledger: immutable entries, derived balances, nightly verifier |
| **tenancy** | Organizations, tenants (`test` and `live` environments), members and roles |
| **access** | Member tokens (Keycloak), permissions, step-up, API key issuance and authentication, rate limiting |
| **idempotency** | Each `/v1` write runs once per `Idempotency-Key`; repeats are answered from the stored response |
| **billing** | Pix charges (dynamic BR Code), settlement, late payments, full and partial refunds |
| **risk** | Decides before a charge exists: amount, daily amount and hourly count limits |
| **rails** | Anti-corruption layer for the rails: callback endpoint with verified signatures and an inbox |
| **events** | Domain events with Spring Modulith's publication registry (transactional outbox) |
| **webhooks** | Tenant endpoints, signed delivery, retries, disabling, delivery log and replay |
| **audit** | Per-tenant hash-chained audit trail, verified every night |
| **notifications** | Per-tenant SSE stream for members, resumable with `Last-Event-ID` |
| **shared** | Shared kernel: `Money`, identifiers, CPF/CNPJ/Pix key, bank calendar |
| **web · observability** | RFC 9457 errors and JSON logs with correlation IDs |

Every module follows the same layers:

```
services/core/src/main/java/dev/axion/core/<module>/
├── domain/          # pure Java: aggregates, invariants, state machines
├── application/     # use cases and jobs
├── persistence/     # JdbcClient with explicit SQL (no ORM on the money path)
├── web/             # contract-first controllers
└── <Module>Api.java # the only entry point for other modules
```

### A Pix payment, from charge to webhook

```mermaid
sequenceDiagram
    autonumber
    participant T as Tenant's system
    participant C as Core (/v1)
    participant DB as Postgres
    participant S as Simulator (SPI)
    participant W as Webhook delivery

    T->>C: POST /v1/charges (API key + Idempotency-Key)
    C->>C: risk: amount and velocity limits
    C->>DB: charge + BR Code (dynamic QR with CRC16)
    C-->>T: 201 · ch_… with the QR Code
    Note over S: the payer pays from their bank app
    S->>C: signed callback (RFC 9421 · Ed25519)
    C->>DB: inbox: deduplicated by EndToEndId
    C->>DB: one transaction: charge PAID + payment + ledger entry + outbox event
    W->>DB: queue with SKIP LOCKED
    W->>T: charge.paid (HMAC-SHA256 + timestamp, CloudEvents)
    Note over W,T: failed? exponential backoff, endpoint disabled<br/>if it keeps failing, 30-day log and manual replay
```

## Engineering

**💰 Financial integrity**
- `Money` in integer minor units, HALF_EVEN rounding, with jqwik property tests: associativity, no precision loss, allocations that always sum to the total.
- **Double-entry ledger with 7 invariants** ([design](docs/design-docs/2026-11-18-ledger.md)): every entry balances per currency, enforced in the constructor and by a **deferred trigger** at commit; entries are immutable (the ledger role has no `UPDATE` or `DELETE`); one fact yields at most one entry (`UNIQUE`); balances never go negative thanks to an **atomic conditional update**.
- **Concurrency proof:** 100 concurrent debits against one balance, fixed lock order and a deadlock test; a **scheduled verifier** recomputes balances and checks debits = credits.
- **Mutation testing** with PIT on the ledger, run daily in CI with a 90% minimum.
- **Idempotency** ([design](docs/design-docs/2026-11-21-idempotency.md)): the key is claimed under a transaction-scoped lock and stored with its response in the operation's transaction; `409` for a request still in progress, `422` for a key reused with another body. Proven with **50 parallel repeats yielding one effect**.

**🏛️ Asynchronous rails, as in a real bank**
- **SPI/DICT simulator** with a simulated payer, `EndToEndId` and callbacks delivered at least once, with backoff, signed with **Ed25519 (RFC 9421)**.
- **Chaos API:** latency, failures, lost responses, duplicates, reordering, delays and an outage switch.
- **Inbox + anti-corruption layer:** the rails' format stops at the `rails` module; credits are deduplicated by `EndToEndId`.
- **Late payments** are credited and flagged, never lost; a payment that does not settle its charge becomes `payment.flagged`.
- **Fault-injection suite** in CI: timeouts, duplicates, out-of-order and late callbacks, failure mid-settlement and the **core killed after commit** — the webhook is delivered after the restart.

**📡 Events and webhooks** ([design](docs/design-docs/2026-11-23-events-and-webhooks.md) · [receiver's guide](docs/api/webhooks.md))
- **Transactional outbox** with Spring Modulith's publication registry; idempotent consumers and resubmission with backoff of failed publications.
- PostgreSQL queue drained with **`SELECT … FOR UPDATE SKIP LOCKED`**; **CloudEvents** envelope; **HMAC-SHA256 with timestamp** signatures (Standard Webhooks).
- Exponential backoff, `410` ends a delivery, endpoints disabled after repeated failures, a 30-day **delivery log** and **manual replay** (up to 10 a day).
- **SSRF defenses:** private, loopback and metadata addresses refused at registration **and again on every connection**, without following redirects.
- Signing secrets encrypted with **Tink**, shown once, rotated with a grace period.

**🔒 Security by design**
- Spring Security **deny-by-default**; `/v1` authenticated by **API key** (prefix, random part and CRC32 checksum; hashed at rest; scopes, rolling and revocation) and `/internal` by **Keycloak OIDC tokens**, with **step-up** (RFC 9470) for sensitive actions.
- **Row-Level Security** in PostgreSQL: the tenant is bound to every transaction; each module switches to its own database role with `SET LOCAL ROLE`; the app's login role is `NOINHERIT`.
- **Tenant isolation test** that walks **every operation in the OpenAPI contract**: tenant A's credential on tenant B's resources gets `404`, and a test key never reaches `live` data.
- **Rate limiting** per tenant, per key and per member (Bucket4j), with `429`, `Retry-After` and `RateLimit` headers.
- **Hash-chained audit trail** per tenant, verified nightly, with a [runbook](docs/operations/runbooks/broken-audit-chain.md) for a broken chain.
- PCI scope removed by design: the system never touches card data ([ADR 0003](docs/adr/0003-no-card-data.md)).
- CI gates: **Gitleaks**, **CodeQL**, **Dependabot**, **Trivy** on images (multi-stage, non-root user).

**✅ Quality**
- **Contract-first:** OpenAPI for `/v1`, `/internal` and the simulator's contracts, linted by **Spectral** with custom rules in CI (e.g. every `/v1` write must be idempotent).
- Tests against **real PostgreSQL and Keycloak** through Testcontainers, never an in-memory database.
- `./gradlew build` fails on any gate: **Spotless**, **Error Prone**, **NullAway** with **JSpecify** and zero warnings.
- **RFC 9457 (Problem Details)** errors; JSON logs with correlation IDs; metrics for authentication, publications and streams.

**🔭 Live notifications**
- Per-tenant **SSE** stream for members, resumable with `Last-Event-ID`, with heartbeats, per-member and per-tenant limits, ended when the token expires and before the server shuts down.

## Stack

| Layer | Technologies |
|---|---|
| **Core** | Java 25, Spring Boot 4.2, Spring Modulith 2.2, Spring Security (OAuth2 resource server), `JdbcClient`, Flyway, Bucket4j, Tink, Bouncy Castle |
| **Simulator** | Spring Boot, its own PostgreSQL database, Ed25519 signatures (RFC 9421) |
| **Data and identity** | PostgreSQL 17 with Row-Level Security, Keycloak 26 (realm as code) |
| **Tests** | JUnit 5, AssertJ, jqwik, Testcontainers, ArchUnit, Spring Modulith test, PIT |
| **Quality** | Spotless (Palantir Java Format), Error Prone, NullAway, JSpecify, Spectral |
| **Infra and CI** | Gradle (Kotlin DSL), Docker Compose profiles, `just`, GitHub Actions, Gitleaks, CodeQL, Trivy, Dependabot, Lefthook, commitlint |

## Status and roadmap

| Phase | Focus | Status |
|---|---|---|
| **0 — Foundation** | Repository, CI with security gates, Spring Boot, PostgreSQL, boundary tests | ✅ Done (`v0.0.1`) |
| **1 — Financial integrity** | Ledger, tenancy, API keys, idempotency, Pix charges, simulator, settlement, webhooks, audit | 🚧 Backend done (blocks A–G); the console (block H) and the demo remain |
| **1b — Mobile** | Expo app with "Charge now" (Pix at the counter) | Planned |
| **2 — Money movement** | Split, sub-accounts, payout saga, biometric approval | Planned |
| **3–5 — Extensions** | Subscriptions, reconciliation, AI-assisted operations, cloud readiness | Planned |

Quality is never traded for schedule: if a phase runs late, the timeline moves, not the exit criteria. The PR-by-PR plan is in the [roadmap](docs/roadmap.md).

## Running locally

Development happens on Linux (or WSL2). Prerequisites: JDK 25, Docker, Node.js with pnpm, and `just`.

```bash
./scripts/check-toolchain.sh   # verify the toolchain
pnpm install                   # repository tooling and git hooks

just up          # PostgreSQL 17
just up auth     # + Keycloak 26
just up rails    # + the rails simulator

cd services/core
./gradlew build          # compile, every quality gate and the tests
./gradlew bootRun        # start the core with the local profile
./gradlew pitest         # mutation testing of the ledger
just fault-injection     # the fault-injection suite against the simulator's image
```

Details in [CONTRIBUTING.md](CONTRIBUTING.md).

## Documentation

- [Platform overview](docs/design-docs/2026-11-17-platform-overview.md) and [roadmap](docs/roadmap.md)
- Design docs: [ledger](docs/design-docs/2026-11-18-ledger.md) · [tenancy and access](docs/design-docs/2026-11-19-tenancy-and-access.md) · [idempotency](docs/design-docs/2026-11-21-idempotency.md) · [simulator](docs/design-docs/2026-11-21-rails-simulator.md) · [billing](docs/design-docs/2026-11-22-billing.md) · [events and webhooks](docs/design-docs/2026-11-23-events-and-webhooks.md)
- [Architecture decision records](docs/adr/README.md)
- [C4 context diagram](docs/architecture/c4-context.md) and [engineering standards](docs/architecture/engineering-standards.md)
- API: [idempotency](docs/api/idempotency.md) and [webhooks](docs/api/webhooks.md)
- [Domain glossary](docs/domain/glossary.md) and [runbooks](docs/operations/runbooks)
- [All documentation](docs/README.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

---

Built by **Renato Marques** · [github.com/renatomf](https://github.com/renatomf)

<sub>Portfolio project for study and demonstration. Not a financial institution; moves no real money and uses only fictitious data. Licensed under [Apache 2.0](LICENSE).</sub>

<sub>Pix is a trademark of Banco Central do Brasil. Axion is a fictitious project with no affiliation to the Central Bank.</sub>
