# 20 — Indonesia biodiesel mandate palm oil exportable surplus

Category: B — Domestic & Global Markets | Priority 88/100 | Indonesia / Malaysian palm oil, global edible-oil and commodity FX risk

## Problem and decision
A blending mandate can redirect palm oil from exports to fuel; realized blending and feedstock conversion matter more than policy headline alone.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% lower quarterly export-volume MAE and 10% lower spread MAE if licensed; physical balance zero violations. Otherwise fail or inconclusive for insufficient support. Business value: $160m monitored commodity exposure x 5 bp annual decision value (hypothetical).

## Mathematical design
X_s=max(0,Q_s+S0_s-Food_s-Other_s-B_s/k_s-S1_s); B biodiesel liters actually produced, k liters per tonne feedstock, Q production, S stocks, all other terms tonnes; X exportable surplus bound, not actual exports; constrain all flows nonnegative and physically feasible.

## Methods
Baseline: Seasonal production and export growth. Suggested candidate: Vintage material-balance scenario model. Advanced challenger: Stochastic policy compliance, subsidy and substitution model.

## Data and timing
Public: USDA Aug 5 2026 GAIN report describes B50 and forecasts domestic use; forecast is not realized demand.
Licensed: Executable palm/soy oil futures, freight and FX prices.
Permissioned: Optional approved commodity hedge limits.
Decision clock: At publication of policy or USDA report; monthly actual consumption/catch-up data only after release.
Leakage/survivorship: Assuming announced allocation equals blending, crop-year mismatch, double-counting stocks.
- https://fas.usda.gov/data/gain/2026/08/indonesia-oilseeds-and-products-update — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 125; annual benefit 80 net of incremental execution frictions, launch delay 6 months; driver $160m monitored commodity exposure x 5 bp annual decision value. Undiscounted ROI = (B*(24-d)/12-C)/C = -4.0%; at 50% benefit -52.0%; zero benefit -100%; break-even annual benefit 83.3k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: Medium-high; public balance prototype, trading conditional. Publication potential: Policy-induced domestic absorption and cross-commodity substitution; originality unverified. Novelty: Unlike Malaysia palm-soy spread and nickel conversion: biodiesel policy fulfillment drives export wedge.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
