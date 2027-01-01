# SPEC — Remittance fee wedge and recipient-currency cash receipts
B — Domestic/global quant | Emerging-market FX, Mexico/Central America | 16 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-16-01 decision and falsifiable hypothesis
The same gross remittance value can yield different recipient purchasing power when corridor fees and FX spreads vary.
H1: 10% lower next-quarter comparable net-receipt forecast MAE; if target unavailable stop, no tradable FX claim. H0: not materially improved or unsafe.
## REQ-16-02 mathematical contract
NetReceipt_{c,t}=Gross_{c,t}(1−κ_{c,v}) × FX_{c,t}; κ effective cost share from known corridor survey vintage, 0≤κ≤1; distinguish sender-paid from deducted fees, report scenario bounds. Forecast official comparable receipts only if definitions align.
## REQ-16-03 data
corridor, survey_quote_date, release_ts, cost_component, flow, fx, fee_incidence. At actual quarterly survey publication; no latest fee backfill; flow release lag
## NFR-16-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-16-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-16-01 baseline and acceptance
Gross flows, seasonality and FX → Corridor-weighted cost scenario regression → Hierarchical fee-incidence bounds and selection sensitivity. 10% lower next-quarter comparable net-receipt forecast MAE; if target unavailable stop, no tradable FX claim.
Risks: Survey quote not transaction; official flows may already net costs; route selection. Illustrative, undiscounted 24-month project ROI only: budget $130k (development/data/maintenance), annual net benefit $65k after direct execution friction, launch delay 7 months, driver $130m monitored exposure × 5 bp hypothetical decision value. ROI=(B*(24-d)/12-C)/C=-29.2%; at 50% benefit -64.6%; zero benefit −100%; annual break-even $91.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
