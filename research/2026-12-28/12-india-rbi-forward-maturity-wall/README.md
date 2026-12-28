# 12 — India RBI forward FX maturity-wall and hedge risk

Category: B — Domestic & Global Markets | Priority 96/100 | India INR and local rates

## Problem and decision
Spot FX intervention alone omits outstanding forward commitments; test whether near-term maturity mix improves currency liquidity risk forecasts.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% lower one-month tail pinball loss; cost-adjusted hedge RMSE improvement without higher gross exposure. Otherwise fail or inconclusive for insufficient support. Business value: $200m eligible hedge turnover x 5 bp assumed net value (hypothetical).

## Mathematical design
z_t=(S_short,<=1m - S_long,<=1m)/max(reserves_t,epsilon); Q_tau(|r_INR,t+h|)=a+b*z_t+c*X_t; S USD forward sale/purchase stocks (positive magnitudes), reserves in USD, r INR return; do not equate net forward stock with imminent cash settlement.

## Methods
Baseline: Lagged INR volatility, spot intervention and rates. Suggested candidate: Release-aligned quantile panel/time-series model. Advanced challenger: State-space maturity roll-down with unknown new trades bounded.

## Data and timing
Public: RBI describes monthly outstanding forward maturity buckets; actual execution/roll dates unavailable.
Licensed: Timestamped INR spot/forward executable spreads and volatility.
Permissioned: Approved hedge book optional for shadow allocation.
Decision clock: At monthly bulletin publication, not reference month-end; daily hold-last-vintage features.
Leakage/survivorship: Intervention endogeneity, revised data and sign/maturity mismatches.
- https://rbi.org.in/scripts/PublicationsView.aspx?Id=24094 — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 125; annual benefit 100 net of incremental execution frictions, launch delay 5 months; driver $200m eligible hedge turnover x 5 bp assumed net value. Undiscounted ROI = (B*(24-d)/12-C)/C = +26.7%; at 50% benefit -36.7%; zero benefit -100%; break-even annual benefit 78.9k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: Medium-high; public structural prototype feasible. Publication potential: FX reserve management maturity versus spot-intervention signal; originality unverified. Novelty: Unlike Japan FX intervention persistence and Norway fiscal conversion, identifies maturity composition of forward stock.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
