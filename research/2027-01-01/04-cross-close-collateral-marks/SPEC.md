# SPEC — Asynchronous collateral close-to-close margin basis
A — Securities finance | US/Asia cross-border repo | 04 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-04-01 decision and falsifiable hypothesis
Distinguish genuine collateral deterioration from marks taken at different local closes; provide a synchronized diagnostic without overriding required official marks.
H1: 10% lower synchronized mark MAE and 20% fewer false diagnostic alerts; no official margin suppression. H0: not materially improved or unsafe.
## REQ-04-02 mathematical contract
V*_t=Σ_i q_i P_i(t_i) FX_i(t_i)(1-h_i)(1+β_i r_proxy(t_i,t)); q units, prices local, FX base per local, h haircut; proxy return estimated only from past overlaps; uncertainty bands and official margin remain authoritative.
## REQ-04-03 data
instrument_id, close_ts, price, FX_ts, proxy_ticks, official_mark_at, collateral_qty. Compute at scheduled review; use only then-observed proxy prices, next common mark for labels
## NFR-04-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-04-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-04-01 baseline and acceptance
Carry last official marks unchanged → As-of proxy-adjusted valuation interval → State-space asynchronous observation filter with regime-specific uncertainty. 10% lower synchronized mark MAE and 20% fewer false diagnostic alerts; no official margin suppression.
Risks: Future market close leakage; stale FX; proxy hedge error during holidays. Illustrative, undiscounted 24-month project ROI only: budget $120k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 5 months, driver 900 avoided reviews × $100. ROI=(B*(24-d)/12-C)/C=18.8%; at 50% benefit -40.6%; zero benefit −100%; annual break-even $75.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
