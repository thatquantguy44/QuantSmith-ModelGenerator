# SPEC — Securities-loan package cross-subsidy frontier
A — Securities finance | US equities lending | 03 | DESIGN ONLY — implementation/empirical validation BLOCKED.

## REQ-03-01 decision and falsifiable hypothesis
Evaluate all-or-none multi-security packages rather than independent fees; a seemingly attractive leg can hide negative total economics.
H1: 5% higher net package contribution at same fill rate (within 2 pp), zero capacity violations. H0: not materially improved or unsafe.
## REQ-03-02 mathematical contract
max_x sum_b x_b[Σ_i q_bi(f_bi-c_i)T_bi - K_b]; x_b∈{0,1}, Σ_b q_bi x_b≤I_i, approved package terms, exposure limits; q shares valued consistently, f and c annual dollar contribution per share, T years, K package fixed cost.
## REQ-03-03 data
package_id, leg_security, quantity, fee, quote_at, indivisible_flag, eligible_inventory, acceptance. Freeze simultaneous quote menu before award; retain rejected packages
## NFR-03-01 temporal and rights
Every record carries observed_at, published_at, ingested_at, available_at=max(publication/authorized receipt, ingestion delay), source_version, source_hash, rights_class and UTC decision_time. Enforce available_at <= decision_time; unknown publication time => quarantine or conservative next-session availability, never observation-date substitution. Train transforms on training rows only; preserve expired/delisted/terminated instruments and revision versions.
NFR-03-02: deterministic seeded replay and reproducible environment; 100% hard-constraint checks; log p95/p99 and peak memory without pretending targets measured.
## AC-03-01 baseline and acceptance
Accept highest standalone fee opportunities → Set-packing MILP on feasible quoted bundles → Robust combinatorial bidding with correlated acceptance and opportunity costs. 5% higher net package contribution at same fill rate (within 2 pp), zero capacity violations.
Risks: Only winning packages observed; invented independent leg fills; selection bias. Illustrative, undiscounted 24-month project ROI only: budget $150k (development/data/maintenance), annual net benefit $110k after direct execution friction, launch delay 7 months, driver $550m average eligible loan exposure × 2 bp net annual value. ROI=(B*(24-d)/12-C)/C=3.9%; at 50% benefit -48.1%; zero benefit −100%; annual break-even $105.9k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.
