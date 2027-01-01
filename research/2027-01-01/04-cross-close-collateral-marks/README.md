# README — Asynchronous collateral close-to-close margin basis
A — Securities finance | US/Asia cross-border repo | 04 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: A — Securities finance; US/Asia cross-border repo; score 89/100.

Problem/decision: Distinguish genuine collateral deterioration from marks taken at different local closes; provide a synchronized diagnostic without overriding required official marks.

Hypothesis/go threshold: 10% lower synchronized mark MAE and 20% fewer false diagnostic alerts; no official margin suppression. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: V*_t=Σ_i q_i P_i(t_i) FX_i(t_i)(1-h_i)(1+β_i r_proxy(t_i,t)); q units, prices local, FX base per local, h haircut; proxy return estimated only from past overlaps; uncertainty bands and official margin remain authoritative.

Baseline: Carry last official marks unchanged. Candidate: As-of proxy-adjusted valuation interval. Advanced: State-space asynchronous observation filter with regime-specific uncertainty.

Input contract: instrument_id, close_ts, price, FX_ts, proxy_ticks, official_mark_at, collateral_qty. Timing: Compute at scheduled review; use only then-observed proxy prices, next common mark for labels. Leakage/survivorship risks: Future market close leakage; stale FX; proxy hedge error during holidays.

1. Public first: OFR collateral/tenor context; no synchronized instrument prices. Verified source pages (not datasets downloaded):
- https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/
- https://doi.org/10.1093/rof/rfae033
2. Licensed: licensed timestamped prices, FX and proxies. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned official marks and alert adjudication. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $120k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 5 months, driver 900 avoided reviews × $100. ROI=(B*(24-d)/12-C)/C=18.8%; at 50% benefit -40.6%; zero benefit −100%; annual break-even $75.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium-high difficulty; diagnostic only. Publication contribution: Asynchronous collateral measurement error. Novelty screen: Distinguish stale-mark quarantine from predictable asynchronous market-close basis.

