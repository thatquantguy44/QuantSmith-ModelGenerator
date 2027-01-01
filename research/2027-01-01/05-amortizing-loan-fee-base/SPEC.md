# SPEC — Amortizing agency MBS loan fee base
A — Securities finance | US agency MBS securities lending | 05 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-05-01 decision and falsifiable hypothesis
Avoid persistent loan-fee errors when face value amortizes; factor publication and contractual effective date differ.
H1: 100% seeded convention errors caught and ≥25% lower adjudicated absolute fee error; cent-level reconciliation. H0: not materially improved or unsafe.
## REQ-05-02 mathematical contract
Fee=Σ_d q_original F_{v(d)} P_d/100 × f_d Δ_d; F authorized pool factor, P price per 100 current par, f annual fee, Δ day count; alternative face-value terms explicit; no double factor or retroactive use absent authorization.
## REQ-05-03 data
pool_id, original_face, factor_version, published_at, effective_date, quote_basis, fee, accrual_basis. At daily billing estimate use approved known factor; later corrections separately versioned
## NFR-05-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-05-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-05-01 baseline and acceptance
Static original face fee base → Decimal factor-vintage accrual ledger → Independent cashflow replay with factor-correction reconciliation. 100% seeded convention errors caught and ≥25% lower adjudicated absolute fee error; cent-level reconciliation.
Risks: Latest factor backfill; price already factor adjusted; missing zero-balance pools. Illustrative, undiscounted 24-month project ROI only: budget $100k (development/data/maintenance), annual net benefit $120k after direct execution friction, launch delay 4 months, driver 800 avoided adjustments × $150. ROI=(B*(24-d)/12-C)/C=100.0%; at 50% benefit 0.0%; zero benefit −100%; annual break-even $60.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
