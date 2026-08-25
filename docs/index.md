---
title: Home
nav_order: 1
description: OMNI — Advisor Sales Management Platform for Meridian Invest
permalink: /
---

# OMNI

Advisor Sales Management Platform for **Meridian Invest**.

A field-sales system for licensed unit-trust Advisers: tablet in the Book, HQ watching the country, a deliberate file seam to a simulated registry. Orders originate here. Holdings and prices are imported. Advisers work online and offline.

This site is the specification. Code lives in the same repository.

## Read in this order

1. [Business Requirements]({{ site.baseurl }}/brs) — why it exists, who it is for, what “done” means
2. [Functional Requirements]({{ site.baseurl }}/frs) — what it must do, by module, with IDs
3. [Domain]({{ site.baseurl }}/domain) — the words, the model, the scenarios
4. [Architecture]({{ site.baseurl }}/architecture) — hexagonal plan, seams, and monorepo layout
5. [Source slides]({{ site.baseurl }}/source) — the four pictures this programme was restated from

## Programme lock

| | |
|---|---|
| House | Meridian Invest (fictional) |
| Product | OMNI |
| Surfaces | Adviser tablet + HQ web |
| Spine | NTB / ETB / offline Order |
| Legacy | CSV seam into a simulator, not a live host |
| Clock | Frozen at 2026-08-25 |
| Branding | Original. No third-party marks in the product UI |

## Spine demo (success test)

The BRS is satisfied when this script runs without apology:

1. Adviser goes offline, registers an NTB, queues a Subscribe.
2. Sync. HQ ops sees the Order. The simulator shows an export file.
3. Ops confirms. National tape moves. The Book shows the Holding after import.
4. An Adviser below CPD threshold is refused a Subscribe and is still allowed to Redeem.
5. Module 6 figures match the sales ledger for the frozen clock.

## Repository layout

```
.
├── CONTEXT.md          # glossary for code
├── docs/               # this site (BRS, FRS, Domain, Architecture)
└── (apps and packages follow)
```
