# SPEC — Australia gas nomination-to-flow imbalance
B — Domestic/global quant | Australian energy markets | 19 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-19-01 decision and falsifiable hypothesis
Pipeline nominations are schedules, not realized gas flows; forecast revisions and deviations can improve balancing risk estimates.
H1: 10% lower next-day pinball loss; 5% lower modeled imbalance cost with zero capacity violations. H0: not materially improved or unsafe.
## REQ-19-02 mathematical contract
e_{n,t}=F_{n,t}−N_{n,t|t0}; F realized flow, N frozen nomination, t0 pre-delivery cutoff; optimize buffer b≥0 min cb+E[p(e−b)^+]; facility capacity and direction limits.
## REQ-19-03 data
facility_id, gas_day, nomination_vintage, published_at, actual_flow, direction, capacity. At nomination cutoff; actual flow and later revised nomination excluded; DST gas-day mapping
## NFR-19-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-19-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-19-01 baseline and acceptance
Historical seasonal absolute deviation → Vintage-aligned quantile imbalance model → Hierarchical network error model with correlated outages. 10% lower next-day pinball loss; 5% lower modeled imbalance cost with zero capacity violations.
Risks: Historical overwrites, changing nominations, outage notices after decision. Illustrative, undiscounted 24-month project ROI only: budget $135k (development/data/maintenance), annual net benefit $80k after direct execution friction, launch delay 7 months, driver $400m annual eligible balancing exposure × 2 bp. ROI=(B*(24-d)/12-C)/C=-16.0%; at 50% benefit -58.0%; zero benefit −100%; annual break-even $95.3k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
