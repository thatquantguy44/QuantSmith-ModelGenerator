# SPEC — Shared collateral liquidation depth budget
A — Securities finance | US corporate bond repo | 07 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-07-01 decision and falsifiable hypothesis
Independent counterparty closeout estimates can double count available market depth during common stress.
H1: 10% lower stressed closeout loss forecast MAE with zero aggregate depth violations. H0: not materially improved or unsafe.
## REQ-07-02 mathematical contract
min_{q_it} Σ_i,t (spread_i q_it+η_i q_it²/D_it)+Σ_i penalty_i residual_i; q sales in scenario, D executable depth, Σ_counterparty q_it≤D_it, residual inventory conservation and approved liquidation windows.
## REQ-07-03 data
scenario_id, bond_id, depth_bucket, holdings_by_netting_set, liquidation_deadline, spread, recovery. Stress decision before scenario; realized trades only labels; no sharing private records
## NFR-07-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-07-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-07-01 baseline and acceptance
Independent per-netting-set liquidation haircut → Joint convex liquidation optimizer → Distributionally robust correlated default and market-depth stress. 10% lower stressed closeout loss forecast MAE with zero aggregate depth violations.
Risks: Survivorship of liquid issues; double-counting dealer quotes; unrealizable fills. Illustrative, undiscounted 24-month project ROI only: budget $165k (development/data/maintenance), annual net benefit $85k after direct execution friction, launch delay 8 months, driver $425m stressed monitored exposure × 2 bp assumed annual value. ROI=(B*(24-d)/12-C)/C=-31.3%; at 50% benefit -65.7%; zero benefit −100%; annual break-even $123.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
