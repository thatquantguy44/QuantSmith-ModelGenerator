# SPEC — Repo outstanding-to-turnover dwell-time bounds
A — Securities finance | European repo | 09 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-09-01 decision and falsifiable hypothesis
High turnover may reflect short duration rather than increased outstanding financing; stock/flow ratio needs matched populations and time averages.
H1: 90% synthetic interval coverage and 10% better interval score than naive ratio; no marketwide point estimate when scopes differ. H0: not materially improved or unsafe.
## REQ-09-02 mathematical contract
Under stationarity and matched entry flow V, mean notional-weighted dwell D=E[S]/E[V]; with S∈[S_L,S_U], V∈[V_L,V_U], D∈[S_L/V_U,S_U/V_L]; V>0; adjust for both-side counting, open trades and sample scope.
## REQ-09-03 data
sample_id, snapshot_date, stock, flow_window, entry_turnover, side_basis, release_date, tenor. Semiannual after survey publication; snapshot is not average stock; stress alternative bounds
## NFR-09-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-09-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-09-01 baseline and acceptance
Raw snapshot stock/average turnover ratio → Interval Little-law accounting with coverage flags → Renewal model with nonstationarity and tenor-specific censoring. 90% synthetic interval coverage and 10% better interval score than naive ratio; no marketwide point estimate when scopes differ.
Risks: Double-counted repos, unmatched sample, estimated turnover, renewal counted as new entry. Illustrative, undiscounted 24-month project ROI only: budget $105k (development/data/maintenance), annual net benefit $70k after direct execution friction, launch delay 5 months, driver 700 capacity reviews × $100. ROI=(B*(24-d)/12-C)/C=5.6%; at 50% benefit -47.2%; zero benefit −100%; annual break-even $66.3k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
