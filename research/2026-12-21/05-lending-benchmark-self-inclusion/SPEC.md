# 05 — Securities-Lending Benchmark Self-Inclusion Bias

**A — Securities finance | US/EU equity lending | Priority 93/100 | Proposal only**

## Testable economics
Peer performance can be mechanically compressed if the evaluated lender contributes to its own benchmark.
H1: Leave-one-participant-out benchmark cuts known self-inclusion bias by 50% on independently adjudicated aggregates and improves holdout fee attribution MAE by 10%.
H0: candidate does not achieve preregistered improvement subject to hard constraints.
Given weighted mean B=sum_j w_j f_j/W, B_-k=(WB-w_k f_k)/(W-w_k) for W>w_k. Bias B-B_-k; if contributor shares unknown bound using approved maximum weight and fee range; no reconstruction of confidential contributors.
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $120k; launch month 5; annual net operating benefit $100k, assumption 500 annual attribution investigations × $200 net saved effort. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +31.9%; 50% realization -34.0%; zero benefit −100%; break-even annual benefit $75.8k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.

## Requirements and acceptance
REQ-01: Validate security_id, date, fee, weight, approved peer cohort, coverage, own contribution, fee convention and rights before calculation. AC-01: reject missing required fields/unknown units or release clock.
REQ-02: Implement Published aggregate benchmark and Leave-one-out matched peer estimator on matched decision sets. AC-02: Leave-one-participant-out benchmark cuts known self-inclusion bias by 50% on independently adjudicated aggregates and improves holdout fee attribution MAE by 10%.
REQ-03: Preserve hard constraints from formulation and report abstentions. AC-03: zero seeded illegal/invalid decisions, test Single contributor, unknown weights, cash rebate sign mismatch.
NFR-01: deterministic reproducible manifest with code/config/data hashes; no unapproved raw data export. AC-04: repeated fixed-seed run produces identical outputs within declared numerical tolerance.
Domain fields: security_id, date, fee, weight, approved peer cohort, coverage, own contribution, fee convention. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Risks: Single contributor, unknown weights, cash rebate sign mismatch; selection and survivorship bias from incomplete populations; no causal or tradable claim without identification and executable costs.
