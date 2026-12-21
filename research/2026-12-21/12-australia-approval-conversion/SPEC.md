# 12 — Australian Building Approval-to-Commencement Conversion and Supplier Demand

**B — Domestic/global quant | Australian equities and macro | Priority 96/100 | Proposal only**

## Testable economics
Building approvals need not translate into starts or materials revenue; cancellation and delay vary by building type.
H1: Cohort conversion model reduces next-two-quarter starts RMSE by 10% versus lagged approvals regression.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
Let A_rt approvals cohort; S_rt=sum_{k=0}^K A_r,t-k p_rk + u_rt, p>=0, sum_k p<=1, u captures unmatched series/revisions not assumed cancellations. Exposure F_i=sum_r w_ir S_rt with predetermined weights.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $110k; launch month 5; annual net operating benefit $100k, assumption $500m hypothetical sector exposure × 2 bp annual net decision benefit. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +43.9%; 50% realization -28.0%; zero benefit −100%; break-even annual benefit $69.5k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate region, building_type, approval_count, commencements, completion_count, release_version, issuer geography and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Lagged approvals and prior starts and Constrained distributed-lag cohort model on matched decision sets. AC-02: Cohort conversion model reduces next-two-quarter starts RMSE by 10% versus lagged approvals regression.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Revised approvals, inconsistent units, incomplete quarter, seasonal change.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: region, building_type, approval_count, commencements, completion_count, release_version, issuer geography. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Revised approvals, inconsistent units, incomplete quarter, seasonal change; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
