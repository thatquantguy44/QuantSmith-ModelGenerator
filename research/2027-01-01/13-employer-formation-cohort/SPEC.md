# SPEC — US employer formation cohort and small-business credit
B — Domestic/global quant | US macro and regional banks | 13 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-13-01 decision and falsifiable hypothesis
Business applications may not convert into employers; high-propensity and wage-planned cohorts may improve future credit-demand forecasts.
H1: 10% lower next-four-quarter employer formation RMSE; secondary bank credit MAE improvement preregistered. H0: not materially improved or unsafe.
## REQ-13-02 mathematical contract
F_t=Σ_k A_{t−k}p_k+u_t; A applications, F realized employer formations, p_k≥0, Σp≤1 over horizon; separate high-propensity subgroup without double counting; future bank loan growth panel y=α+β Fhat+γX.
## REQ-13-03 data
region, NAICS, application_cohort, subtype, release_date, realized_formation, loan_growth. Monthly at actual Census release; projected formations are baseline features not realized labels
## NFR-13-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-13-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-13-01 baseline and acceptance
Total applications and lagged lending growth → Constrained cohort conversion regression → Hierarchical nowcast with vintage and composition uncertainty. 10% lower next-four-quarter employer formation RMSE; secondary bank credit MAE improvement preregistered.
Risks: Revised seasonal factors; cohort labels mature after holdout; overlapping high-propensity categories. Illustrative, undiscounted 24-month project ROI only: budget $100k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 4 months, driver $180m monitored bank exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=50.0%; at 50% benefit -25.0%; zero benefit −100%; annual break-even $60.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
