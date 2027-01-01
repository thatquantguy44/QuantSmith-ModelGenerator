# README — TRACE capped trade-size liquidity inference
B — Domestic/global quant | US corporate bond execution | 17 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: B — Domestic/global quant; US corporate bond execution; score 90/100.

Problem/decision: Disseminated capped volumes distort estimates of block liquidity and impact; capped trades are lower bounds rather than exact size.

Hypothesis/go threshold: 10% lower size distribution CRPS on licensed uncapped holdout; 5% lower cost in defensible replay at fill noninferiority 2 pp. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: Likelihood L=Π_uncapped f(q_i|X_i) Π_capped Pr(Q_i≥c_i|X_i); q par, c applicable cap, X issue/market features. Impact policy chooses size x≤approved participation and risk limits; no depth inferred solely from prints.

Baseline: Treat displayed size as exact. Candidate: Right-censored size distribution plus impact regression. Advanced: Joint censored size-impact model with missing-trade sensitivity.

Input contract: bond_id, execution_ts, dissemination_ts, cap_rule, displayed_par, corrected_flag, licensed_uncapped_par. Timing: Before order placement; only disseminated prints and contemporaneous cap rule; delayed full-size data labels. Leakage/survivorship risks: Using later uncapped volume as feature; cancellations; changed thresholds; print ≠ order depth.

1. Public first: FINRA public TRACE description, not free full-size historical data. Verified source pages (not datasets downloaded):
- https://syndication.finra.org/content/what-trace-and-how-can-it-help-me
2. Licensed: licensed uncapped historical TRACE and executable quotes. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned execution parent orders and fills. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $155k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 7 months, driver $500m annual eligible turnover × 2 bp. ROI=(B*(24-d)/12-C)/C=-8.6%; at 50% benefit -54.3%; zero benefit −100%; annual break-even $109.4k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: High difficulty; historical full-size access blocked. Publication contribution: Censored observations and fixed-income liquidity estimation. Novelty screen: Prior TRACE ETF NAV dislocation differs: censor-aware block sizing.

