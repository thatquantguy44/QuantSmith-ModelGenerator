# 06 — Repo firm-quote validity and execution timing

Category: A — Securities Finance | Priority 91/100 | US Treasury repo RFQ

## Problem and decision
A displayed attractive rate may expire before execution; estimate probability of executable acceptance and select quote timing within authorized rules.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 5% lower all-in execution cost at fill noninferiority within 2 percentage points; no invalid quote selections. Otherwise fail or inconclusive for insufficient support. Business value: $500m annual eligible executed notional x 2 bp net (hypothetical).

## Mathematical design
min_j E[C_j*I(fill)+(C_alt+penalty)*I(no fill)]; P(fill|age,size,tenor,market) via survival; C dollars for same notional/horizon, age measured from actual quote receipt; size <= firm quote size, current validity required.

## Methods
Baseline: Lowest displayed eligible rate at decision. Suggested candidate: Competing-risk quote expiration/rejection survival. Advanced challenger: Conservative policy evaluation with logged propensities and market regimes.

## Data and timing
Public: Aggregate repo rates are context only, not RFQ histories or executable offers.
Licensed: Timestamped executable quotes where licensed.
Permissioned: Firm/indicative flags, quote lifecycle, accept/reject and approved workflow logs.
Decision clock: At RFQ decision before quote expires; do not use eventual execution status as feature.
Leakage/survivorship: Selection of accepted quotes only, unobserved dealer responses and stale indicative quotes.
- https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/ — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 145; annual benefit 100 net of incremental execution frictions, launch delay 7 months; driver $500m annual eligible executed notional x 2 bp net. Undiscounted ROI = (B*(24-d)/12-C)/C = -2.3%; at 50% benefit -51.1%; zero benefit -100%; break-even annual benefit 102.4k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: High; internal logs and counterfactual support required. Publication potential: Duration and selection bias in OTC executable liquidity; originality unverified. Novelty: Unlike disclosure width and financing execution shortfall: validity survival governs timing.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
