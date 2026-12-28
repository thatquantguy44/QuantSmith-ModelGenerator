# 10 — Cleared SFT margin parameter-versus-position change attribution

Category: A — Securities Finance | Priority 87/100 | US/EU cleared securities financing

## Problem and decision
Margin jumps combine portfolio movement and changes to CCP margin parameters; isolate drivers to improve liquidity planning rather than attributing all to new trades.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: Exact attribution on supported synthetic cases, 10% lower margin-change MAE and 20% fewer unexplained review dollars. Otherwise fail or inconclusive for insufficient support. Business value: 800 avoided reviews x $100 net cost (hypothetical).

## Mathematical design
M(P,theta); phi_P=0.5*[M(P1,t0)-M(P0,t0)+M(P1,t1)-M(P0,t1)]; phi_theta=DeltaM-phi_P; P portfolio, theta approved parameter/model version. If counterfactual valuations unavailable return unidentified residual; same units and model scope.

## Methods
Baseline: Explain change using notional change only. Suggested candidate: Two-factor symmetric attribution and versioned margin adapter. Advanced challenger: Multi-factor Shapley bridge with bounded residuals and stress simulation.

## Data and timing
Public: BIS transparency policy and public repo aggregates; not access to CCP calculator parameters.
Licensed: Authorized margin calculator access and market data.
Permissioned: Portfolio snapshots, model parameter vintages, realized margin and approved scenario valuations.
Decision clock: At margin publication using both archived parameter versions; no future parameter release in forecast.
Leakage/survivorship: Current calculator overwrites historical parameters; nonlinear interaction ignored.
- https://www.bis.org/publications/transparency-and-responsiveness-initial-margin-centrally-cleared-markets-review-and-policy-proposals — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/ — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 135; annual benefit 80 net of incremental execution frictions, launch delay 7 months; driver 800 avoided reviews x $100 net cost. Undiscounted ROI = (B*(24-d)/12-C)/C = -16.0%; at 50% benefit -58.0%; zero benefit -100%; break-even annual benefit 95.3k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: High; calculator permission gate. Publication potential: Decomposing margin model risk from trading risk; originality unverified. Novelty: Prior marginal IM attribution concerns trades; this isolates model version change versus portfolio change.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
