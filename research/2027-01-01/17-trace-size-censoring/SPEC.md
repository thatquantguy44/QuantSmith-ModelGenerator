# SPEC — TRACE capped trade-size liquidity inference
B — Domestic/global quant | US corporate bond execution | 17 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-17-01 decision and falsifiable hypothesis
Disseminated capped volumes distort estimates of block liquidity and impact; capped trades are lower bounds rather than exact size.
H1: 10% lower size distribution CRPS on licensed uncapped holdout; 5% lower cost in defensible replay at fill noninferiority 2 pp. H0: not materially improved or unsafe.
## REQ-17-02 mathematical contract
Likelihood L=Π_uncapped f(q_i|X_i) Π_capped Pr(Q_i≥c_i|X_i); q par, c applicable cap, X issue/market features. Impact policy chooses size x≤approved participation and risk limits; no depth inferred solely from prints.
## REQ-17-03 data
bond_id, execution_ts, dissemination_ts, cap_rule, displayed_par, corrected_flag, licensed_uncapped_par. Before order placement; only disseminated prints and contemporaneous cap rule; delayed full-size data labels
## NFR-17-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-17-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-17-01 baseline and acceptance
Treat displayed size as exact → Right-censored size distribution plus impact regression → Joint censored size-impact model with missing-trade sensitivity. 10% lower size distribution CRPS on licensed uncapped holdout; 5% lower cost in defensible replay at fill noninferiority 2 pp.
Risks: Using later uncapped volume as feature; cancellations; changed thresholds; print ≠ order depth. Illustrative, undiscounted 24-month project ROI only: budget $155k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 7 months, driver $500m annual eligible turnover × 2 bp. ROI=(B*(24-d)/12-C)/C=-8.6%; at 50% benefit -54.3%; zero benefit −100%; annual break-even $109.4k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
