---
title: Architecture
nav_order: 5
description: Clean-code architecture plan for OMNI at Meridian Invest
permalink: /architecture
---

# Architecture — OMNI Advisor Sales Management Platform

**Meridian Invest**

| | |
|---|---|
| Document ID | ARCH-MI-OMNI-001 |
| Version | 1.0 |
| Status | Draft |
| Date | 2026-08-25 |
| Author | Architecture (demonstration programme) |
| Parent | [BRS-MI-OMNI-001](docs/brs.md) |
| Companion | [FRS-MI-OMNI-001](docs/frs.md) (exists); Domain language is specified in this document until `/domain` is extracted |
| Classification | Internal — demonstration programme |

---

## Overview

OMNI is the **system of record for field activity** at Meridian Invest: an Adviser on a tablet works online or offline against their Book; Orders originate in OMNI and are exported to a simulated unit-holder registry over **CSV files**; holdings and prices are imported; Head Office watches the country on a dashboard fed from the same sales ledger the Adviser just wrote. The programme thesis (BO-04) is that OMNI is not a skin on the registry.

This document is the clean-code architecture plan for a **greenfield demonstration**. There is no application code in the repo today. The sources of truth are `docs/brs.md`, `docs/frs.md`, and the four restated slides under `docs/assets/slides/`. The Domain companion (`docs/domain.md`) does not exist yet; enough language, types, and interfaces are specified here that an engineer can scaffold the monorepo and implement the BRS §8 success script without inventing a public investor portal or live third-party hosts.

The house style is **hexagonal (ports and adapters)** with **deep modules**. Business rules BR-01 through BR-14 live in the domain. Adapters (HTTP, Postgres, SQLite replica, CSV files, identity directory) are thin. Seams exist only where a production adapter **and** a test (or second host) adapter justify them.

---

## Background & Motivation

### Current state of this repo

| Path | Status |
|---|---|
| `docs/brs.md` | BRS-MI-OMNI-001 v1.0 — why, who, outcomes, BR-01..14 |
| `docs/frs.md` | FRS-MI-OMNI-001 v1.0 — actors, FR-IDs, UCs, NFRs |
| `docs/domain.md` | **Missing** — language is defined in §Proposed Design below |
| `docs/assets/slides/*.jpeg` | As-is estate, delivery sequence, six UI modules, integration shape |
| Application / packages / simulator | **None** |

### Pain the product exists to remove

Field sales today depend on a patchwork the Adviser cannot take to a dining table (BRS §2): portfolio books and pricing, a unit-holder registry, imaging, EPF application scanning, and corporate/adviser/investor identity. Four consequences, restated as business objectives:

1. An Adviser cannot transact **offline** (BO-01).
2. Registering an NTB and servicing an ETB are different obstacle courses, not one Book (BO-02).
3. Current and past holdings, orders, and documents are not in one place (BO-03).
4. Every new channel still writes through the registry. OMNI must reverse that: field activity originates here; the registry is fed (BO-04).

The integration slide’s runtime — tablet, API gateway, OMNI app, datastore, CSV/flat-file seam, identity verify — is the shape we keep. We **do not** attach live market data, a live registry, EPF, custodians, trustees, or a general ledger. Pretending the registry is a modern API would falsify BO-04.

### Pain this architecture exists to remove

A demonstration that “looks integrated” while computing campaign totals, AUA, and commission on three different screens will fail BR-07 and BR-08 in five minutes. A demonstration that treats offline as a toast will fail BO-01. The architecture therefore privileges (a) one sales ledger all screens read, (b) a visible file seam, (c) a real tablet replica and outbox, (d) fail-closed identity.

---

## Goals & Non-Goals

### Goals

- An engineer can scaffold the repo from this document plus the BRS/FRS and run the BRS §8 script.
- Domain modules own BR-01..BR-14. HTTP, SQL, CSV, and UI do not re-implement them.
- Runtime matches the integration slide, adapted for a demo: tablet (Modules 1–5, offline-first), HQ web (Module 6 + ops + simulator), API, OMNI datastore, **visible CSV seam**, simulated identity directory.
- Offline drafts belong to the capturing Adviser until submitted; after submit, HQ master data wins (BR-09, FR-OFF-04).
- HQ tape, campaign qualification, and commission **read the sales ledger**. No private totals (BR-07, BR-08, FR-HQ-06).
- Original branding only: OMNI, Meridian Invest, Adviser, Investor, Book, NTB, ETB, Order, Holding, Fund, CPD, Campaign, HQ, registry (simulated), identity directory (simulated), EPF scan (simulated).
- Demo-scale: frozen clock **2026-08-25** (BR-14), seeded users, ~40 Investors on the default Book, not 10k QPS.

### Non-goals

| Item | Why |
|---|---|
| Microservice mesh, Kubernetes, AWS API Gateway, message bus | One reviewer, one process, one Postgres. The slide’s “gateway” is the HTTPS JSON surface. |
| Public Investor / corporate portal, omnibus rebalance, multi-asset aggregation | BRS §5.2 / roadmap “customer centric” — later programme. Investor **preview** on the tablet satisfies BO-03 (FR-INV-11). |
| Live registry, market-data, EPF, custodian, trustee, GL connections | Demonstration; those hosts are not the point. |
| Fund accounting, official NAV calculation, corporate actions other than price import | Finance cores stay simulated. |
| Native iOS + Android codebases, phone layouts | NFR-01/02; one tablet web runtime in a Capacitor shell. |
| Regulatory filing gateways (SC / FIMM / Bank Negara) | Rules in-product; no live filing. |
| Production privacy, pentest theatre, go-live hardening | Honest demo constraints (BRS §5.2). |
| Chat, voice, or LLM “advice” | FRS §15. Recommendation, if built, is FR-INV-12 (rules on risk class) only. |
| Layer-cake DTO stacks (`OrderHttpDto` → `OrderAppDto` → `OrderEntity` → `OrderRow`) | Deep modules; map at the edge. |

---

## Key Decisions

| ID | Decision | Rationale |
|---|---|---|
| KD-01 | **Modular monolith** in TypeScript. One API process. Packages are modules (interfaces + implementations), not independently deployed hosts. | Demo-scale; one composition root; BR-08 requires a single ledger process, not eventual consistency between “campaign-service” and “order-service”. |
| KD-02 | **Hexagonal house style.** Domain has no I/O. Real seams (two adapters) only: Clock, IdentityDirectory, LegacyFileSeam, persistence (Postgres + in-memory), EpfScan, tablet replica. | “One adapter means a hypothetical seam. Two adapters means a real one.” Do not invent a MarketDataClient or NotificationBus. |
| KD-03 | **Postgres** is the OMNI field ledger. **Local filesystem** is the CSV drop/pickup. | Matches the integration slide’s datastore + flat-file seam. Object storage is unnecessary at this row count. |
| KD-04 | **Tablet = Vite + React + TypeScript in a Capacitor shell**, SQLite replica + outbox, landscape-first (NFR-01). **HQ = separate Vite + React app**, desktop-first (NFR-02). Shared **design tokens only** — no shared React components (NFR-05). | Airplane-mode on iPad-class devices is a first-class state (BO-01). iOS Safari PWAs lose background persistence; Capacitor gives camera (FR-INV-03) and a real SQLite file. Two apps because offline replica vs online HQ are different runtimes, not different CSS. |
| KD-05 | **Fastify** as the inbound HTTP adapter, not Nest. **Drizzle** for SQL, not Prisma. | Nest encourages layer-cake “services” and a second generated model. Fastify is a thin driving adapter. Drizzle maps rows to domain types at the adapter; Prisma would become a competing model. |
| KD-06 | **Seeded auth**, session cookie for HQ (same-origin), bearer token for the tablet. No public self-registration (FR-ID-01). | BRS assumption. Demo logins printed on the login screen and README (NFR-07). |
| KD-07 | **FrozenClock** pinned to `2026-08-25T00:00:00+08:00` (Malaysia). `Date.now()` is banned in domain and in “today/MTD/YTD” UI. | BR-14, FR-CLK-01. MutableClock exists only in tests. |
| KD-08 | **Sales ledger is append-only facts.** Dashboards, campaign qualification, and commission are queries. There is no `dashboard_totals` or `campaign_progress` table. | BR-07, BR-08, FR-HQ-06. If the tape disagrees with `SUM(facts)`, the dashboard is wrong. |
| KD-09 | **File exchange is the registry connectivity type.** The port is “drop a CSV / pick up a CSV”, not `RegistryClient.createInvestor()`. | BRS constraint; falsifying this falsifies BO-04. The HQ Legacy Simulator is the second adapter the reviewer can see. |
| KD-10 | **Identity verification is fail-closed** against a **single** simulated directory (Adviser and Investor). Directory unavailable ≡ unknown. | BR-02, FR-ID-02, FR-LEG-05. OMNI must not present unit-holder / adviser / investor as three cores. |
| KD-11 | **Ringgit as integer sen.** One currency (BR-13). Subscribe / Redeem / Switch only (BR-11). Switch is **one** Order (BR-12). Source of funds is Cash or EPF (BR-10). | Scope lock. No USD, no SIP, no transfer-in. |
| KD-12 | **AUA is a stock from imported holdings × imported NAV.** Sales and redemption are flows from confirmed Orders. Confirming an Order moves the sales tape immediately; AUA moves when the simulator’s holding import is applied. | BR-07. The BRS §8 script still “moves AUA” because FR-SIM-02: confirming an export produces the import. |
| KD-13 | **pnpm workspaces**, Node 22, Postgres 16, Vitest (domain), Playwright (BRS §8). docker-compose is the environment. | One language everywhere so the sketches in this document compile. |
| KD-14 | First PRs are **domain + seams + simulator**, not UI chrome. | The spine is a state machine and a file drop. Screens are adapters. |

---

## Proposed Design

### 1. House style — modules, interfaces, seams, adapters, depth

Vocabulary used exactly in this programme:

| Term | Meaning here |
|---|---|
| **Module** | Anything with an interface and an implementation: a function (`maySubscribe`), a package (`packages/domain/orders`), or a tier-spanning slice (tablet replica of the Book). Not a synonym for “microservice”. |
| **Interface** | Everything a caller must know: types, invariants, ordering, error modes, config, performance. |
| **Seam** | Where the interface lives; a place you can alter behaviour without editing in that place. |
| **Adapter** | A concrete thing that satisfies an interface at a seam. |
| **Depth** | Lots of behaviour behind a small interface. `ComplianceGate.inspect(...)` hides BR-01..05, 10–13, product minimums, and risk class. |

**Two-adapter rule.** A port is declared only when at least two adapters will exist in this programme:

| Seam (interface) | Adapter A (runtime) | Adapter B (justifies the seam) |
|---|---|---|
| `Clock` | `FrozenClock` (`2026-08-25+08:00`) | `MutableClock` (domain tests for CPD/campaign edges) |
| `IdentityDirectory` | File-backed seed + HQ-editable simulator store | In-memory (domain tests; fail-closed fixtures) |
| `LegacyFileSeam` | Filesystem inbox/outbox/archive | In-memory file map (tests + CI without `/data`) |
| `OrderRepository` / `InvestorRepository` / `SalesLedger` | Postgres | In-memory (domain tests of the state machine) |
| `EpfScan` | Simulator (scripted pass/fail per Order) | In-memory scripted (BR-04 tests) |
| `BookReplica` (tablet) | SQLite on device | In-memory replica (tablet sync tests in Node) |

**Not seams.** Do not invent ports for: live market data (prices arrive as CSV import files), email/SMS, NAV calculation, SC filing, a second identity host, or a message bus between HQ and tablet (sync is request/response).

**Depth, not a layer cake.** Callers see `PlaceOrder` and `ComplianceGate`. They do not see `PlaceOrderController` → `PlaceOrderService` → `PlaceOrderHelper` → `OrderValidator` each copying a DTO. Mapping happens twice: JSON ↔ command at HTTP; row ↔ `Order` at Postgres.

```mermaid
flowchart TB
  subgraph drivers [Driving adapters]
    T[Tablet Capacitor app]
    H[HQ web]
    SIMUI[HQ Legacy Simulator UI]
  end

  subgraph api [apps/api — composition root]
    HTTP[Fastify HTTP adapter]
    JOB[File-watcher job]
  end

  subgraph domain [packages/domain — deep modules, no I/O]
    BOOK[Book / Investor]
    ORD[Orders]
    GATE[Compliance]
    LEDGER[Sales ledger]
    CAM[Campaigns]
    CPD[CPD / licence]
    COM[House communication]
    SYNC[Sync policy]
  end

  subgraph seams [Seams]
    CLK[Clock]
    ID[IdentityDirectory]
    FS[LegacyFileSeam]
    DB[(OrderRepository / SalesLedger / ...)]
    EPF[EpfScan]
  end

  subgraph adapters [Outbound adapters]
    FRZ[FrozenClock]
    IDF[Identity file/sim]
    CSV[CSV filesystem]
    PG[(Postgres)]
    MEM[In-memory test doubles]
    EPFS[EPF simulator]
  end

  subgraph legacy [simulator/]
    REG[Simulated registry]
    DIR[Simulated identity directory]
    MD[Simulated prices]
    EPFR[Simulated EPF scan]
  end

  T -->|HTTPS JSON + bearer| HTTP
  H -->|HTTPS JSON + cookie| HTTP
  SIMUI --> HTTP
  HTTP --> domain
  JOB --> FS
  domain --> CLK
  domain --> ID
  domain --> FS
  domain --> DB
  domain --> EPF
  CLK --> FRZ
  CLK --> MEM
  ID --> IDF
  ID --> MEM
  FS --> CSV
  FS --> MEM
  DB --> PG
  DB --> MEM
  EPF --> EPFS
  CSV <-->|drop / pickup CSV| REG
  IDF <--> DIR
  EPFS --> EPFR
  CSV <--> MD
```

### 2. Runtime shape (demo-adapted integration slide)

```mermaid
flowchart LR
  subgraph client [Client facing]
    TAB[Adviser tablet<br/>Modules 1–5<br/>offline replica + outbox]
    HQ[HQ web<br/>Module 6 + ops + authoring]
  end

  GW[HTTPS JSON surface<br/>apps/api — the slide's gateway]

  subgraph omni [OMNI runtime]
    APP[Use cases]
    PG[(Postgres field ledger)]
    FILES[/data/legacy<br/>inbox · outbox · archive/]
  end

  subgraph sim [Simulated estate — one logical registry]
    R[Unit-holder registry files]
    I[Identity directory]
    P[Price / holding import files]
    E[EPF scan results]
  end

  TAB -->|online: JSON<br/>offline: SQLite outbox| GW
  HQ --> GW
  GW --> APP
  APP --> PG
  APP -->|verify Adviser ID / Investor ID<br/>fail closed| I
  APP -->|push CSV| FILES
  FILES -->|pull CSV| APP
  FILES <--> R
  FILES <--> P
  FILES <--> E
```

**What the slide’s boxes become:**

| Slide box | This programme |
|---|---|
| Tablets | `apps/tablet` |
| API Gateway | Fastify in `apps/api` behind optional Caddy in compose. Not Kong, not AWS. |
| OMNI App + datastore | Domain modules + Postgres |
| Flat files / CSV | `/data/legacy/{outbox,inbox,archive}` |
| Existing registry / identity / EPF | `simulator/` — one logical registry (FR-LEG-05). HQ may *display* separate file kinds; OMNI must not call three APIs. |
| Verify Agent ID / Client ID | `IdentityDirectory.verifyAdviser` / `verifyInvestor` |

**Process count at runtime:** Caddy (optional) + `apps/api` + Postgres + static `apps/hq` + Capacitor/web `apps/tablet`. The simulator is **not** a fourth backend; it is a domain-adjacent module + HQ route `/simulator` (FR-SIM-01) that reads/writes the same folders. A file-watcher inside `apps/api` picks up inbox CSVs.

**Demo load (quantified):**

| Quantity | Seed / target |
|---|---|
| Concurrent reviewers | 1–3 |
| Advisers | 8 (1 default, 1 CPD-blocked, 1 Group Leader, 5 others) |
| Investors house-wide | ~120; default Book **~40** (NFR-04) |
| Funds | 8 (mix of EPF-eligible and not; three risk classes) |
| Seeded historical confirmed Orders | ~50, so MTD ≠ YTD on the tape |
| Live campaigns | 1, with a visible qualification gap for the default Adviser (FR-CAM-03) |
| API | ≪ 50 rps; p95 < 100 ms on seeded data |
| Postgres | < 10k rows |
| Replica open | Book list in < 2 s on the seeded device (NFR-04) |
| CSV files | tens of KB; UTF-8; comma; header row |

### 3. Bounded contexts / module map

Aligned to BRS processes (§6), not only the six UI modules. Each is a **package folder** under `packages/domain/<name>` with a small public surface in `index.ts`.

```mermaid
flowchart TB
  subgraph contexts [Bounded contexts]
    IDCTX[Identity and access]
    BOOKCTX[Book / Investor]
    ORDCTX[Orders]
    CMPCTX[Compliance / CPD / licence]
    CAMCTX[Campaigns]
    COMCTX[House communication]
    LEDCTX[HQ sales ledger / AUA]
    SYNCTX[Sync / offline replica]
    LEGCTX[Legacy file-exchange]
  end

  BOOKCTX --> IDCTX
  ORDCTX --> BOOKCTX
  ORDCTX --> CMPCTX
  ORDCTX --> LEDCTX
  CAMCTX --> LEDCTX
  SYNCTX --> BOOKCTX
  SYNCTX --> ORDCTX
  LEGCTX --> ORDCTX
  LEGCTX --> BOOKCTX
  CMPCTX --> IDCTX
```

| Module | BRS process / UI | Owns | Does not own |
|---|---|---|---|
| **Identity and access** | FR-ID-*, BR-02 | Seeded users, roles, Book scope (BR-01), directory verify | Investor profile fields |
| **Book / Investor** | §6.1 ETB, §6.2 NTB, Module 2 | NTB draft→ETB, documents on the Investor, Book membership | Order state, AUA formula |
| **Orders** | §6.3, BR-06/10/11/12 | Subscribe / Redeem / Switch, idempotency, state machine | Compliance rules (calls the gate), CSV columns |
| **Compliance / CPD / licence** | §6.4, Module 5, BR-03/04/05 | `ComplianceGate`, CPD points, licence expiry, evidence | Whether an Order exists |
| **Campaigns** | §6.5, Module 4, BR-08 | Campaign window + qualification **query** | A private production total |
| **House communication** | §6.6 supporting, Module 1, BO-08 | Announcements, circulars, policy docs, EPF kiosk list | Orders |
| **Sales ledger / AUA** | §6.6, Module 3 + 6, BR-07/08 | Append-only facts; tape; commission derivation | Inventing holdings |
| **Sync / replica** | BO-01, BR-09, FR-OFF-* | Outbox policy, conflict rules, pull cursor | Business validity (re-enters Compliance on apply) |
| **Legacy file-exchange** | BO-04, FR-LEG-* | CSV schemas, export on ops approve, import apply | Calling a registry HTTP API |

UI modules 1–6 are **adapters** over these contexts, not the module map.

### 4. Domain language

Until `docs/domain.md` exists, this is the language. Types live in `packages/domain`. Names are the ubiquitous language of the BRS.

#### Identifiers and money

```ts
type AdviserId = string & { readonly brand: "AdviserId" };
type InvestorId = string & { readonly brand: "InvestorId" };
type FundId = string & { readonly brand: "FundId" };
type OrderId = string & { readonly brand: "OrderId" };
type CampaignId = string & { readonly brand: "CampaignId" };
type BookId = string & { readonly brand: "BookId" }; // 1:1 with AdviserId in this programme

/** Integer sen. RM 10.50 = 1050. Never number-as-ringgit. BR-13. */
type Sen = number & { readonly brand: "Sen" };

type CalendarDate = string & { readonly brand: "CalendarDate" }; // "2026-08-25"
type Instant = string & { readonly brand: "Instant" };           // ISO-8601

type Region = "klang_valley" | "northern" | "east_malaysia" | "southern";
type RiskClass = "conservative" | "moderate" | "growth";
type SourceOfFunds = "cash" | "epf"; // BR-10
type OrderKind = "subscribe" | "redeem" | "switch"; // BR-11

const FROZEN_TODAY: CalendarDate = "2026-08-25" as CalendarDate;
const TIMEZONE = "Asia/Kuala_Lumpur";
const DEMO_CPD_THRESHOLD_POINTS = 8; // YTD vs frozen clock; seed constant
```

#### Aggregates (fields that matter)

| Aggregate | Status / key fields |
|---|---|
| **Adviser** | `id`, `displayName`, `licenceNo`, `licenceExpires: CalendarDate`, `cpdPointsYtd`, `region`, `groupId`, `role` |
| **Investor** | `id`, `displayName`, `icMasked`, `status: ntb \| etb`, `riskClass`, `adviserId` (Book owner), NTB completeness flags, documents |
| **NTB** | state: `draft → submitted → exported_to_legacy → confirmed \| rejected` (FR-INV-04). Confirmed **becomes ETB**. |
| **Book** | The set of Investors whose `adviserId` is this Adviser. Not a separate persisted tree. Group Leader / HQ widen at query time (BR-01). |
| **Fund** | `id`, `code` (monospace in UI, NFR-03), `name`, `riskClass`, `epfEligible`, `minSubscribeSen`, `navSen` (imported, never calculated) |
| **Holding** | `(investorId, fundId) → units, navSen, asOf`. **Imported only** (BR-07). |
| **Order** | see state machine below. Switch carries `fromFundId` + `toFundId` on **one** record (BR-12). |
| **CpdEvidence** | `adviserId`, points claimed, `pending \| accepted`, blob ref |
| **Campaign** | `id`, `name`, window `[start, end]` vs frozen clock, `qualification` rule, reward copy |
| **Announcement** | `kind: announcement \| circular \| newsletter \| policy`, body, `publishedAt`, unread per Adviser |
| **SalesFact** | append-only; see §8 |
| **Document** | Investor-folder or CPD blob; filesystem, not object storage |
| **IdentityRecord** | directory row: Adviser or Investor; the only source of “this ID exists” |
| **LegacyFile** | `kind`, `direction: export \| import`, path, checksum, `receivedAt` |

#### Order state machine (FR-INV-08)

```mermaid
stateDiagram-v2
  [*] --> draft: tablet capture
  draft --> queued_offline: submit while offline
  draft --> submitted: submit while online
  queued_offline --> submitted: sync push ACK
  queued_offline --> held_for_compliance: sync, gate now refuses
  submitted --> exported_to_legacy: ops approve (CSV drop)
  submitted --> rejected: ops reject
  held_for_compliance --> exported_to_legacy: ops override after CPD/licence repaired
  held_for_compliance --> rejected: ops reject
  exported_to_legacy --> confirmed: simulator confirm + import applied
  exported_to_legacy --> rejected: simulator reject
  confirmed --> [*]
  rejected --> [*]
```

Invariants:

- After `submitted`, the Adviser cannot mutate the Order; they pull state (BR-09).
- `held_for_compliance` is the FR-OFF-06 landing: an Order queued offline when the Adviser was licensed, applied when they are not, is **not** silently confirmed.
- Registry never creates field Orders (BR-06). Imports may confirm/reject and upsert holdings; they do not insert a new OMNI Order.

### 5. Deep modules — critical interfaces

These are the public surfaces. Error modes are part of the interface. Implementations live behind them.

#### 5.1 Clock

```ts
interface Clock {
  /** Demonstration instant; FrozenClock always returns 2026-08-25T00:00:00+08:00. */
  now(): Instant;
  today(): CalendarDate;
  startOfMonth(d: CalendarDate): CalendarDate;
  startOfYear(d: CalendarDate): CalendarDate;
}
```

Config: none at runtime. Performance: trivial. Tests inject `MutableClock`.

#### 5.2 Identity verify (BR-02, FR-ID-02)

```ts
type VerifyFailure = "unknown_id" | "directory_unavailable";

type VerifyResult<T> =
  | { known: true; record: T }
  | { known: false; reason: VerifyFailure };

interface IdentityDirectory {
  verifyAdviser(id: AdviserId): Promise<VerifyResult<AdviserIdentity>>;
  verifyInvestor(id: InvestorId): Promise<VerifyResult<InvestorIdentity>>;
}
```

**Invariants:** Unknown **or** directory unavailable → `known: false`. Callers **fail closed** — they do not transact. There is no “best-effort allow”. The simulator can toggle directory availability so a reviewer sees the closed door (FR-LEG-04 analogue for identity).

**Performance:** seed is hundreds of rows; a linear scan is acceptable; Postgres adapter may index `id`.

#### 5.3 Compliance gate (BR-01..05, BR-10..13, FR-CPD-06, FR-INV-09)

One function. Depth lives here. `PlaceOrder` calls this; the HTTP adapter does not.

```ts
type GateAction = "subscribe" | "redeem" | "switch";

type ComplianceDenial =
  | { code: "UNKNOWN_ADVISER" }             // BR-02
  | { code: "UNKNOWN_INVESTOR" }            // BR-02
  | { code: "NOT_IN_BOOK" }                 // BR-01
  | { code: "LICENCE_EXPIRED" }             // BR-03
  | { code: "CPD_BELOW_THRESHOLD" }         // BR-03
  | { code: "EPF_FUND_NOT_ELIGIBLE" }       // BR-04
  | { code: "EPF_DOCS_INCOMPLETE" }         // BR-04
  | { code: "NTB_CANNOT_REDEEM_OR_SWITCH" } // BR-05
  | { code: "NTB_INCOMPLETE" }              // BR-05 subscribe requires complete NTB
  | { code: "UNSUPPORTED_SOURCE_OF_FUNDS" }// BR-10
  | { code: "UNSUPPORTED_ORDER_KIND" }     // BR-11
  | { code: "SWITCH_REQUIRES_BOTH_LEGS" }  // BR-12
  | { code: "CURRENCY_NOT_RINGGIT" }       // BR-13
  | { code: "BELOW_MINIMUM" }
  | { code: "RISK_MISMATCH" };             // Fund risk vs Investor riskClass

type ComplianceDecision =
  | { allow: true }
  | { allow: false; denials: ComplianceDenial[] }; // name every failed rule (FR-INV-09)

interface ComplianceGate {
  inspect(input: {
    actor: Actor;                 // Adviser | GroupLeader | ...
    adviser: Adviser;             // whose licence/CPD is checked
    investor: Investor;
    fund?: Fund;                  // subscribe / redeem
    fromFund?: Fund;              // switch
    toFund?: Fund;                // switch
    action: GateAction;
    sourceOfFunds?: SourceOfFunds;
    amountSen?: Sen;
    clock: Clock;
    identities: {
      adviser: VerifyResult<AdviserIdentity>;
      investor: VerifyResult<InvestorIdentity>;
    };
  }): ComplianceDecision;
}
```

**BR-03 split:** `subscribe` is refused on expired licence or CPD `< DEMO_CPD_THRESHOLD_POINTS`. `redeem` of an existing Holding is allowed so the Investor is not trapped. `switch` follows subscribe (it is a new purchase of the to-Fund) — refuse on the same CPD/licence grounds.

**Actor scope (BR-01):** Adviser → own Book; Group Leader → group Adviser IDs; HQ roles do not place field Orders in this programme (FRS permissions).

#### 5.4 Order placement (BR-06, BR-09, FR-OFF-05)

```ts
type PlaceOrderCommand = {
  idempotencyKey: string;         // client-generated UUID; unique per Adviser
  adviserId: AdviserId;
  investorId: InvestorId;
  kind: OrderKind;
  sourceOfFunds: SourceOfFunds;   // required for subscribe; ignored for redeem
  fundId?: FundId;
  fromFundId?: FundId;
  toFundId?: FundId;
  amountSen?: Sen;                // subscribe (and redeem-by-amount)
  units?: string;                 // decimal string for redeem/switch; never float
  capturedOffline: boolean;
};

type PlaceOrderError =
  | ComplianceDenial
  | { code: "DUPLICATE_IDEMPOTENCY_KEY"; existingOrderId: OrderId }
  | { code: "HOLDING_INSUFFICIENT" };

type PlaceOrderResult =
  | { ok: true; order: Order }
  | { ok: false; error: PlaceOrderError };

interface PlaceOrder {
  execute(cmd: PlaceOrderCommand): Promise<PlaceOrderResult>;
}
```

**Ordering:** verify identities → load Book/Fund/Holding → `ComplianceGate.inspect` → persist Order (`submitted` if online path, `queued_offline` is a tablet-side state; the server sees `submitted` or, on sync-time gate failure, `held_for_compliance`) → **do not** write CSV here (ops approve does).

**Idempotency (FR-OFF-05):** the unique key is `(adviserId, idempotencyKey)`. A retry returns the existing Order, not a second one. This is the interface the tablet outbox relies on.

#### 5.5 Sync (BO-01, BR-09, FR-OFF-03..06)

```ts
type OutboxKind = "ntb_upsert" | "ntb_submit" | "place_order" | "cpd_upload_meta";

type OutboxItem = {
  clientItemId: string;           // tablet primary key; also the idempotency key
  kind: OutboxKind;
  payload: unknown;               // command matching the kind
  capturedAt: Instant;            // still interpreted against FrozenClock for "today"
};

type PushAck =
  | { clientItemId: string; status: "applied"; serverIds: Record<string, string> }
  | { clientItemId: string; status: "held_for_compliance"; orderId: OrderId; denials: ComplianceDenial[] }
  | { clientItemId: string; status: "rejected"; error: PlaceOrderError | NtbError };

interface SyncPush {
  /** FIFO: tablet sends the outbox in capture order. Server applies in that order. */
  push(actor: Actor, items: OutboxItem[]): Promise<PushAck[]>;
}

type ReplicaCursor = { bookRevision: number; masterRevision: number };

type PullBatch = {
  cursor: ReplicaCursor;
  investors: Investor[];
  orders: Order[];
  holdings: Holding[];
  funds: Fund[];            // HQ master — prices win (BR-09)
  campaigns: Campaign[];    // HQ master wins
  adviser: Adviser;         // licence + CPD win
  announcements: Announcement[];
  documents: DocumentMeta[];
};

interface SyncPull {
  pull(actor: Actor, cursor: ReplicaCursor): Promise<PullBatch>;
}
```

**Conflict rules (the interface):**

| Record | Until submit | After submit |
|---|---|---|
| NTB draft fields | Adviser-authoritative. Server stores the draft; HQ does not overwrite in-progress drafts (BR-09, FR-OFF-04). | Server state machine owns it. Client replaces local copy from pull. |
| Order | Local `draft` / `queued_offline` only on device. | Server owns state. |
| Prices, campaigns, licence, CPD | n/a (read-only on tablet) | **HQ always wins** on pull. Device clock does not. |
| Holdings | n/a | Import applied on server, then pulled. |

**Clock on the device:** UI “today / remaining campaign days / CPD” uses the injected FrozenClock, not the iPad’s wall clock. The iPad may be in 2026 or 2027; the demonstration does not care.

**Session offline (FR-ID-04):** the replica and a signed-in actor blob sit on disk. Opening the Book does not require a round-trip.

#### 5.6 Registry export / import — the file seam (BR-06, BR-07, FR-LEG-01..05)

This is deliberately **not** a registry RPC.

```ts
type ExportKind = "ntb" | "order";
type ImportKind = "holdings" | "prices" | "confirmations" | "identity_refresh";

type ExportFile = {
  kind: ExportKind;
  fileName: string;          // e.g. 20260825T000000Z-order-<orderId>.csv
  csv: string;               // UTF-8, header row
};

type ImportFile = {
  kind: ImportKind;
  fileName: string;
  csv: string;
};

interface LegacyFileSeam {
  dropExport(file: ExportFile): Promise<void>;     // write data/legacy/outbox
  pickupImports(): Promise<ImportFile[]>;          // read data/legacy/inbox, move to archive after apply
}

type ApplyImportResult =
  | { ok: true; applied: number }
  | { ok: false; code: "MALFORMED_CSV" | "UNKNOWN_OMNI_ID" | "CURRENCY_NOT_RINGGIT" };

interface ApplyLegacyImport {
  apply(file: ImportFile): Promise<ApplyImportResult>;
}
```

**When a CSV is dropped:** ops **approve** (FR-OPS-02) moves NTB/Order to `exported_to_legacy` and calls `dropExport`. The tablet never writes CSV.

**CSV schemas (column order is the interface):**

`order` export:

```
omni_order_id,kind,source_of_funds,adviser_id,investor_id,fund_id,from_fund_id,to_fund_id,amount_sen,units,captured_at
```

`ntb` export:

```
omni_investor_id,adviser_id,display_name,ic_masked,risk_class,region,submitted_at
```

`holdings` import:

```
omni_investor_id,fund_id,units,nav_sen,as_of
```

`prices` import:

```
fund_id,nav_sen,as_of
```

`confirmations` import:

```
kind,omni_id,registry_id,result,reason
```

`result` is `confirmed` or `rejected`. Applying a confirmation is the **only** transition `exported_to_legacy → confirmed | rejected`. Applying holdings upserts `Holding` rows and appends `holding_upserted` facts.

**Simulator operator interface** (HQ, FR-SIM-01/02): list outbox files, confirm (writes a confirmation + a holdings or identity confirmation into inbox), reject (confirmation with reason), toggle “legacy connectivity” (FR-LEG-04) so dropExport fails visibly without wiping the tablet replica, show last identity-verify results.

#### 5.7 Sales ledger (BR-07, BR-08, FR-HQ-06)

```ts
type SalesFact =
  | {
      type: "order_confirmed";
      orderId: OrderId;
      kind: OrderKind;
      amountSen: Sen;          // subscribe: amount; redeem: amount; switch: to-leg amount
      adviserId: AdviserId;
      region: Region;
      investorId: InvestorId;
      at: Instant;
    }
  | {
      type: "holding_upserted";
      investorId: InvestorId;
      fundId: FundId;
      units: string;
      navSen: Sen;
      region: Region;
      at: Instant;
    };

type TapeWindow = { salesSen: Sen; redemptionSen: Sen; auaSen: Sen };

type NationalTape = {
  day: TapeWindow;
  mtd: TapeWindow;
  ytd: TapeWindow;
};

interface SalesLedger {
  append(fact: SalesFact): Promise<void>;
  nationalTape(clock: Clock): Promise<NationalTape>;
  regionTape(region: Region, clock: Clock): Promise<NationalTape>;
  adviserProduction(adviserId: AdviserId, clock: Clock): Promise<TapeWindow>;
  /** Campaign qualification reads THIS, not a campaign_progress column. */
  productionInWindow(adviserId: AdviserId, from: CalendarDate, to: CalendarDate): Promise<Sen>;
}
```

**Honesty rules:**

- `salesSen` = sum of `order_confirmed` where `kind = subscribe` in the window (frozen clock).
- `redemptionSen` = sum of `order_confirmed` where `kind = redeem` in the window.
- Switch does not count as new sales **or** redemption for the tape (it is a movement). Campaign rules that want “production” specify subscribe-only in the campaign record.
- `auaSen` = Σ `units × navSen` over the **latest** `holding_upserted` per `(investorId, fundId)`. It is a **stock**. On a frozen single-day clock, day/MTD/YTD AUA are the same snapshot. We do **not** invent a historical AUA series.
- Campaign qualification: `productionInWindow(adviser, campaign.start, campaign.end)` compared to the campaign’s threshold. Screens display that number.
- Commission statement (FR-SAL-05, Could): `floor(subscribe facts in period × DEMO_COMMISSION_BPS / 10_000)` with `DEMO_COMMISSION_BPS = 100` (1%). Derived at read time. Printed as a contract note (NFR-08), not a dashboard card.

If Module 6 and Module 3 ever disagree, the bug is in a screen that did not call `SalesLedger`.

### 6. Offline-first sync (first-class)

```mermaid
sequenceDiagram
  actor Adviser
  participant Tablet
  participant Outbox
  participant API
  participant Gate as ComplianceGate
  participant Ledger as Postgres
  participant Ops as HQ ops
  participant Seam as CSV outbox
  participant Sim as Simulator

  Adviser->>Tablet: login (replica already on disk)
  Note over Tablet: strip: offline
  Adviser->>Tablet: NTB draft + Subscribe
  Tablet->>Outbox: ntb_upsert, ntb_submit, place_order
  Note over Tablet: Order state queued_offline
  Adviser->>Tablet: network returns
  Tablet->>API: SyncPush FIFO
  API->>Gate: inspect
  alt still allowed
    API->>Ledger: Order submitted
    API-->>Tablet: applied
  else licence/CPD now fails
    API->>Ledger: held_for_compliance
    API-->>Tablet: held_for_compliance + denials
  end
  Tablet->>API: SyncPull (HQ master wins)
  Ops->>Ledger: approve
  Ledger->>Seam: dropExport order CSV
  Sim->>Seam: operator confirm → confirmation + holdings CSV in inbox
  API->>Ledger: apply import; append facts
  Note over Ledger: sales tape moves on confirm; AUA moves on holding import
```

Tablet modules:

| Tablet module | Storage |
|---|---|
| Replica | SQLite tables mirroring Investor, Order, Holding, Fund, Campaign, Adviser, Announcement |
| Outbox | SQLite `outbox(client_item_id, kind, payload_json, captured_at, acked)` |
| Session | Encrypted preferences blob: actor, bearer, FrozenClock constant |
| Blobs | Capacitor filesystem for NTB photos / CPD evidence; uploaded on push when online |

**UI contract (FR-OFF-01):** a strip that does not scroll away shows `offline | online | syncing`. Offline is a state, not a toast.

**One Adviser, one tablet replica** (BRS assumption). We do not merge two devices.

### 7. How HQ dashboards stay honest

```mermaid
flowchart LR
  O[Confirmed Order] --> F1[fact: order_confirmed]
  I[Holdings CSV import] --> F2[fact: holding_upserted]
  F1 --> L[SalesLedger]
  F2 --> L
  L --> T[Module 6 tape]
  L --> S[Module 3 personal / group production]
  L --> C[Campaign qualification / achievers]
  L --> N[Commission statement]
```

**Forbidden:**

- Writing a number into `hq_snapshot.national_sales`.
- Campaign module incrementing `campaigns.progress_sen` on Order confirm.
- Computing AUA from Order amounts (Orders are not holdings).
- A UI helper that sums “what I think I sold this session”.

**Required test:** UC-05 / FR-HQ-06 — confirm a Subscribe of RM X; `nationalTape().day.salesSen` increases by X sen; Module 6 and `SalesLedger.nationalTape` are the same function result. A nightly (or CI) assertion `tape === ledgerQuery` is part of the acceptance spine.

### 8. Proposed stack

| Layer | Choice | Why |
|---|---|---|
| Language | TypeScript 5.x, `"strict": true` | Sketches in this document are the code. One language for domain, API, both UIs, simulator. |
| Node | 22 LTS | Native fetch, decent sqlite/test story. |
| Workspaces | pnpm | Fast, strict `workspace:` protocol. |
| HTTP | Fastify 5 | Thin inbound adapter. |
| Validation at edge | Zod | JSON → `PlaceOrderCommand` only at HTTP. Domain uses branded types. |
| SQL | Postgres 16 + Drizzle | Field ledger. Drizzle SQL is reviewable; no generated client model. |
| Migrations | Drizzle kit | One folder `adapters/postgres/migrations`. |
| Tablet | Vite + React 19 + Capacitor 6 + `@capacitor-community/sqlite` | Offline + camera. Landscape tablet only. |
| HQ | Vite + React 19 | Desktop-first SPA, same origin as API in compose. |
| Tokens | `packages/tokens` (ink, ledger green, paper, rule) | NFR-05. |
| Auth | Seeded argon2 hashes; HQ cookie (`httpOnly`, `SameSite=Lax`); tablet bearer | FR-ID-01. |
| Files | Local disk `/data` | CSV seam + document blobs. |
| Tests | Vitest (domain, adapters), Playwright (BRS §8) | Interface = test surface. |
| Run | docker-compose: `postgres`, `api`, `hq`, optional `caddy` | No k8s. |
| Lint | ESLint + a custom `no-date-now` in `packages/domain` | Protect BR-14. |

**Tablet fallback:** if a reviewer cannot sideload Capacitor, `apps/tablet` still runs as a Vite PWA with `sql.js` / IndexedDB. Document the iOS Safari caveat (open-tab persistence only). Capacitor remains the supported demonstration path.

### 9. Repo layout

Paths are the ones to create. Nothing under these exists today except `docs/`.

```
.
├── apps/
│   ├── api/                      # Fastify composition root, HTTP routes, file-watcher
│   ├── tablet/                   # Capacitor + React, replica + outbox
│   └── hq/                       # React SPA: Module 6, ops, authoring, /simulator
├── packages/
│   ├── domain/                   # deep modules; no node:fs, no pg, no react
│   │   ├── clock/
│   │   ├── identity/
│   │   ├── book/
│   │   ├── orders/
│   │   ├── compliance/
│   │   ├── cpd/
│   │   ├── campaign/
│   │   ├── communication/
│   │   ├── ledger/
│   │   ├── sync/
│   │   └── legacy/               # CSV parse/render + apply-import policy (pure)
│   └── tokens/                   # CSS variables: ink, ledger-green, paper, rule
├── adapters/
│   ├── postgres/                 # Drizzle repos satisfying domain ports
│   ├── memory/                   # in-memory repos, clock, files, identity, epf
│   ├── legacy-fs/                # LegacyFileSeam on /data/legacy
│   ├── identity-fs/              # IdentityDirectory on seed + simulator store
│   ├── epf-sim/
│   └── sqlite-replica/           # tablet BookReplica (also used in Node tests)
├── simulator/                    # operator actions: confirm/reject, connectivity toggle
│   ├── registry/
│   ├── identity/
│   ├── prices/
│   └── epf/
├── data/
│   ├── seed/                     # CSV + JSON fixtures (fictional Malaysian-style)
│   └── legacy/
│       ├── inbox/
│       ├── outbox/
│       └── archive/
├── tests/
│   ├── domain/                   # Vitest; memory adapters
│   ├── adapters/                 # filesystem + postgres integration
│   └── acceptance/               # Playwright: BRS §8, UC-01..05
├── docs/
│   ├── brs.md
│   ├── frs.md
│   ├── architecture.md           # this document
│   └── domain.md                 # to be extracted (see PR plan)
├── docker-compose.yml
├── pnpm-workspace.yaml
├── package.json
└── README.md                     # seeded logins (NFR-07)
```

**Import rule:** `packages/domain` imports nothing from `apps/`, `adapters/`, or `simulator/`. `apps/api` is the only composition root for the server. `apps/tablet` composes `sqlite-replica` + HTTP client.

### 10. HTTP surface (inbound adapter)

JSON at the edge maps to the commands above. No parallel DTO vocabulary.

| Method | Path | Actor | Command / query |
|---|---|---|---|
| POST | `/auth/login` | public | seeded credentials → cookie or bearer |
| POST | `/auth/logout` | any | |
| GET | `/me` | any | actor + CPD + licence vs FrozenClock |
| GET | `/book` | Adviser / Group Leader | Investors in scope |
| GET | `/investors/:id` | Book scope | profile, holdings, orders, documents |
| POST | `/investors/ntb` | Adviser | create/update draft (Adviser-authoritative) |
| POST | `/investors/:id/submit` | Adviser | NTB submit |
| POST | `/orders` | Adviser | `PlaceOrder` |
| POST | `/sync/push` | Adviser | `SyncPush` |
| GET | `/sync/pull` | Adviser | `SyncPull` |
| GET | `/campaigns` | Adviser / HQ | list + qualification from ledger |
| GET | `/cpd` | Adviser / Group Leader | points, evidence, training calendar |
| POST | `/cpd/evidence` | Adviser | upload |
| GET | `/announcements` | Adviser | |
| GET | `/resources/epf-kiosks` | Adviser | static seed, no map billing (FR-COM-05) |
| GET | `/hq/tape` | HQ roles | `SalesLedger.nationalTape` |
| GET | `/hq/tape/regions/:region` | HQ roles | |
| GET | `/hq/ops/queue` | branch_ops / hq_exec | submitted NTBs + Orders |
| POST | `/hq/ops/orders/:id/approve` | branch_ops / hq_exec | export CSV |
| POST | `/hq/ops/orders/:id/reject` | branch_ops / hq_exec | reason |
| POST | `/hq/ops/ntb/:id/approve` | branch_ops / hq_exec | export CSV |
| GET | `/simulator/files` | branch_ops / hq_exec | FR-SIM-01 |
| POST | `/simulator/files/:name/confirm` | branch_ops / hq_exec | FR-SIM-02 |
| POST | `/simulator/files/:name/reject` | branch_ops / hq_exec | |
| POST | `/simulator/connectivity` | branch_ops / hq_exec | toggle FR-LEG-04 |
| GET | `/health` | public | `{ clock: "2026-08-25", postgres: "ok" }` |

Errors: HTTP 422 with `{ code, denials? }` using the same `ComplianceDenial.code` strings the tablet already knows. No generic “Forbidden” for a CPD failure (BRS §8 step 4).

### 11. Composition root

`apps/api/src/main.ts` (sketch):

```ts
const clock: Clock = FrozenClock.of("2026-08-25", "Asia/Kuala_Lumpur");
const identity: IdentityDirectory = IdentityFs.create("/data/seed/identity.csv");
const files: LegacyFileSeam = LegacyFs.create("/data/legacy");
const db = Postgres.create(process.env.DATABASE_URL);
const gate: ComplianceGate = ComplianceGate.create(); // pure
const ledger: SalesLedger = db.salesLedger;
const placeOrder = PlaceOrder.create({ clock, identity, gate, orders: db.orders, books: db.books, funds: db.funds, ledger });
const syncPush = SyncPush.create({ placeOrder, ntb: db.investors, gate, identity, clock });
// Fastify plugins receive placeOrder / syncPush, not db.
```

Tests construct the same graph with `adapters/memory`.

### 12. Seed (fictional, original branding)

Printed on the login screen and README (NFR-07). Passwords are demo-only.

| Login | Role | Purpose |
|---|---|---|
| `adviser.amin` | adviser | Spine: healthy CPD, ~40 Investors, campaign gap |
| `adviser.blocked` | adviser | UC-04: CPD below 8 or licence expired vs 2026-08-25 |
| `leader.nora` | group_leader | Group production + group CPD |
| `ops.branch` | branch_ops | Ops queue + simulator |
| `hq.exec` | hq_exec | Module 6 tape |
| `hq.campaign` | campaign_admin | Authoring |

Funds (examples): `MI-CASH`, `MI-BOND`, `MI-BAL`, `MI-EQ`, `MI-EQG`, plus three EPF-eligible money-market / bond funds. Investors: mixed NTB/ETB, masked ICs, Klang Valley / Northern / East Malaysia. One live campaign “Merdeka Book Build” closing after the frozen date so remaining days is visible.

No live PII. Malaysian-style names and ICs are invented.

---

## API / Interface Changes

Greenfield — there is no current API. The table in §10 **is** the first public surface. Compatibility rules from day one:

- Idempotent POST `/orders` and `/sync/push` (same `idempotencyKey` / `clientItemId`).
- Pull is snapshot-by-revision, not a long-lived websocket.
- CSV column names are versioned by **file kind**, not by a schema registry. Adding a column is additive; parsers ignore unknown columns; missing required columns → `MALFORMED_CSV`.

---

## Data Model Changes

Greenfield. Postgres is the system of record for field activity. Ringgit = `BIGINT` sen. Units = `NUMERIC(20,8)` stored as string in the domain.

### Relational sketch

```mermaid
erDiagram
  advisers ||--o{ investors : book
  advisers ||--o{ orders : places
  advisers ||--o{ cpd_evidence : uploads
  investors ||--o{ orders : subject
  investors ||--o{ holdings : holds
  investors ||--o{ documents : files
  funds ||--o{ holdings : priced
  funds ||--o{ orders : target
  orders ||--o{ sales_facts : confirms
  holdings ||--o{ sales_facts : upserts
  campaigns ||--o{ campaign_rules : qualifies_via_ledger
  announcements ||--o{ announcement_reads : unread

  advisers {
    text id PK
    text display_name
    text licence_no
    date licence_expires
    int cpd_points_ytd
    text region
    text group_id
    text role
  }
  investors {
    text id PK
    text adviser_id FK
    text display_name
    text ic_masked
    text status
    text risk_class
    text ntb_state
  }
  funds {
    text id PK
    text code
    boolean epf_eligible
    bigint min_subscribe_sen
    bigint nav_sen
    date nav_as_of
  }
  orders {
    text id PK
    text idempotency_key
    text kind
    text source_of_funds
    text state
    text adviser_id FK
    text investor_id FK
    text fund_id
    text from_fund_id
    text to_fund_id
    bigint amount_sen
    numeric units
  }
  holdings {
    text investor_id
    text fund_id
    numeric units
    bigint nav_sen
    date as_of
  }
  sales_facts {
    bigserial id PK
    text type
    jsonb body
    timestamptz at
  }
```

Unique: `orders (adviser_id, idempotency_key)`. Holdings primary key `(investor_id, fund_id)`.

### What is *not* a table

- `dashboard_totals`, `campaign_progress`, `aua_cache` — computed.
- `switch_legs` as two Orders — one `orders` row with both fund columns.
- A third source-of-funds enum value.

### Migration strategy

Drizzle migrations from empty. Seed is a command `pnpm seed` loading `data/seed/*` and writing identity CSV the simulator also reads. No production data to migrate. If a migration is wrong, drop the demo volume.

### Tablet replica

Same fields, SQLite. Plus `outbox` and `replica_cursor`. Not a second source of truth: after ACK, the server row wins except for unsubmitted drafts.

### Document blobs

`data/blobs/{cpd,ntb,policy}/<id>` on the API disk. Metadata in `documents`. Tablet keeps a local copy for offline NTB photos until push.

---

## Alternatives Considered

### A1. Microservice mesh (orders, campaigns, identity, registry-adapter as four deploys)

- **Pros:** Matches a bank org chart; independent scale.
- **Cons:** Campaign qualification **must** read the sales ledger (BR-08). Split hosts create the exact private-total bug we are forbidding. Demo load is one reviewer. Operational cost dominates.
- **Verdict:** Rejected (KD-01).

### A2. OMNI as a cache/API façade over a “registry HTTP”

- **Pros:** Fewer files; looks modern.
- **Cons:** Falsifies BO-04 and the BRS constraint that file exchange is the connectivity type. The reviewer would not see an export file (BRS §8 step 2).
- **Verdict:** Rejected (KD-09).

### A3. PWA-only tablet (no Capacitor)

- **Pros:** Zero sideload; `https://tablet` in Safari.
- **Cons:** iOS Safari evicts service workers and IndexedDB under pressure; camera + file UX is poorer; airplane-mode demo is the spine (UC-01).
- **Verdict:** Capacitor is default; PWA is a documented fallback (KD-04). Left as an Open Question only for reviewer device constraints.

### A4. NestJS + Prisma + CQRS/event-sourcing for the ledger

- **Pros:** Familiar to some teams; events sound like “facts”.
- **Cons:** Prisma is a second domain. Nest modules fight the two-adapter rule (every provider becomes a fake port). Event-sourcing is overkill: we need **append-only facts we query**, not replay/projections infrastructure.
- **Verdict:** Fastify + Drizzle + a `sales_facts` table (KD-05, KD-08).

### A5. Shared React component library for tablet + HQ

- **Pros:** Faster chrome.
- **Cons:** NFR-05 forbids it. Offline replica, landscape tablet chrome, and desktop Module 6 choropleth are different problems. Share tokens, not components.
- **Verdict:** Rejected.

### A6. SQLite as the server ledger

- **Pros:** Even less ops; one file to copy.
- **Cons:** The integration slide has a datastore **and** a file seam; collapsing both into one file hides BO-04. HQ concurrent ops + file watcher + tablet sync is a better fit for Postgres at negligible cost in compose.
- **Verdict:** Postgres for OMNI; SQLite for the tablet replica only.

---

## Security & Privacy Considerations

Honest for a **demonstration**, not a bank go-live.

| Topic | Approach |
|---|---|
| Auth | Seeded users only. Passwords on the login screen (NFR-07). argon2 hashes in seed. No self-registration. |
| Session | HQ: `httpOnly` cookie, `SameSite=Lax`, same-origin in compose. Tablet: bearer in the Capacitor secure storage, presented on each online call. Offline session is local (FR-ID-04). |
| Authorisation | Book scope in domain (BR-01), not only in React routers. HQ routes check role (FRS §11). |
| Identity | Fail closed (BR-02). Simulator toggle “directory unavailable” must refuse trades. |
| PII | Fictional names and ICs. Masked IC in UI (NFR-03). No production extracts. |
| Documents | Local disk; no outbound OCR/LLM. NTB photos stay on device until sync. |
| CSV seam | Unsigned files on a local volume. Acceptable because the seam **is** the attack surface we are demonstrating, not a production SFTP with PGP. Do not pretend otherwise. |
| Secrets | `DATABASE_URL` in compose env. No cloud keys. |
| Branding | Original names only (NFR-06). A CI grep rejects the source-slide house marks in `apps/` and `packages/`. |
| Threat model (demo) | Reviewer on the LAN; no public internet exposure required. If compose ports bind `127.0.0.1`, that is enough. |
| What we are **not** claiming | Pentest, SOC2, encryption-at-rest theatre, WAF, vault. |

---

## Observability

Demo-scale, still disciplined.

| Signal | What |
|---|---|
| Logs | pino JSON: `requestId`, `actorId`, `orderId`, `clientItemId`, `legacyFileName`. Never raw IC. |
| Health | `GET /health` includes frozen clock date (a wrong clock is a production incident for this demo). |
| Metrics (in-process counters, log them) | `orders_placed`, `orders_held_for_compliance`, `sync_push_items`, `csv_exports`, `csv_imports_applied`, `identity_fail_closed`. No Prometheus requirement. |
| Honesty check | `tests/acceptance/tape-matches-ledger.spec.ts` and a boot warning if seed tape ≠ query. |
| Alerting | None. The reviewer is watching `/simulator`. |

---

## Rollout Plan

There is no production. The environment **is** `docker-compose up`.

| Stage | What ships | Flag / switch |
|---|---|---|
| Spine | Auth, Book, NTB, Order, Compliance, ledger, CSV, simulator, HQ ops + tape, tablet offline | none — this is the programme |
| Module coverage | Campaigns, CPD UI, announcements, EPF kiosks | none once spine is green |
| Stretch | Birthday/client-care (FR-CAM-06), commission note (FR-SAL-05), rules-based three-Fund rec (FR-INV-12) | `DEMO_STRETCH=1` env, default off |

**Rollback:** `git revert` the PR; `docker compose down -v` drops the volume. No dual-write period.

**Feature flags:** only the stretch items. Do not flag BR-03 — a blocked Subscribe is the spine (FR-CPD-06 is Must).

---

## Test Strategy

**The interface is the test surface.** If a rule is not visible on `ComplianceGate` / `PlaceOrder` / `SalesLedger` / `LegacyFileSeam`, it is not a rule.

| Layer | How | Adapter |
|---|---|---|
| Domain (BR-01..14) | Vitest, one file per rule (`br-03-cpd-blocks-subscribe.test.ts`) | `adapters/memory` |
| CSV seam | Vitest: drop a fixture, parse, apply | `adapters/memory` files + `adapters/legacy-fs` tmpdir |
| Identity fail-closed | Directory empty / toggled unavailable | memory |
| Sync idempotency | Push the same `clientItemId` twice | memory |
| Postgres mapping | Testcontainers or compose Postgres | `adapters/postgres` |
| Acceptance spine | Playwright against compose | real HTTP + real files |

**Acceptance spine = BRS §8 / FRS UC-01..05**, in `tests/acceptance/spine.spec.ts`:

1. Login `adviser.amin` on tablet, go offline, register NTB, queue Subscribe.
2. Restore network. HQ ops sees the Order. Simulator lists an export after approve.
3. Ops + simulator confirm. Tape sales increase by the Order amount; AUA increases after holding import; Book shows confirmed Order then Holding.
4. Login `adviser.blocked`, attempt Subscribe — refused with `CPD_BELOW_THRESHOLD` or `LICENCE_EXPIRED`, not a generic error. Redeem still offered.
5. Module 6 figures `=== SalesLedger.nationalTape(FrozenClock)` for 2026-08-25.

Do not test React internals of the gate. Drive the gate through its interface; drive the tablet through the strip and the Book.

---

## Risks

| ID | Risk | Severity | Mitigation |
|---|---|---|---|
| R-01 | Screens compute private totals (campaign vs tape vs commission) | **High** — fails BR-08 in the review | No progress tables; qualification is `SalesLedger.productionInWindow`; UC-05 in CI |
| R-02 | Offline treated as error toast; replica missing | **High** — fails BO-01 | Capacitor SQLite; FR-OFF-01 strip; UC-01 first Playwright spec |
| R-03 | Someone adds `RegistryHttpClient` | **High** — falsifies BO-04 | Port is `LegacyFileSeam` only; simulator UI is Must; PR review rejects HTTP to “registry” |
| R-04 | `Date.now()` leaks into MTD/YTD/CPD | **Medium** | FrozenClock; ESLint `no-date-now` in domain; `/health` prints the clock |
| R-05 | Duplicate Orders on retry | **Medium** | `(adviser_id, idempotency_key)` unique; FR-OFF-05 tests |
| R-06 | Queued-offline Order silently confirms after licence lapse | **Medium** | FR-OFF-06 → `held_for_compliance`; gate re-run on push |
| R-07 | AUA invented from Order amounts | **Medium** | Holdings import only; KD-12; simulator confirm writes holdings CSV |
| R-08 | iOS PWA fallback loses the replica | **Medium** | Capacitor is the supported path; README states the caveat |
| R-09 | Scope creep: public portal, live EPF, LLM advice | **Low/Medium** | Non-goals table; FRS §15 |
| R-10 | DTO layer cake slows the spine | **Medium** | KD-02; commands are the HTTP body after Zod |
| R-11 | Seeded passwords in git | **Low** (demo) | Documented; fictional users; bind compose to localhost |
| R-12 | Choropleth / Module 6 chrome delays the ledger | **Low** | PR plan ships tape as a query before the map (FR-HQ-01 Must, FR-HQ-02 Should) |

---

## PR Plan

Each PR is independently reviewable. Domain and seams precede chrome. Titles are the PR titles.

### PR-01 — Monorepo scaffold

- **Affects:** `package.json`, `pnpm-workspace.yaml`, `tsconfig.base.json`, `docker-compose.yml` (Postgres 16), empty `apps/*`, `packages/domain`, `packages/tokens`, `README.md` (structure + “no app yet”).
- **Depends on:** none.
- **Changes:** workspaces, Node 22 engine, compose healthcheck, `.gitignore` for `/data/legacy/**` except `.gitkeep`. Tokens: ink, ledger green, paper, rule as CSS variables.

### PR-02 — Clock, money, identifiers

- **Affects:** `packages/domain/clock`, `packages/domain/money`, Vitest.
- **Depends on:** PR-01.
- **Changes:** `FrozenClock`, `MutableClock`, `Sen` arithmetic, calendar helpers in `Asia/Kuala_Lumpur`. Tests: today is always 2026-08-25 unless the mutable clock is set. ESLint `no-date-now` for `packages/domain`.

### PR-03 — Identity directory seam

- **Affects:** `packages/domain/identity`, `adapters/memory`, `adapters/identity-fs`, `data/seed/identity.csv`, tests.
- **Depends on:** PR-02.
- **Changes:** `IdentityDirectory` interface; in-memory + file adapters; fail-closed on unknown and on unavailable; seed of Advisers and Investors.

### PR-04 — Compliance gate (BR-01..05, 10–13, FR-CPD-06)

- **Affects:** `packages/domain/compliance`, `packages/domain/cpd` (threshold constant), fixtures, Vitest per BR-id.
- **Depends on:** PR-03.
- **Changes:** `ComplianceGate.inspect` with named denials. Redeem allowed when Subscribe is not. No I/O.

### PR-05 — Book / Investor / NTB state machine

- **Affects:** `packages/domain/book`, in-memory `InvestorRepository`, tests for FR-INV-04 and BR-05.
- **Depends on:** PR-04.
- **Changes:** NTB `draft → submitted → exported_to_legacy → confirmed|rejected`; completeness predicate; Book scope query (BR-01).

### PR-06 — Orders: PlaceOrder, Switch-as-one, idempotency

- **Affects:** `packages/domain/orders`, in-memory `OrderRepository`, tests FR-INV-08/10, FR-OFF-05.
- **Depends on:** PR-05.
- **Changes:** `PlaceOrder.execute`; unique `(adviserId, idempotencyKey)`; Switch requires both legs; does not write CSV.

### PR-07 — Sales ledger facts and tape

- **Affects:** `packages/domain/ledger`, tests BR-07/08, FR-HQ-06.
- **Depends on:** PR-06.
- **Changes:** `append`, `nationalTape`, `regionTape`, `productionInWindow`. AUA from holdings facts only. No cache table.

### PR-08 — Legacy CSV seam + simulator (headless)

- **Affects:** `packages/domain/legacy` (parse/render), `adapters/legacy-fs`, `adapters/memory` files, `simulator/`, `data/legacy/*`, Vitest on schemas.
- **Depends on:** PR-06, PR-07.
- **Changes:** `dropExport` / `pickupImports`; confirm produces confirmation + holdings import (FR-SIM-02); connectivity toggle (FR-LEG-04); EPF scan adapter (pass/fail script). **No UI yet.**

### PR-09 — Postgres adapters + seed command

- **Affects:** `adapters/postgres`, migrations, `pnpm seed`, compose.
- **Depends on:** PR-07, PR-08.
- **Changes:** Drizzle tables as in Data Model; repositories satisfy the same ports as memory; seed logins, ~40 Investors, 8 Funds, ~50 historical Orders so YTD ≠ MTD.

### PR-10 — HTTP API + auth (spine routes)

- **Affects:** `apps/api`, Fastify routes for login, book, NTB, orders, ops approve/reject, health.
- **Depends on:** PR-09, PR-03.
- **Changes:** Composition root (KD list). Zod at the edge. 422 bodies use `ComplianceDenial.code`. Cookie (HQ) + bearer (tablet).

### PR-11 — Sync push/pull

- **Affects:** `packages/domain/sync`, `apps/api` `/sync/*`, tests FR-OFF-03..06.
- **Depends on:** PR-10.
- **Changes:** FIFO outbox apply; HQ master wins after submit; `held_for_compliance` on gate failure at push.

### PR-12 — HQ ops queue, tape, Legacy Simulator UI

- **Affects:** `apps/hq` (ops, Module 6 tape as a real query, `/simulator`).
- **Depends on:** PR-10, PR-08.
- **Changes:** FR-OPS-01..03, FR-HQ-01, FR-HQ-06, FR-SIM-01. Choropleth (FR-HQ-02) may be a follow-up commit **in this PR or immediately after**, but the tape must not be mocked.

### PR-13 — Tablet replica, outbox, offline strip

- **Affects:** `apps/tablet`, `adapters/sqlite-replica`, Capacitor config.
- **Depends on:** PR-11.
- **Changes:** Landscape Book list, NTB capture, Order queue, FR-OFF-01 strip, airplane-mode UC-01. Camera for documents. Seeded logins on the login screen.

### PR-14 — Campaigns, CPD UI, communication

- **Affects:** `packages/domain/campaign`, `packages/domain/communication`, HQ authoring, tablet Modules 1/3/4/5.
- **Depends on:** PR-12, PR-13.
- **Changes:** Qualification reads `productionInWindow` (BR-08); FR-CAM-03 seed gap; CPD upload + Group Leader view; announcements; EPF kiosk static list. Stretch items stay behind `DEMO_STRETCH`.

### PR-15 — Playwright BRS §8 spine

- **Affects:** `tests/acceptance/*`, CI script `pnpm test:spine`.
- **Depends on:** PR-13, PR-12 (PR-14 for step 4 UI chrome if not already on API).
- **Changes:** Automates the five-minute script. Fails the build if tape ≠ ledger.

PRs 12 and 13 can proceed in parallel after PR-11. PR-14 must not start until the ledger query is the only source of campaign numbers (PR-07+PR-12).

---

## Open Questions

Decisions above cover stack, seams, and domain rules the BRS already constrains. Remaining items that actually need a reviewer:

1. **Tablet packaging on the review hardware.** Default is Capacitor (KD-04). If the reviewer’s iPads cannot sideload a local build, we fall back to the PWA path and accept the iOS persistence caveat. Confirm which devices will run UC-01.
2. **Module 6 choropleth library.** Leaflet vs a static SVG of Malaysia. Does not affect the tape (Must). Prefer a static SVG + seed regions to avoid map billing (consistent with FR-COM-05). Confirm visual expectation only.

Not open: microservice vs monolith, registry HTTP vs CSV, public investor portal, live EPF, unfrozen clock, third currency, splitting Switch into two Orders.

---

## References

- [BRS-MI-OMNI-001](docs/brs.md) — outcomes, BR-01..14, BRS §8 success script.
- [FRS-MI-OMNI-001](docs/frs.md) — actors, FR-IDs, UC-01..05, permissions, NFRs. Domain types named there as pending `/domain`.
- Slides (restated into original branding; do not ship source-slide house marks):
  - `docs/assets/slides/01-ecosystem.jpeg` — as-is estate (ops vs finance vs investment vs business development; EPF scan; imaging).
  - `docs/assets/slides/02-roadmap.jpeg` — launch vs redeem/switch vs sales management vs deferred customer portal.
  - `docs/assets/slides/03-modules.jpeg` — six capability groups; HQ vs tablet split.
  - `docs/assets/slides/04-integration.jpeg` — tablet + gateway + OMNI + datastore + CSV seam + identity verify; BO-01..04.
- Domain companion: **to be extracted** from §4–§5 of this document into `docs/domain.md` (PR-02/PR-05 timeframe).
- Prior art inside the house style: two adapters justify a seam; the test is the second adapter; dashboards are queries.

---

*End of ARCH-MI-OMNI-001 v1.0*
