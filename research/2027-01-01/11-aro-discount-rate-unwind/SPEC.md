# SPEC — Asset retirement obligation discount-rate unwind
B — Domestic/global quant | US energy and industrial credit | 11 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-11-01 decision and falsifiable hypothesis
Reported decommissioning liability changes mix accretion, revisions and cash settlement; extract genuine future cash burden for credit analysis.
H1: 10% lower next-year cash settlement MAE; ≥98% audited extraction precision, ≥60% issuer coverage. H0: not materially improved or unsafe.
## REQ-11-02 mathematical contract
A_t=A_{t−1}+Acc_t+New_t+Rev_t−Cash_t+u_t; A liability, Acc accretion, New new obligations, Rev estimate revisions, Cash settlements, u unexplained residual. Forecast cash with nonnegative hazard weights; liability is not undiscounted cash.
## REQ-11-03 data
CIK, accession, ARO rollforward items, forecast horizon, cash settlement, filing_acceptance. At filing dissemination; original filings not restated retrospectively; targets from future filings
## NFR-11-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-11-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-11-01 baseline and acceptance
Lagged total ARO and capital expenditure → Accession-aware liability bridge and panel regression → Interval cashflow model with vintage discount and timing uncertainty. 10% lower next-year cash settlement MAE; ≥98% audited extraction precision, ≥60% issuer coverage.
Risks: Mergers, disposals, classification changes and missing closed issuers; accretion not cash. Illustrative, undiscounted 24-month project ROI only: budget $115k (development/data/maintenance), annual net benefit $125k after direct execution friction, launch delay 4 months, driver $250m monitored credit exposure × 5 bp assumed annual decision value. ROI=(B*(24-d)/12-C)/C=81.2%; at 50% benefit -9.4%; zero benefit −100%; annual break-even $69.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
