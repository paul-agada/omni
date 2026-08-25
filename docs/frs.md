---
title: Functional Requirements
nav_order: 3
description: Functional Requirements Specification for OMNI at Meridian Invest
permalink: /frs
---

# Functional Requirements Specification

**OMNI — Advisor Sales Management Platform**  
**Meridian Invest**

| | |
|---|---|
| Document ID | FRS-MI-OMNI-001 |
| Version | 1.0 |
| Status | Draft |
| Date | 2026-08-25 |
| Parent | [BRS-MI-OMNI-001]({{ site.baseurl }}/brs) |
| Companion | [Domain]({{ site.baseurl }}/domain) |

Each requirement traces to a business objective (`BO-nn`) or business rule (`BR-nn`). Priority: **M** must for the demonstration spine, **S** should for module coverage, **C** could for week-5 extras.

---

## 1. Actors

| Actor | Authenticates as | Primary surface |
|---|---|---|
| Adviser | `adviser` | Tablet |
| Group Leader | `group_leader` | Tablet (group Book) and HQ drill-down |
| Branch operations | `branch_ops` | HQ ops queue |
| HQ executive | `hq_exec` | HQ Module 6 |
| Campaign admin | `campaign_admin` | HQ authoring |
| System (sync / export) | service | API + legacy seam |
| Simulator operator | `hq_exec` or `branch_ops` | HQ Legacy Simulator |

Investors do not log in during this programme. The Adviser may open an **Investor preview** of current and past information (BO-03).

## 2. System context

```mermaid
flowchart LR
  T[Adviser tablet] -->|HTTPS JSON when online\nSQLite outbox when offline| API[OMNI API]
  H[HQ web] --> API
  API --> SOR[OMNI field ledger]
  API --> SEAM[Legacy file seam]
  SEAM --> SIM[Simulated registry / identity / prices / EPF]
  API -.->|verify Adviser ID and Investor ID| SIM
```

- Clients talk to OMNI over HTTPS JSON.
- The legacy estate talks to OMNI through **CSV files**, not a live database link.
- OMNI is the system of record for field activity (Orders, NTB drafts, campaign qualification, CPD uploads).
- Holdings and prices are imported. Dashboards read the sales ledger; they do not store a second total.

## 3. Cross-cutting functions

### 3.1 Identity and access

| ID | Requirement | Pri | Traces |
|---|---|---|---|
| FR-ID-01 | The system authenticates seeded users with role `adviser`, `group_leader`, `branch_ops`, `hq_exec`, or `campaign_admin`. There is no public signup. | M | BO-04 |
| FR-ID-02 | Every transacting Adviser ID and Investor ID is verified against the identity directory. Unknown IDs are rejected with an explicit reason. | M | BR-02 |
| FR-ID-03 | An Adviser sees only their Book. A Group Leader sees the group's Books. HQ roles see the house. | M | BR-01 |
| FR-ID-04 | Sessions on the tablet survive offline; they do not require a round-trip to view the replica. | M | BO-01 |

### 3.2 Offline and sync

| ID | Requirement | Pri | Traces |
|---|---|---|---|
| FR-OFF-01 | The tablet presents an explicit **offline / online / syncing** state in a strip that does not scroll away. | M | BO-01 |
| FR-OFF-02 | While offline, the Adviser can open the replica Book, capture an NTB, and queue Subscribe / Redeem / Switch subject to local Compliance. | M | BO-01, BO-02 |
| FR-OFF-03 | Offline writes are stored as outbox items. On reconnect the tablet pushes the outbox then pulls master data. | M | BR-09 |
| FR-OFF-04 | After submit, HQ master data wins for prices, campaigns, and license/CPD status. In-progress NTB drafts remain Adviser-authoritative until submitted. | M | BR-09 |
| FR-OFF-05 | Sync is idempotent. Retrying a pushed outbox item does not duplicate an Order. | M | BO-01 |
| FR-OFF-06 | If Compliance would now refuse an Order that was queued offline (licence lapsed on the server clock), the Order lands in HQ as **held for compliance**, not silently confirmed. | M | BR-03 |

### 3.3 Legacy seam

| ID | Requirement | Pri | Traces |
|---|---|---|---|
| FR-LEG-01 | OMNI exports submitted NTBs and submitted Orders as CSV files on a watched seam. | M | BR-06 |
| FR-LEG-02 | OMNI imports holdings, prices, and registry confirmations / rejections from CSV files on the same seam. | M | BR-07 |
| FR-LEG-03 | The HQ **Legacy Simulator** lists those files, lets an operator confirm or reject an export, and shows identity-verify results. | M | BO-04 |
| FR-LEG-04 | The simulator can toggle “legacy connectivity” so a reviewer can see a failed export without breaking the tablet replica. | S | BO-04 |
| FR-LEG-05 | There is a single logical registry interface. The simulator may *display* unit-holder, adviser, and investor records as separate cores; OMNI must not. | M | BO-04 |

### 3.4 Demonstration clock

| ID | Requirement | Pri | Traces |
|---|---|---|---|
| FR-CLK-01 | All “today”, MTD, YTD, campaign remaining days, and CPD/licence calculations use the frozen clock **2026-08-25**. | M | BR-14 |

---

## 4. Module 2 — Investor Management (spine)

Surface: tablet. This module is the demonstration spine.

| ID | Requirement | Pri | Traces |
|---|---|---|---|
| FR-INV-01 | The Adviser sees a Book list searchable by name, Investor ID, and NTB/ETB status. | M | BO-02 |
| FR-INV-02 | Opening an ETB record shows profile, holdings, cash, order history, and documents. | M | BO-03 |
| FR-INV-03 | The Adviser can start an NTB: identity, contact, risk profile, source of funds, and documents. Photos taken on device are stored with the draft. | M | BO-02 |
| FR-INV-04 | NTB state is `draft` → `submitted` → `exported_to_legacy` → `confirmed` (becomes ETB) or `rejected`. | M | BO-02 |
| FR-INV-05 | The Adviser can place Subscribe, Redeem, or Switch from the Investor record when Compliance and product rules allow. | M | BR-11, BR-12 |
| FR-INV-06 | Source of funds on a Subscribe is Cash or EPF. EPF requires an EPF-eligible Fund and EPF documents before submit. | M | BR-04, BR-10 |
| FR-INV-07 | NTB Investors cannot Redeem or Switch. The UI does not offer those actions. | M | BR-05 |
| FR-INV-08 | Each Order shows state: `draft`, `queued_offline`, `submitted`, `exported_to_legacy`, `held_for_compliance`, `confirmed`, `rejected`. | M | BO-01 |
| FR-INV-09 | Product minimums, cooling-off notice (informational), and Fund risk vs Investor risk profile are checked before submit. Failures name the rule. | M | BO-02 |
| FR-INV-10 | A Switch is captured as one Order with a from-Fund and a to-Fund. | M | BR-12 |
| FR-INV-11 | Investor preview: a read-only pane of current and past holdings and Orders, labelled for the Investor, available from the Adviser tablet. | S | BO-03 |
| FR-INV-12 | Rules-based product recommendation: three Funds ranked for the Investor’s risk profile. No market-data research desk. | C | Roadmap |

Order kinds and states are defined in the [Domain]({{ site.baseurl }}/domain).

---

## 5. Module 1 — Communication and resources

Surface: tablet (read) and HQ (author).

| ID | Requirement | Pri | Traces |
|---|---|---|---|
| FR-COM-01 | The Adviser sees company announcements, agency circulars, and newsletters, newest first. Unread items are marked. | S | BO-08 |
| FR-COM-02 | HQ / campaign admin can author an announcement or circular that appears on the tablet after sync. | S | BO-08 |
| FR-COM-03 | A resource library lists policy and guideline documents the Adviser can open offline once cached. | S | BO-08 |
| FR-COM-04 | The Adviser can file a document into an Investor’s folder (onboarding pack, signed form). | S | BO-03 |
| FR-COM-05 | A map of EPF offices and kiosks for Malaysian states used in the seed (at least Klang Valley, Northern, East Malaysia). Static; no commercial map billing. | S | BO-08 |
| FR-COM-06 | Notifications for campaign reminders, licence/CPD expiry, and order-state changes. Offline: shown on next open / sync. | S | BO-06, BO-05 |

---

## 6. Module 3 — Sales performance

Surface: tablet. Numbers come from the sales ledger (BR-08).

| ID | Requirement | Pri | Traces |
|---|---|---|---|
| FR-SAL-01 | Personal production for day / MTD / YTD against the frozen clock, in ringgit. | S | BO-07 |
| FR-SAL-02 | Group production for the same periods when the user is a Group Leader. | S | BO-07 |
| FR-SAL-03 | Campaign contribution for the active campaign (amount and qualification gap). | S | BO-06 |
| FR-SAL-04 | KPI strip: AUA of the Book, number of NTBs this month, Orders submitted vs confirmed. | S | BO-07 |
| FR-SAL-05 | Commission statement for the current demonstration period, presented as a printed contract note (reference number, “for adviser use only”). | C | Module 3 |

---

## 7. Module 4 — Sales campaign

| ID | Requirement | Pri | Traces |
|---|---|---|---|
| FR-CAM-01 | HQ deploys a campaign with name, window, qualification rule, and reward copy. | S | BO-06 |
| FR-CAM-02 | The tablet shows active campaigns, qualification progress, and remaining days on the frozen clock. | S | BO-06 |
| FR-CAM-03 | Seed includes one live campaign with a visible qualification gap for the default Adviser login. | S | Demo |
| FR-CAM-04 | Reminders fire when an Adviser is behind the qualification pace. | S | Module 4 |
| FR-CAM-05 | HQ sees achievers by region. | S | BO-07 |
| FR-CAM-06 | Birthday / client-care list for the Book. | C | Roadmap client care |

---

## 8. Module 5 — CPD and licence

| ID | Requirement | Pri | Traces |
|---|---|---|---|
| FR-CPD-01 | The Adviser sees CPD points, licence number, and expiry against the frozen clock. | S | BO-05 |
| FR-CPD-02 | The Adviser can upload CPD evidence (image or PDF) and see it pending / accepted. | S | BO-05 |
| FR-CPD-03 | Training calendar with registration. | S | BO-05 |
| FR-CPD-04 | Group Leader sees CPD points for the group. | S | BO-05 |
| FR-CPD-05 | Licence renewal notice when expiry is within the demonstration threshold; payment receipt can be recorded. | S | BO-05 |
| FR-CPD-06 | `Compliance` refuses a new Subscribe when CPD is below threshold or licence is expired. The reason is shown. Redeem remains available. | M | BR-03 |

FR-CPD-06 is **M** because the spine demo must show a blocked sale.

---

## 9. Module 6 — HQ executive dashboard and ops

### 9.1 Executive dashboard

| ID | Requirement | Pri | Traces |
|---|---|---|---|
| FR-HQ-01 | A tape that does not scroll away shows national sales, redemption, and AUA for day / MTD / YTD. | M | BO-07 |
| FR-HQ-02 | The same metrics are available by region. A Malaysia choropleth is the Module 6 hero, not a row of four unlabelled stat cards. | S | BO-07 |
| FR-HQ-03 | Campaign achievers list, filterable by region. | S | BO-07 |
| FR-HQ-04 | Leaderboards: top recruitment Group Leaders, top agency performers. | S | BO-07 |
| FR-HQ-05 | Drill: nation → region → Adviser Book summary. | S | BO-07 |
| FR-HQ-06 | Tape figures equal the sales ledger for the frozen clock. If they disagree, the dashboard is wrong. | M | BR-07, BR-08 |

### 9.2 Branch / HQ operations

| ID | Requirement | Pri | Traces |
|---|---|---|---|
| FR-OPS-01 | Ops queue lists submitted NTBs and Orders for approve / reject / push to legacy. | M | BO-04 |
| FR-OPS-02 | Approve exports the record on the CSV seam and moves state to `exported_to_legacy`. | M | FR-LEG-01 |
| FR-OPS-03 | Reject returns a reason visible on the tablet after sync. | M | BO-02 |
| FR-OPS-04 | Adviser onboarding (seeded applicants) can be approved so a new Adviser ID exists in the directory. | S | Roadmap launch |
| FR-OPS-05 | CPD audit list of pending uploads. | S | BO-05 |

### 9.3 Legacy Simulator

| ID | Requirement | Pri | Traces |
|---|---|---|---|
| FR-SIM-01 | `/simulator` (HQ) shows inbound and outbound CSV files, identity-verify calls, and confirm/reject controls. | M | BO-04 |
| FR-SIM-02 | Confirming an export in the simulator produces an import (holdings or Investor confirmation) OMNI then applies. | M | BR-06, BR-07 |

---

## 10. Use cases (spine)

### UC-01 — Register NTB while offline

1. Adviser logs in on the tablet; replica of the Book is present.
2. Device loses network. Strip shows **offline**.
3. Adviser starts NTB, captures identity, cash source, risk profile, document photos.
4. Adviser queues a Subscribe. Order state is `queued_offline`.
5. Network returns. Sync pushes outbox. Order becomes `submitted`; HQ ops sees it; simulator lists an export after approve.

**Acceptance:** no data typed twice; no duplicate Order on retry; BO-01 and BO-02 satisfied.

### UC-02 — Service ETB

1. Adviser searches an ETB Investor.
2. Record shows holdings, cash, history.
3. Adviser places a Switch (Fund A → Fund B) as one Order.
4. If Compliance fails, submit is refused with the rule name.

### UC-03 — EPF Subscribe

1. Adviser selects EPF as source of funds.
2. Only EPF-eligible Funds are offered.
3. Missing EPF documents block submit (BR-04).
4. After HQ confirm, simulator shows an EPF scan result attached to the Order.

### UC-04 — CPD blocks a sale

1. Log in as the seeded Adviser whose CPD is below threshold.
2. Subscribe is refused (FR-CPD-06).
3. Redeem on an existing Holding is still offered.

### UC-05 — HQ tape matches the ledger

1. Note national sales on the tape.
2. Confirm a queued Subscribe in ops + simulator.
3. Tape and region cell increase by that Order’s amount. No other screen shows a different total.

## 11. Permissions

| Action | Adviser | Group Leader | Branch ops | HQ exec | Campaign admin |
|---|---|---|---|---|---|
| View own Book | yes | yes | — | — | — |
| View group Books | — | yes | yes | yes | — |
| Capture NTB / place Order | yes | yes | — | — | — |
| Approve Order / NTB | — | — | yes | yes | — |
| Author campaign / circular | — | — | — | yes | yes |
| View Module 6 tape | — | region | yes | yes | yes |
| Operate simulator | — | — | yes | yes | — |
| Upload own CPD | yes | yes | — | — | — |
| Audit CPD | — | group | yes | yes | — |

## 12. Non-functional (demonstration)

| ID | Requirement | Pri |
|---|---|---|
| NFR-01 | Tablet is landscape-first for iPad-class and large Android tablets. Phone layout is not required. | M |
| NFR-02 | HQ is desktop-first with a usable laptop width. Phone layout is not required. | M |
| NFR-03 | Ringgit formatting, masked IC numbers, Fund codes in monospace. | M |
| NFR-04 | Offline replica must open the Book in under two seconds on a seeded device of ~40 Investors. | S |
| NFR-05 | Both clients share palette and type tokens (ink, ledger green, paper, rule). They do not share React components. | S |
| NFR-06 | No Kenanga, ReGov, Bloomberg, or other third-party marks in the UI. | M |
| NFR-07 | Seeded demo logins are printed on the login screen and in the README. | M |
| NFR-08 | Statements (commission, order confirmation) look like printed contract notes, not dashboard cards. | S |

## 13. Data the system must hold

Minimum records, named in the Domain: Adviser, Investor (NTB and ETB), Book membership, Fund, Holding, Order, Campaign, CPD evidence, Announcement/Circular, Document, Identity-directory entry, Legacy file (export/import).

Amounts are ringgit with explicit minor units. Dates are ISO-8601 against the frozen clock for demonstration calculations.

## 14. Requirement traceability (BRS → FRS)

| BRS | FRS (primary) |
|---|---|
| BO-01 Offline business | FR-OFF-*, FR-INV-05/08, UC-01 |
| BO-02 NTB and ETB | FR-INV-01–10, UC-01, UC-02 |
| BO-03 Current and past info | FR-INV-02, FR-INV-11, FR-COM-04 |
| BO-04 OMNI independently services | FR-LEG-*, FR-OPS-*, FR-SIM-*, FR-HQ-06 |
| BO-05 Licensed Advisers | FR-CPD-*, especially FR-CPD-06 |
| BO-06 Campaigns | FR-CAM-* |
| BO-07 National picture | FR-HQ-01–06, FR-SAL-* |
| BO-08 Communication | FR-COM-* |
| BR-01–BR-14 | Cited on the FR rows above |

## 15. Out of scope functions (explicit)

- Live hosts: market data, official registry, EPF, custodians, trustees, GL.
- NAV calculation, fund accounting, corporate actions other than price import.
- Public Investor portal, omnibus rebalancing, multi-asset aggregation.
- Chat, voice, or LLM “advice”. Recommendation, if built, is FR-INV-12 only.
- Phone-sized Adviser app.

---

*End of FRS-MI-OMNI-001 v1.0*
