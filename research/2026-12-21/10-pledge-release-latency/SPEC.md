# 10 — Post-Maturity Pledge Release Latency and Reuse Readiness

**A — Securities finance | US collateral financing | Priority 88/100 | Proposal only**

## Testable economics
A repo maturity or margin withdrawal request does not ensure that collateral is immediately free for a new transaction.
H1: Release-aware forecasts reduce false available inventory by 30% and weighted idle collateral value-hours by 10% at zero unauthorized allocations.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
For lot i, T_i=confirmed release time minus eligible maturity/request time. Estimate P(T_i<=h|X). Define available A_i(t)=q_i 1{confirmed legal release by t}; recommendations may forecast readiness but execution requires A_i. Optimize planning cost of idle value-hours plus contingent replacement fees.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $115k; launch month 4; annual net operating benefit $100k, assumption 1,000 avoidable replacement/idle incidents × $100 net per year. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +44.9%; 50% realization -27.5%; zero benefit −100%; break-even annual benefit $69.0k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate lot_id, obligation_id, maturity_at, withdrawal_request_at, confirmation_at, restriction_status, balance and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Assume maturity releases collateral and Survival model plus hard availability state machine on matched decision sets. AC-02: Release-aware forecasts reduce false available inventory by 30% and weighted idle collateral value-hours by 10% at zero unauthorized allocations.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Maturity without release, rejected withdrawal, collateral reuse rights unclear.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: lot_id, obligation_id, maturity_at, withdrawal_request_at, confirmation_at, restriction_status, balance. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Maturity without release, rejected withdrawal, collateral reuse rights unclear; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
