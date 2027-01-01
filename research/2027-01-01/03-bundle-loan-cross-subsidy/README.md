# README — Securities-loan package cross-subsidy frontier
A — Securities finance | US equities lending | 03 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: A — Securities finance; US equities lending; score 91/100.

Problem/decision: Evaluate all-or-none multi-security packages rather than independent fees; a seemingly attractive leg can hide negative total economics.

Hypothesis/go threshold: 5% higher net package contribution at same fill rate (within 2 pp), zero capacity violations. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: max_x sum_b x_b[Σ_i q_bi(f_bi-c_i)T_bi - K_b]; x_b∈{0,1}, Σ_b q_bi x_b≤I_i, approved package terms, exposure limits; q shares valued consistently, f and c annual dollar contribution per share, T years, K package fixed cost.

Baseline: Accept highest standalone fee opportunities. Candidate: Set-packing MILP on feasible quoted bundles. Advanced: Robust combinatorial bidding with correlated acceptance and opportunity costs.

Input contract: package_id, leg_security, quantity, fee, quote_at, indivisible_flag, eligible_inventory, acceptance. Timing: Freeze simultaneous quote menu before award; retain rejected packages. Leakage/survivorship risks: Only winning packages observed; invented independent leg fills; selection bias.

1. Public first: ICMA SFT definitions and licensed vendor documentation provide context only. Verified source pages (not datasets downloaded):
- https://www.spglobal.com/market-intelligence/en/solutions/products/securities-finance
- https://doi.org/10.1093/rof/rfae033
2. Licensed: licensed fees and reference prices. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned complete bundle offers, eligibility, rejected quotes. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $150k (development/data/maintenance), annual net benefit $110k after direct execution friction, launch delay 7 months, driver $550m average eligible loan exposure × 2 bp net annual value. ROI=(B*(24-d)/12-C)/C=3.9%; at 50% benefit -48.1%; zero benefit −100%; annual break-even $105.9k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: High difficulty; synthetic optimization feasible. Publication contribution: Combinatorial allocation with nonseparable fee offers. Novelty screen: Not exclusive mandate valuation or volume-tier pricing: indivisible multi-name package economics.

