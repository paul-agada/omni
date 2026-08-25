---
title: Domain
nav_order: 4
description: Ubiquitous language, model, invariants, and worked scenarios for OMNI
permalink: /domain
---

# Domain

OMNI is the field-sales context for Meridian Invest, a fictional Malaysian unit-trust distributor. This document is the language and the model. It is not a spec for screens ([FRS]({{ site.baseurl }}/frs)) and not a statement of business outcomes ([BRS]({{ site.baseurl }}/brs)). Implementation details do not belong here.

The same glossary lives at the repository root as `CONTEXT.md` for code work. If the two ever disagree, this page is updated first, then `CONTEXT.md`.

Frozen demonstration clock: **2026-08-25**.

---

## 1. Language

### People and identity

**Adviser**:
A licensed salesperson who owns a Book and may place Orders.
_Avoid_: agent, UTC, user, consultant, FA

**Group Leader**:
An Adviser who also sees production, CPD, and Books for a named group of Advisers.
_Avoid_: manager, supervisor, Upline (unless quoting a campaign rule)

**Investor**:
A person OMNI serves as a unitholder-in-progress or unitholder. Either NTB or ETB, never both.
_Avoid_: client, customer, account, user

**NTB**:
An Investor not yet confirmed on the unit-holder registry. New to the Book as a registry person.
_Avoid_: prospect, lead, new client

**ETB**:
An Investor who already has a unit-holder record. Serviced, not onboarded from scratch.
_Avoid_: existing client, unitholder (as a synonym for the person — the registry record is the unit-holder; the person is the Investor)

**Book**:
The set of Investors an Adviser is allowed to see and service.
_Avoid_: pipeline, CRM, portfolio (portfolio is holdings, not the people)

**Adviser ID** / **Investor ID**:
The codes the identity directory knows. OMNI logins map to an Adviser ID. Unknown IDs must not transact.

### Money and product

**Fund**:
A unit-trust product with a code, risk class, minimum Subscribe amount, and an EPF-eligible flag.
_Avoid_: product, scheme, stock, plan

**Holding**:
Units, cost, and current value of one Investor in one Fund, imported from the registry.
_Avoid_: position, balance (cash is Cash, not a Holding)

**Cash**:
The Investor’s uninvested ringgit recorded on the Book, imported. Not a bank account OMNI operates.
_Avoid_: wallet, account

**AUA**:
Assets under advice: the sum of Holding values for a scope (Book, region, house) at the frozen clock.
_Avoid_: AUM, NAV of the house, “total portfolio” as a dashboard invention

**NAV**:
Price per unit of a Fund on a given date, imported. OMNI does not calculate official NAVs.
_Avoid_: price (too vague), market data (the feed, not the number)

**Source of funds**:
Cash or EPF. No third source in this context.
_Avoid_: payment method, channel

**EPF**:
Employees Provident Fund as a source of funds for an eligible Fund, with documents and a simulated scan.
_Avoid_: KWSP as the everyday word in UI (allowed in docs as the Malay name), PRS, cash-equivalent

### Activity

**Order**:
A Subscribe, Redeem, or Switch originating in OMNI. One Switch is one Order.
_Avoid_: trade, transaction, ticket, application (except when quoting EPF paperwork)

**Subscribe**:
An Order that buys units of one Fund with a Source of funds.
_Avoid_: buy, purchase, top-up (top-up is a Subscribe on an ETB)

**Redeem**:
An Order that sells units of one Holding.
_Avoid_: sell, withdraw, encash

**Switch**:
One Order that redeems Fund A and subscribes Fund B for the same Investor.
_Avoid_: two Orders, transfer, rebalance (rebalance is out of scope)

**Production**:
Settled (confirmed) Subscribe amount attributed to an Adviser in a period. Redemptions are not production.
_Avoid_: sales (everyday speech OK in HQ copy; the ledger word is Production), revenue, GWP

**Campaign**:
A dated contest with a qualification rule and a reward, authored by the house.
_Avoid_: promo, incentive (the reward is part of a Campaign)

**CPD**:
Continuing professional development points toward licence renewal.
_Avoid_: training hours (training is how CPD is earned), CE

**Licence**:
The Adviser’s authorisation to transact, with an expiry date.
_Avoid_: CMSRL, FIMM card, “the license file”

**Compliance**:
The decision, at a moment on the frozen clock, whether an Adviser may place a given Order for a given Investor. Not a department name in the model.
_Avoid_: KYC (KYC is documents on the Investor; Compliance is the gate)

**Circular**:
A house communication posted to Advisers (announcement, newsletter, policy).
_Avoid_: notification (notifications alert; Circulars are the documents)

### Legacy

**Registry**:
The simulated unit-holder core that confirms Investors and Holdings. Downstream of OMNI for Orders; upstream for Holdings and prices.
_Avoid_: TOMS, “the database”, back office (ops is a role; the registry is a system)

**Legacy seam**:
File exchange (CSV) between OMNI and the simulated estate. The only connectivity type to the registry.
_Avoid_: API to TOMS, database link, SFTP as the domain word (it may be how files move later; the domain word is the seam)

**Identity directory**:
One store of Adviser IDs and Investor IDs used to verify before transact. Fail closed.
_Avoid_: AETNA, LDAP, user table

---

## 2. Model

```text
House
  └── Region
        └── Agency
              └── Group
                    └── Adviser ── owns ── Book
                                              └── Investor (NTB | ETB)
                                                    ├── documents
                                                    ├── Cash
                                                    ├── Holding ── Fund
                                                    └── Order ── Fund (and to-Fund if Switch)

Adviser ── Licence, CPD
Order   ── sourced from Cash | EPF
Campaign ── qualifies Production
HQ tape ── reads Production, Redemption, AUA
Registry ← exports Orders, NTBs
Registry → imports Holdings, NAVs, confirmations
```

**OMNI owns:** Adviser login mapping, Book membership, NTB drafts, Orders, CPD evidence, Campaigns, Circulars, the sales ledger derived from confirmed Orders.

**Registry owns:** confirmed unit-holder identity, Holdings, NAVs. OMNI copies these; it does not author them.

**Identity directory owns:** whether an Adviser ID or Investor ID exists. OMNI asks; it does not mint registry IDs for ETBs.

## 3. Lifecycles

### Investor

```text
NTB draft → NTB submitted → NTB exported → ETB confirmed
                                         ↘ rejected (remains NTB; reason on the record)
```

An ETB never becomes an NTB. A rejected NTB may be edited and submitted again.

### Order

```text
draft
  → queued_offline     (only if submitted while offline)
  → submitted
  → exported_to_legacy
  → confirmed | rejected
  ↘ held_for_compliance (queued offline, then Compliance fails on sync)
```

Terminal: `confirmed`, `rejected`. `held_for_compliance` waits for ops; it is not terminal.

### CPD evidence

```text
uploaded → pending → accepted | rejected
```

Accepted points count toward the Adviser’s CPD total on the frozen clock.

## 4. Invariants

1. An Investor is NTB or ETB, never both, never neither once created.
2. NTB Investors have no Holdings and cannot Redeem or Switch.
3. Every Order has exactly one kind: Subscribe, Redeem, or Switch.
4. A Switch names two Funds, and they are different Funds.
5. Source of funds is Cash or EPF, and EPF is only legal on Subscribe (and on the Subscribe leg of a Switch if the house later allows it — **this programme: EPF is Subscribe only**).
6. An Order is placed by one Adviser against one Investor in that Adviser’s Book (or a Group Leader’s group).
7. Unknown Adviser ID or Investor ID ⇒ no Order.
8. Expired Licence or CPD below threshold ⇒ no new Subscribe. Redeem may proceed.
9. AUA at a scope equals the sum of imported Holding values at that scope. Nothing else.
10. Production in a period equals the sum of confirmed Subscribe amounts in that period. Dashboards do not keep a parallel total.
11. Offline drafts belong to the capturing Adviser until submitted.
12. Ringgit only.
13. Time-dependent rules use 2026-08-25.

## 5. Worked scenarios

All dates are the frozen clock unless noted. Amounts in RM.

### S1 — ETB cash Subscribe, online

Nurul (Adviser, licence valid, CPD 12 ≥ 8 required) opens ETB Investor `INV-1042` (risk moderate). She Subscribes RM 10,000 cash into `MER-SUKUK` (moderate, min RM 1,000, EPF-eligible but unused). Compliance allows. Order `submitted` → ops approve → export → simulator confirm → `confirmed`. Production +10,000. Holding units increase on import.

### S2 — NTB cash Subscribe, offline (spine)

Arun’s tablet has no network. He captures NTB `Lim Wei Jie`: IC masked, risk conservative, cash source, IC photo. He queues Subscribe RM 5,000 into `MER-CASH` (conservative, min RM 1,000). Order is `queued_offline`. Network returns. Sync pushes once (retry does not duplicate). HQ sees `submitted`. After confirm, Lim becomes ETB; Holding appears on import.

### S3 — NTB cannot Redeem

Lim is still NTB `submitted`. Arun’s Redeem action is not offered. Attempt via API is rejected with BR-05.

### S4 — ETB Switch as one Order

ETB `INV-1042` holds `MER-ASIA` and `MER-SUKUK`. Nurul Switches RM 8,000 from Asia to Sukuk. One Order, two Fund codes. Registry import reduces one Holding and increases the other. Production does not increase (Switch is not Production).

### S5 — EPF Subscribe, documents missing

ETB wants EPF Subscribe into `MER-CASH` (EPF-eligible). No EPF document on the Investor. Submit blocked (BR-04). After upload, submit allowed. Simulator attach of EPF scan is required before `confirmed`.

### S6 — EPF Subscribe into a non-eligible Fund

Adviser picks EPF and `MER-ASIA` (not EPF-eligible). Fund is not offered for that Source of funds. Cannot submit.

### S7 — CPD blocks Subscribe, Redeem still allowed

Seeded Adviser Hafiz has CPD 4 < 8 and a valid-looking licence date. Subscribe refused with Compliance reason `cpd_below_threshold`. He still Redeems RM 2,000 of an existing Holding so the Investor is not trapped (BR-03).

### S8 — Licence expired

Adviser Siti’s licence expired 2026-08-01 on the frozen clock. Same gate as S7: no Subscribe, Redeem allowed. HQ CPD module shows renewal notice.

### S9 — Unknown Investor ID

A crafted request uses Investor ID `INV-DEAD`. Identity directory returns unknown. No Order. Fail closed (BR-02).

### S10 — Offline Order, then CPD fails on sync

Hafiz (S7) was already offline with a stale replica that still showed CPD 9. He queued a Subscribe. On sync, server Compliance fails. Order becomes `held_for_compliance`, not `confirmed`. Ops sees the hold. Tape does not move.

### S11 — Campaign qualification uses the ledger

Campaign “Merdeka AUA Sprint” requires RM 50,000 Production between 2026-08-01 and 2026-08-31. Nurul has RM 41,000 confirmed. Tablet shows a RM 9,000 gap. Confirming S1 (+10,000) closes the gap. HQ achievers list includes Nurul. No screen shows a different contribution.

### S12 — HQ tape equals ledger

Before S1 confirm, national MTD Production is X. After S1 confirm, it is X + 10,000. Region “Klang Valley” increases by the same. Module 6 does not round-trip a cached metric.

### S13 — Group Leader scope

Group Leader Mei sees Nurul’s Book and Hafiz’s Book, not Arun’s (other group). Her sales module shows group Production as the sum of her Advisers’ Production, not a third series of numbers.

### S14 — Rejected NTB

Ops rejects Arun’s NTB for an unreadable IC photo. Lim remains NTB with reason. Arun replaces the photo and submits again. No second Investor ID is minted until confirm.

## 6. Boundary

**In this context:** field identity, Book, NTB, Orders, Compliance, Campaigns, CPD evidence, Circulars, the sales ledger, the legacy seam as a file exchange.

**Not in this context:** official NAV calculation, GL posting, custodian/trustee settlement, public Investor portal, omnibus rebalancing, multi-asset aggregation, live EPF, live market data.

Those belong to finance, registry, or later programmes. OMNI may *display* imported numbers from them. It may not *author* them.

## 7. Decision log (domain only)

| Decision | Why |
|---|---|
| Adviser, not Agent | The UI and the licence are adviser-shaped; “agent” is the source-slide word and an identity-directory field at most |
| NTB / ETB kept | Source language of the integration slide; maps cleanly to registry-absent vs registry-present |
| Switch is one Order | Advisers think one instruction; two Orders would let one leg confirm alone |
| EPF is Subscribe only | Keeps BR-04 testable; EPF Switch is a later product fight |
| Production ≠ Switch, ≠ Redeem | House growth is new money in |
| One registry seam | Three internal cores in the simulator must not become three OMNI services |
| Frozen clock | Campaign, CPD, and tape would rot on a live calendar |

---

*When a term is added or renamed, update this page, then `CONTEXT.md`, then any FRS row that quotes it.*
