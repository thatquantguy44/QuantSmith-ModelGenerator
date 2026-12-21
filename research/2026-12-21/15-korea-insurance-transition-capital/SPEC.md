# 15 — Korea Insurer K-ICS Transitional-Capital Dependence

**B — Domestic/global quant | Korean insurance equities and credit | Priority 93/100 | Proposal only**

## Testable economics
Reported solvency ratios after transitional relief can mask sensitivity to phase-out or capital composition changes.
H1: Transition-adjusted solvency features improve four-quarter capital-action Brier score by 10% versus headline K-ICS alone.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
For reported available A and required R, ratio S=A/R. Under independently documented relief effects a,r, S0=(A-a)/(R-r) where R-r>0; if only ranges known, compute bounds; classify future dividend reduction/capital issue using lagged S0 and controls.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $140k; launch month 7; annual net operating benefit $100k, assumption $500m hypothetical insurer exposure × 2 bp annual decision value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +1.2%; 50% realization -49.4%; zero benefit −100%; break-even annual benefit $98.8k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate insurer_id, available_capital, required_capital, relief type and amount, disclosure date, capital action and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Headline reported solvency ratio and Bounded transition-adjusted logistic panel on matched decision sets. AC-02: Transition-adjusted solvency features improve four-quarter capital-action Brier score by 10% versus headline K-ICS alone.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Mix before/after relief, denominator zero, retroactive phase-out knowledge.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: insurer_id, available_capital, required_capital, relief type and amount, disclosure date, capital action. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Mix before/after relief, denominator zero, retroactive phase-out knowledge; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
