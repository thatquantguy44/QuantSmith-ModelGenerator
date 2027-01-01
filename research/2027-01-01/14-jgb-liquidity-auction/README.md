# README — JGB liquidity-enhancement auction off-the-run liquidity
B — Domestic/global quant | Japan rates | 14 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: B — Domestic/global quant; Japan rates; score 93/100.

Problem/decision: Additional supply via liquidity-enhancement auctions may change cash-bond liquidity independently of outright yield direction.

Hypothesis/go threshold: 10% lower five-session spread MAE; causal interpretation requires pretrend and allocation identification. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: Δliq_{i,t+h}=α_i+δ_t+β A_i/Float_i+γX_i+ε; A awarded face after result, Float pre-event outstanding, liq executable spread or price-impact measure; matched nonawarded eligible controls, pre-event weights fixed.

Baseline: Age, duration and lagged liquidity. Candidate: Matched event panel and local projections. Advanced: Selection-adjusted auction allocation model and placebo maturity buckets.

Input contract: JGB_issue, auction_bucket, announced_size, awarded_face, result_ts, float, bid_ask. Timing: Decision after auction result for next session; no future allocations in pre-event strategy. Leakage/survivorship risks: Endogenous targeting of illiquid bonds; missing quote days; future float.

1. Public first: Japan MOF December 14 meeting minutes discuss Q1 2027 liquidity enhancement auction sizes; proposed, not realized. Verified source pages (not datasets downloaded):
- https://www.mof.go.jp/english/about_mof/councils/jgbsp/pd-122nd.html
2. Licensed: licensed issue-level prices, quotes, float histories. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned execution cost estimates optional. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $135k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 6 months, driver $450m annual bond turnover × 2 bp. ROI=(B*(24-d)/12-C)/C=0.0%; at 50% benefit -50.0%; zero benefit −100%; annual break-even $90.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: High difficulty; market-data dependent. Publication contribution: Targeted sovereign issuance and secondary liquidity. Novelty screen: Not Treasury reopening specialness: Japanese cash-bond liquidity and duration hedge execution.

