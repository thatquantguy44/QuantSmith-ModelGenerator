# 14 — US Duty Drawback Lag and Net Tariff Exposure

**B — Domestic/global quant | US import/export industrial equities | Priority 94/100 | Proposal only**

## Testable economics
Gross duties may overstate net tariff burden when eligible refunds are received with a lag; aggregate trade data cannot establish company claims.
H1: Evidence-backed refund bounds improve next-quarter cash-flow margin MAE by 10% over gross tariff proxy, with 98% extraction precision.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
Net cash burden C_t=D_t-R_t, R_t=sum_k q_k d_k e_k a_k where d eligible duty per unit, e verified eligible fraction, a observed paid indicator; unknown e/a produce [0, eligible upper bound]. Forecast refund lag separately; never infer entitlement from exports alone.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $135k; launch month 6; annual net operating benefit $100k, assumption $500m hypothetical industrial coverage × 2 bp annual net decision benefit. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +11.1%; 50% realization -44.4%; zero benefit −100%; break-even annual benefit $90.0k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate HTS code, tariff rate, import/export aggregates, issuer disclosure, eligible program, refund filing/payment evidence and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Gross import duty proxy and Partial-identification net cash burden model on matched decision sets. AC-02: Evidence-backed refund bounds improve next-quarter cash-flow margin MAE by 10% over gross tariff proxy, with 98% extraction precision.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Ineligible tariff, duplicate claims, retroactive tariff revisions, export not qualifying.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: HTS code, tariff rate, import/export aggregates, issuer disclosure, eligible program, refund filing/payment evidence. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Ineligible tariff, duplicate claims, retroactive tariff revisions, export not qualifying; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
