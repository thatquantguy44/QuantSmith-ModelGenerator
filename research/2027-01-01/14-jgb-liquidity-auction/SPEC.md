# SPEC — JGB liquidity-enhancement auction off-the-run liquidity
B — Domestic/global quant | Japan rates | 14 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-14-01 decision and falsifiable hypothesis
Additional supply via liquidity-enhancement auctions may change cash-bond liquidity independently of outright yield direction.
H1: 10% lower five-session spread MAE; causal interpretation requires pretrend and allocation identification. H0: not materially improved or unsafe.
## REQ-14-02 mathematical contract
Δliq_{i,t+h}=α_i+δ_t+β A_i/Float_i+γX_i+ε; A awarded face after result, Float pre-event outstanding, liq executable spread or price-impact measure; matched nonawarded eligible controls, pre-event weights fixed.
## REQ-14-03 data
JGB_issue, auction_bucket, announced_size, awarded_face, result_ts, float, bid_ask. Decision after auction result for next session; no future allocations in pre-event strategy
## NFR-14-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-14-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-14-01 baseline and acceptance
Age, duration and lagged liquidity → Matched event panel and local projections → Selection-adjusted auction allocation model and placebo maturity buckets. 10% lower five-session spread MAE; causal interpretation requires pretrend and allocation identification.
Risks: Endogenous targeting of illiquid bonds; missing quote days; future float. Illustrative, undiscounted 24-month project ROI only: budget $135k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 6 months, driver $450m annual bond turnover × 2 bp. ROI=(B*(24-d)/12-C)/C=0.0%; at 50% benefit -50.0%; zero benefit −100%; annual break-even $90.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
