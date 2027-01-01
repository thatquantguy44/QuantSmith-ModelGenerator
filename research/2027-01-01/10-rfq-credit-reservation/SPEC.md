# SPEC — Concurrent SFT RFQ credit reservation races
A — Securities finance | US repo and stock loan | 10 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-10-01 decision and falsifiable hypothesis
Simultaneous firm quote commitments may individually pass credit checks but collectively exceed an approved limit; reserve exposure until quote expires or is accepted.
H1: Zero seeded limit overshoots; 20% fewer false rejections at no increased actual limit breaches; synthetic p99 <100 ms target. H0: not materially improved or unsafe.
## REQ-10-02 mathematical contract
E_c(t)+Σ_j R_j(t)≤L_c(t); R_j≥0 contingent incremental exposure under approved conservative scenario; atomic reserve/release/convert, no netting without authorization; optimize accepted net contribution subject to limits.
## REQ-10-03 data
credit_scope, quote_id, expiry_ts, exposure_delta, reservation_status, event_version, limit_version. At firm commitment, atomic limit and reservation snapshot; release only confirmed expiry/cancel
## NFR-10-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-10-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-10-01 baseline and acceptance
Independent pre-trade snapshot check → Serializable reservation state machine and race replay → SMT concurrency model plus opportunity-cost admission policy. Zero seeded limit overshoots; 20% fewer false rejections at no increased actual limit breaches; synthetic p99 <100 ms target.
Risks: Counting accepted trades and reserved quote twice; out-of-order acknowledgements; quote cancellation not final. Illustrative, undiscounted 24-month project ROI only: budget $105k (development/data/maintenance), annual net benefit $125k after direct execution friction, launch delay 4 months, driver 1,000 avoided false reviews × $125. ROI=(B*(24-d)/12-C)/C=98.4%; at 50% benefit -0.8%; zero benefit −100%; annual break-even $63.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
