# README — Repo outstanding-to-turnover dwell-time bounds
A — Securities finance | European repo | 09 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: A — Securities finance; European repo; score 90/100.

Problem/decision: High turnover may reflect short duration rather than increased outstanding financing; stock/flow ratio needs matched populations and time averages.

Hypothesis/go threshold: 90% synthetic interval coverage and 10% better interval score than naive ratio; no marketwide point estimate when scopes differ. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: Under stationarity and matched entry flow V, mean notional-weighted dwell D=E[S]/E[V]; with S∈[S_L,S_U], V∈[V_L,V_U], D∈[S_L/V_U,S_U/V_L]; V>0; adjust for both-side counting, open trades and sample scope.

Baseline: Raw snapshot stock/average turnover ratio. Candidate: Interval Little-law accounting with coverage flags. Advanced: Renewal model with nonstationarity and tenor-specific censoring.

Input contract: sample_id, snapshot_date, stock, flow_window, entry_turnover, side_basis, release_date, tenor. Timing: Semiannual after survey publication; snapshot is not average stock; stress alternative bounds. Leakage/survivorship risks: Double-counted repos, unmatched sample, estimated turnover, renewal counted as new entry.

1. Public first: ICMA survey October 13 2026 reports outstanding stock; pulse reports estimated turnover; December observation not yet verified. Verified source pages (not datasets downloaded):
- https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/market-data/icma-european-repo-market-survey/
- https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/icma-ercc-repo-market-pulse/
2. Licensed: licensed matched trade and outstanding series. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned matched turnover and daily stock snapshots. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $105k (development/data/maintenance), annual net benefit $70k after direct execution friction, launch delay 5 months, driver 700 capacity reviews × $100. ROI=(B*(24-d)/12-C)/C=5.6%; at 50% benefit -47.2%; zero benefit −100%; annual break-even $66.3k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; public methodology prototype, point estimate blocked. Publication contribution: Partial identification of funding turnover and duration. Novelty screen: Not cleared migration: stock-flow residence time and turnover measurement.

