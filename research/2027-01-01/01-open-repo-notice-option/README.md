# README — Open repo asymmetric notice-option pricing
A — Securities finance | US/UK repo | 01 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: A — Securities finance; US/UK repo; score 93/100.

Problem/decision: Choose open versus overnight funding where either side may terminate with contract-specific notice; stated rates alone omit replacement risk.

Hypothesis/go threshold: 5% lower realized or defensibly replayed all-in funding cost; no extra missed cash needs. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: min_a E[sum_t N_t r_at Δ_t + k_t 1{replacement_t} + p_t shortfall_t]; a∈approved open/overnight offers; N cash, r rate, Δ year fraction, k replacement friction, p shortage penalty. Notice rights and cash limits hard.

Baseline: Cheapest quoted rate. Candidate: Competing-risk termination hazard plus cash-ladder simulation. Advanced: Two-sided optimal stopping with notice periods and correlated replacement rates.

Input contract: trade_id, notice_days_by_party, quote_at, termination_notice_at, cash_due_at, replacement_rate. Timing: Decide before acceptance; notices only after actual receipt, use matched historical open/overnight quotes. Leakage/survivorship risks: Informative termination; counterfactual quote selection; do not infer absent notice as perpetual maturity.

1. Public first: public ICMA open-repo conventions and OFR rates; no transaction notice data. Verified source pages (not datasets downloaded):
- https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/12-what-is-an-open-repo/
- https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/
- https://www.financialresearch.gov/short-term-funding-monitor/documentation/
2. Licensed: licensed tenor quotes. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned notices, cash obligations and contract terms. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $145k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 7 months, driver $500m average eligible funding × 2 bp net annual improvement. ROI=(B*(24-d)/12-C)/C=-2.3%; at 50% benefit -51.1%; zero benefit −100%; annual break-even $102.4k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Funding desk advisory; high difficulty; live data blocked. Publication contribution: Contractual termination optionality and empirical funding duration. Novelty screen: Termination optionality distinct from fixed-term break fees and quote validity.

