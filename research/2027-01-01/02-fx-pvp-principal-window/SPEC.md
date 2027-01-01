# SPEC — Collateral FX payment-versus-payment principal window
A — Securities finance | Global cross-currency SFT | 02 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-02-01 decision and falsifiable hypothesis
Choose authorized FX settlement route for cash collateral conversions; replacement cost is not the same as full principal at risk.
H1: 15% lower exposure dollar-hours at ≤2% execution-cost increase; zero unauthorized routes. H0: not materially improved or unsafe.
## REQ-02-02 mathematical contract
min_x sum_j x_j(c_j+λ E[∫ P_j(t)dt]); x binary, one route per eligible conversion, P unsettled paid principal after irrevocable outflow before receipt, c execution fee; deadlines, currencies and liquidity constraints.
## REQ-02-03 data
conversion_id, currency_pair, route, irrevocable_pay_at, final_receipt_at, amount, fee. Decision before instruction cutoff; final receipts are labels, not features
## NFR-02-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-02-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-02-01 baseline and acceptance
Cheapest eligible FX route → Timestamped principal-exposure ledger and route comparison → Scenario network flow with settlement delays and currency-specific PvP eligibility. 15% lower exposure dollar-hours at ≤2% execution-cost increase; zero unauthorized routes.
Risks: Using instruction time as finality; assuming all pairs PvP eligible; matched sample selection. Illustrative, undiscounted 24-month project ROI only: budget $140k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 7 months, driver $450m annual eligible conversions × 2 bp net avoided cost. ROI=(B*(24-d)/12-C)/C=-8.9%; at 50% benefit -54.5%; zero benefit −100%; annual break-even $98.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
