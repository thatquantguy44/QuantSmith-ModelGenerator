# 16 — Peru Anchovy Quota Realization and Fishmeal Feed-Cost Risk

**B — Domestic/global quant | Peru fisheries / global aquaculture equities | Priority 92/100 | Proposal only**

## Testable economics
Allowable catch is not realized fishmeal output; closures, catch rates and conversion yields constrain physical supply.
H1: Closure-adjusted supply forecasts improve seasonal fishmeal import-cost MAE by 10% versus quota-only baseline.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
Q_real=min(Q_quota,sum_d open_d c_d), F=eta Q_real with eta in physically verified yield range. Forecast landed catch rates c_d, open indicator known at cutoff; future closures scenario draws. Feed cost C_i=Fmeal_price × exposure_i; prices not assumed linear in supply.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $135k; launch month 7; annual net operating benefit $85k, assumption $425m hypothetical monitored feed-cost exposure × 2 bp net annual value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = -10.8%; 50% realization -55.4%; zero benefit −100%; break-even annual benefit $95.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate season, region, quota_version, closure notice time, catch tonnes, yield, fishmeal price, importer exposure and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Announced quota × historical average yield and Constrained cumulative catch state model on matched decision sets. AC-02: Closure-adjusted supply forecasts improve seasonal fishmeal import-cost MAE by 10% versus quota-only baseline.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Quota change, juvenile closure, unit mismatch, missing catch not zero.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: season, region, quota_version, closure notice time, catch tonnes, yield, fishmeal price, importer exposure. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Quota change, juvenile closure, unit mismatch, missing catch not zero; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
