# 15 — Taiwan export orders production-location bridge

Category: B — Domestic & Global Markets | Priority 93/100 | Taiwan macro and Asian electronics equities

## Problem and decision
Export orders received by domestic firms can be fulfilled offshore; distinguish local production demand from overseas order growth.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% lower three-month industrial production RMSE versus raw orders; sector holdout stability. Otherwise fail or inconclusive for insufficient support. Business value: $180m monitored exposure x 5 bp hypothetical decision value (hypothetical).

## Mathematical design
D_t=sum_s O_s,t*w_s,v; O product-sector order value, w latest published domestic production share in [0,1]; foreign component O-D. Predict industrial output growth with distributed lags; no firm allocation from aggregate shares.

## Methods
Baseline: Aggregate export orders growth. Suggested candidate: Frozen-vintage production-location weighted orders. Advanced challenger: Hierarchical measurement-error model with bounds on changing production shares.

## Data and timing
Public: MOEA annual survey reports production geography; monthly sector order and output history still to collect.
Licensed: Issuer segment revenue and historical equity returns.
Permissioned: Optional approved exposure for risk decisions.
Decision clock: Use survey only after June 30 2026 publication or earlier respective vintage; monthly orders at actual release.
Leakage/survivorship: Backfilling new annual weights, selection of surviving manufacturers, orders canceled.
- https://mnscdn.moea.gov.tw/MNS/populace/news/News.aspx?kind=1&menu_id=40&news_id=123175 — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 105; annual benefit 90 net of incremental execution frictions, launch delay 5 months; driver $180m monitored exposure x 5 bp hypothetical decision value. Undiscounted ROI = (B*(24-d)/12-C)/C = +35.7%; at 50% benefit -32.1%; zero benefit -100%; break-even annual benefit 66.3k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: Medium; strong public prototype if monthly series secured. Publication potential: Geographic production versus order-recipient distinction; originality unverified. Novelty: Unlike Vietnam DVA and Korean export unit value: where orders are produced, not domestic content or prices.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
