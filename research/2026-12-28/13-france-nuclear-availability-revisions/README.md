# 13 — French nuclear availability revision and power hedge

Category: B — Domestic & Global Markets | Priority 95/100 | France and adjacent European power markets

## Problem and decision
Expected nuclear output revisions alter marginal power scarcity; use publicly timestamped outages only to forecast hedge risk rather than relying on realized generation.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% lower forward spread MAE on held-out winters; 5% lower hedge RMSE after spreads. Otherwise fail or inconclusive for insufficient support. Business value: $190m annual eligible hedge turnover x 5 bp net (hypothetical).

## Mathematical design
z_t,h=sum_u [A_u,t(h)-A_u,t-1(h)]; spread_h=a+b*z_t,h+c*load_forecast+d*fuel+e; A expected MW per unit for delivery h, aggregate comparable MW; hedge size constrained by approved exposure and executable liquidity.

## Methods
Baseline: Seasonal spread plus lagged actual nuclear generation. Suggested candidate: Release-aligned availability revision local projections. Advanced challenger: Scenario dispatch with correlated outage durations and load uncertainty.

## Data and timing
Public: RTE public generation is verified; archival timestamped planned availability messages remain an acquisition gate.
Licensed: Forward power quotes, outage announcement archive if licensed, fuel/CO2 curves.
Permissioned: Optional approved utility hedge exposure.
Decision clock: At first publication of unit availability notice; delivered generation only becomes label after delivery.
Leakage/survivorship: Using actual outage duration as feature, missing canceled notices, correlated weather.
- https://www.rte-france.com/en/data-publications/eco2mix/power-generation-energy-source — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 140; annual benefit 95 net of incremental execution frictions, launch delay 7 months; driver $190m annual eligible hedge turnover x 5 bp net. Undiscounted ROI = (B*(24-d)/12-C)/C = -3.9%; at 50% benefit -51.9%; zero benefit -100%; break-even annual benefit 98.8k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: High; historical outage vintages and forwards needed. Publication potential: Information value of nuclear availability revisions; originality unverified. Novelty: Unlike European interconnector congestion: unit availability forecast revisions as supply shock.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
