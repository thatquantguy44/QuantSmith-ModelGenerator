# SPEC — Open repo asymmetric notice-option pricing
A — Securities finance | US/UK repo | 01 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-01-01 decision and falsifiable hypothesis
Choose open versus overnight funding where either side may terminate with contract-specific notice; stated rates alone omit replacement risk.
H1: 5% lower realized or defensibly replayed all-in funding cost; no extra missed cash needs. H0: not materially improved or unsafe.
## REQ-01-02 mathematical contract
min_a E[sum_t N_t r_at Δ_t + k_t 1{replacement_t} + p_t shortfall_t]; a∈approved open/overnight offers; N cash, r rate, Δ year fraction, k replacement friction, p shortage penalty. Notice rights and cash limits hard.
## REQ-01-03 data
trade_id, notice_days_by_party, quote_at, termination_notice_at, cash_due_at, replacement_rate. Decide before acceptance; notices only after actual receipt, use matched historical open/overnight quotes
## NFR-01-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-01-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-01-01 baseline and acceptance
Cheapest quoted rate → Competing-risk termination hazard plus cash-ladder simulation → Two-sided optimal stopping with notice periods and correlated replacement rates. 5% lower realized or defensibly replayed all-in funding cost; no extra missed cash needs.
Risks: Informative termination; counterfactual quote selection; do not infer absent notice as perpetual maturity. Illustrative, undiscounted 24-month project ROI only: budget $145k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 7 months, driver $500m average eligible funding × 2 bp net annual improvement. ROI=(B*(24-d)/12-C)/C=-2.3%; at 50% benefit -51.1%; zero benefit −100%; annual break-even $102.4k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
