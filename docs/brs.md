---
title: Business Requirements
nav_order: 2
description: Business Requirements Specification for OMNI at Meridian Invest
permalink: /brs
---

# Business Requirements Specification

**OMNI — Advisor Sales Management Platform**  
**Meridian Invest**

| | |
|---|---|
| Document ID | BRS-MI-OMNI-001 |
| Version | 1.0 |
| Status | Draft |
| Date | 2026-08-25 |
| Classification | Internal — demonstration programme |
| Source | Restated from the four architecture / product slides in [`assets/slides/`]({{ site.baseurl }}/assets/slides/01-ecosystem.jpeg) |
| Companion | [FRS]({{ site.baseurl }}/frs), [Domain]({{ site.baseurl }}/domain) |

---

## 1. Purpose

This document states **why** OMNI exists, **who** it is for, and **which business outcomes** it must produce. It does not describe screens, APIs, or data stores. Those belong in the [FRS]({{ site.baseurl }}/frs). Words used here are defined in the [Domain]({{ site.baseurl }}/domain).

The source slides describe a live wealth-distribution estate (unit-holder registry, adviser portals, portfolio books, EPF contribution scanning, market data). This BRS restates that programme for a **demonstration product** under original branding. It is not a specification for connecting to any named third-party production system.

## 2. Business context

### 2.1 As-is estate

Field sales today depend on a patchwork of house systems:

| Capability | Typical owner | What the field actually needs from it |
|---|---|---|
| Portfolio books and pricing | Investment / finance | Current holdings, NAVs, trade confirmation |
| Unit-holder registry, distribution, fund accounting, investor reporting | Operations | Who the investor is, what they hold, what they may buy |
| General ledger and fixed assets | Finance | Not a field concern — must not leak into adviser work |
| Corporate / adviser / investor portals | Business development | Login identities for advisers and investors |
| EPF application scanning | Operations ↔ EPF | Proof that an EPF-sourced purchase is eligible |
| Imaging | Operations | Document archive |

Advisers cannot reliably transact away from a branch desk. New investors must be papered onto the registry before any sale. Existing investors cannot be serviced from a single book. Head office cannot see national sales, redemptions, and AUA without assembling reports from several cores. The house cannot yet run field sales **independently** of those cores.

### 2.2 Problem

1. An Adviser cannot conduct business **offline** (site visits, poor coverage, dining-table onboarding).
2. Registering an NTB and servicing an ETB are different obstacle courses, not one book.
3. Advisers and Investors cannot see **current and past** holdings, orders, and documents in one place.
4. The house remains trapped in the registry: every new channel still writes through it. OMNI must reverse that — field activity originates in OMNI, and the registry is fed.

### 2.3 To-be

OMNI is the **system of record for field activity**. An Adviser on a tablet works online or offline against their Book. Orders originate in OMNI and are exported to the registry. Holdings and prices are imported. Head office watches the country on a dashboard fed from the same ledger the Adviser just wrote. Over time, OMNI services Adviser, Investor, and house operations so the legacy cores recede.

That last sentence is the programme thesis. OMNI is not a skin on the registry.

## 3. Stakeholders

| Stakeholder | Interest | OMNI role |
|---|---|---|
| Licensed Adviser | Take new business, service the Book, stay licensed | Primary tablet user |
| Group Leader | See group production, CPD, campaign standing | Tablet (group scope) + HQ drill-down |
| Branch operations | Approve orders, complete NTB paperwork, push to registry | HQ ops |
| National / regional sales head | Daily, MTD, YTD sales, redemption, AUA by nation and region | HQ executive |
| Campaign admin | Deploy contests, track qualification, communicate rewards | HQ authoring |
| Compliance | CPD points, license expiry, EPF documentation | Gate on new sales; HQ audit |
| Investor | See current and past holdings and orders | Read-only preview on the Adviser tablet in this programme (no public portal) |
| House (Meridian Invest) | Grow AUA, control conduct, loosen coupling to legacy | Owner of OMNI |

External parties named in the source estate (custodians, trustees, distributors, EPF) are **not users** of this demonstration. Their presence is simulated so the business can see the seam.

## 4. Business objectives

Traced to the four primary objectives on the integration slide.

| ID | Objective | Business meaning | Success when |
|---|---|---|---|
| BO-01 | Adviser conducts business **online and offline** | A site visit is a working day, not a note-taking day | An NTB can be captured and an Order queued with no network, then become house activity after sync |
| BO-02 | Adviser **registers NTB** and **services ETB** | One Book, two entry paths | NTB wizard produces a registry-exportable Investor; ETB lookup shows holdings, cash, history, and allows Subscribe / Redeem / Switch |
| BO-03 | Adviser and Investor see **current and past** information | No “call ops for last year’s contract” | Holdings, Orders, documents, and campaign/CPD status are visible for the Book without a second system |
| BO-04 | OMNI **independently services** Adviser, Investor, and house | Field ledger is not a cache of the registry | Orders originate in OMNI; the registry is a downstream consumer. HQ numbers come from OMNI’s sales ledger, not a spreadsheet |

Supporting objectives from the module and roadmap slides:

| ID | Objective |
|---|---|
| BO-05 | Keep Advisers licensed: CPD, training, renewal, and payment are visible and enforceable |
| BO-06 | Run sales campaigns as first-class work, not email blasts |
| BO-07 | Give HQ a national picture of sales, redemption, and AUA, daily / MTD / YTD, by region, with achievers and leaderboards |
| BO-08 | Put house communication (announcements, circulars, policy, EPF kiosk locations) on the same tablet as the Book |

## 5. Scope

### 5.1 In scope (this programme)

- Tablet Adviser experience covering Modules 1–5 on the product slide.
- HQ web covering Module 6, plus branch/HQ operational work (order queue, NTB approval, campaign and announcement authoring, CPD audit).
- Online and offline Adviser work, including NTB registration and ETB servicing.
- Subscribe, Redeem, and Switch against cash and EPF sources of funds.
- Identity verification of Adviser and Investor against a single directory (the source slide’s combined investor/agent identity store).
- A **visible legacy seam**: file exchange with a simulated unit-holder registry, adviser records, investor records, market data, and EPF scan. The seam exists so BO-04 can be demonstrated, not so a production host is attached.
- Frozen demonstration clock of **2026-08-25**.

### 5.2 Out of scope

| Item | Why it is out |
|---|---|
| Live market-data, registry, EPF, custodian, trustee, or general-ledger connections | Demonstration programme; those hosts are not available and are not the point |
| Fund accounting, official NAV calculation, GL posting | Finance cores stay simulated |
| Public Investor / corporate portal, omnibus auto-rebalancing, multi-asset aggregation | Roadmap “customer centric” box — later programme |
| Native apps outside the tablet Adviser client and HQ web | Scope lock |
| Regulatory filing to the SC / FIMM / Bank Negara as a live submission | Rules are enforced in-product; no live filing gateway |
| True production privacy, penetration test, or go-live hardening | Stated as demo constraints, not delivered as a bank platform |

### 5.3 Roadmap mapping

The REACH slide is treated as a delivery sequence, not as calendar dates (those dates are already past).

| Roadmap box | BRS treatment |
|---|---|
| Launch: Adviser onboarding, product recommendation, trader order management, new sales, branch/HQ ops | In scope. Recommendation is **rules on risk class**, not a research desk. |
| Trade & order: Redemption, Switch | In scope. |
| Sales management dashboard and incentives (news, production, CPD, campaigns, client care) | In scope. Birthday / client-care is a stretch item, not a launch gate. |
| 2024 customer-centric portal, omnibus rebalance, multi-asset aggregation | Out of scope. Investor **preview** on the tablet satisfies BO-03 without a third product. |

## 6. Business processes

### 6.1 Service an ETB

Adviser identifies an Investor already on the registry, opens the Book record, reviews holdings and history, and may place an Order if Compliance allows.

### 6.2 Register an NTB

Adviser captures identity, risk profile, source of funds, and documents (including EPF evidence when required). The NTB remains a draft until submitted. After submit (and sync, if captured offline), operations may approve; OMNI then exports the Investor to the registry. The Investor becomes ETB once the registry confirms.

### 6.3 Place an Order

Subscribe, Redeem, or Switch. Source of funds is Cash or EPF. OMNI decides whether the Adviser is allowed to transact **today** (license, CPD, product minimums, EPF eligibility, Investor completeness). Offline Orders sit in a queue until sync. HQ ops confirms or rejects. Confirmed Orders are exported to the registry; confirmations and holdings flow back.

### 6.4 Stay licensed

Adviser uploads CPD evidence, registers for training, sees points and licence expiry, and is **blocked from new sales** when Compliance says they may not transact. Group Leaders see the team. HQ audits.

### 6.5 Run a campaign

HQ deploys a campaign with qualification rules. Advisers see progress and reminders. HQ sees achievers by region. Production used for qualification is the same production HQ reports — not a second number.

### 6.6 Watch the house

HQ reads sales, redemption, and AUA for the nation and each region, for day / MTD / YTD, plus recruitment and agency leaderboards. Those figures are consequences of confirmed Orders and imported holdings, not typed into the dashboard.

## 7. Business rules

| ID | Rule | Supports |
|---|---|---|
| BR-01 | An Adviser transacts only against Investors in their Book, unless a Group Leader or HQ role widens the scope. | BO-02 |
| BR-02 | Unknown Adviser IDs and unknown Investor IDs must not transact. Verification is against the identity directory. Fail closed. | BO-04 |
| BR-03 | An Adviser whose licence is expired, or whose CPD is below the threshold for the demonstration clock, must not place a new Subscribe. Redeem of an existing Holding may still be allowed so the Investor is not trapped. | BO-05 |
| BR-04 | EPF-sourced Subscribe requires EPF-eligible Fund, complete EPF documents, and a successful (simulated) EPF scan before confirmation. | BO-02 |
| BR-05 | NTB Investors cannot Redeem or Switch. They may Subscribe once the NTB record is complete enough to submit. | BO-02 |
| BR-06 | Orders originate in OMNI. The registry does not create field Orders. | BO-04 |
| BR-07 | Holdings and prices are imported. Dashboards must not invent AUA. | BO-07 |
| BR-08 | Campaign qualification and commission read the sales ledger. Screens must not compute a private total. | BO-06, BO-07 |
| BR-09 | Offline drafts belong to the capturing Adviser until submitted. After submit, HQ master data (prices, campaigns, license status) wins on sync. | BO-01 |
| BR-10 | Source of funds is Cash or EPF. There is no third source in this programme. | BO-02 |
| BR-11 | Subscribe, Redeem, and Switch are the only Order kinds. | Roadmap |
| BR-12 | A Switch is one business Order (out of Fund A, into Fund B), not two unrelated Orders the Adviser must remember to pair. | BO-02 |
| BR-13 | Ringgit is the only currency. | Scope |
| BR-14 | The demonstration clock is frozen at 2026-08-25. Campaign close, CPD, and “today/MTD/YTD” are computed against that date. | Demo integrity |

## 8. Success criteria

The programme is a success when a reviewer can run this script without apology:

1. Log in as an Adviser on the tablet, go offline, register an NTB, queue a Subscribe.
2. Restore the network. The Order appears in HQ ops. The legacy simulator shows an export file.
3. Ops confirms. HQ national AUA / sales tape moves. The Adviser Book shows the Order as confirmed and, after import, the Holding.
4. Attempt a Subscribe as an Adviser with failed CPD — it is refused with a license/CPD reason, not a generic error.
5. HQ Module 6 shows nation and region figures that match the ledger for the frozen clock.

That script is BO-01 through BO-04 in five minutes. Modules 1, 3, 4, and 5 are coverage on the same spine.

## 9. Assumptions, constraints, dependencies

**Assumptions**

- Demonstration users are seeded. There is no public self-registration of Advisers.
- Seeded Malaysian-style identity, fund names, and EPF behaviour are fictional.
- One Adviser uses one tablet replica of their Book.

**Constraints**

- Original branding only. Do not ship another house’s marks, product names, or client lists.
- Offline must be a first-class state, not a toast.
- File exchange is the legacy connectivity type. Pretending the registry is a modern API would falsify BO-04.

**Dependencies**

- [FRS]({{ site.baseurl }}/frs) for functions, actors, and acceptance.
- [Domain]({{ site.baseurl }}/domain) for the language used above.
- Simulated registry, identity directory, market data, and EPF scan behind one seam.

## 10. Traceability to source slides

| Slide | Business content taken up |
|---|---|
| [Eco-system]({{ site.baseurl }}/assets/slides/01-ecosystem.jpeg) | As-is cores; operations vs finance vs investment vs business development; external custodians, trustees, distributors, EPF |
| [Roadmap]({{ site.baseurl }}/assets/slides/02-roadmap.jpeg) | Launch vs redemption/switch vs sales management vs deferred customer portal |
| [Modules]({{ site.baseurl }}/assets/slides/03-modules.jpeg) | Six capability groups; HQ vs tablet split |
| [Integration]({{ site.baseurl }}/assets/slides/04-integration.jpeg) | BO-01–BO-04; tablet + gateway + OMNI + datastore; CSV seam; identity verify; “OMNI independently services” |

---

*End of BRS-MI-OMNI-001 v1.0*
