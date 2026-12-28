# 19 — VIX settlement SOQ versus opening-index hedge basis

Category: B — Domestic & Global Markets | Priority 89/100 | US volatility derivatives

## Problem and decision
Final settlement can differ from ordinary opening VIX observations because it uses a special opening quotation; estimate settlement hedge basis before auction.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% lower settlement basis pinball loss; cost-adjusted hedge RMSE improvement at equal margin. Otherwise fail or inconclusive for insufficient support. Business value: $160m annual eligible hedge turnover x 5 bp net (hypothetical).

## Mathematical design
b_t=SOQ_t-VIX_open,t; Q_tau(b_t|X_pre)=a+b*X_pre; X pre-settlement option quote coverage/spreads and term structure; hedge x minimizes E[(L_s-x H_s)^2]+c|x| subject to approved positions and margin. Settlement prices labels only.

## Methods
Baseline: Previous close or ordinary opening VIX forecast. Suggested candidate: Pre-auction quantile basis model. Advanced challenger: Scenario option-strip replication with missing-opening and liquidity uncertainty.

## Data and timing
Public: Cboe publishes settlement series and methodology; executable pre-auction option quotes remain licensed.
Licensed: Timestamped SPX options, VIX futures, auction order and opening quote histories.
Permissioned: Approved hedge exposure and order limits for shadow validation.
Decision clock: Before settlement auction order cutoff; SOQ and ordinary open are later outcomes.
Leakage/survivorship: Using opening constituents or final strike set not observable at decision; expiries missing.
- https://www.cboe.com/markets/us/futures/market-statistics/vix-settlement-series — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://www.cboe.com/tradable_products/vix/faqs — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 145; annual benefit 80 net of incremental execution frictions, launch delay 7 months; driver $160m annual eligible hedge turnover x 5 bp net. Undiscounted ROI = (B*(24-d)/12-C)/C = -21.8%; at 50% benefit -60.9%; zero benefit -100%; break-even annual benefit 102.4k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: High; licensed intraday data needed. Publication potential: Settlement basis caused by price formation mechanism; originality unverified. Novelty: Unlike general options expiry open-interest and closing auction execution: VIX special settlement calculation.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
