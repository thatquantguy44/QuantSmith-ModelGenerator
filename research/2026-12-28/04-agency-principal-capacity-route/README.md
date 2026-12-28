# 04 — Agent-versus-principal stock-loan capacity route

Category: A — Securities Finance | Priority 93/100 | US securities lending

## Problem and decision
Identical fee quotes may have different economic capacity, legal obligors and capital usage depending on trading role; compare approved agency versus principal routes.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 5% higher net contribution at equal approved risk budget; all seeded capacity/role breaches rejected. Otherwise fail or inconclusive for insufficient support. Business value: $550m average eligible routed exposure x 2 bp net annual contribution (hypothetical).

## Mathematical design
max sum_j x_j(f_j-c_j-k_j)-lambda*ES(L(x)); sum x_j<=Q; x_j<=eligible_j*cap_j; approved principal-level credit and inventory constraints. x shares, f/c annualized net cash per share, k capital/indemnity cost per share, Q demand, L scenario loss. Use consistent horizon and role-specific exposure.

## Methods
Baseline: Highest approved fee. Suggested candidate: Role-aware constrained contribution frontier. Advanced challenger: Distributionally robust routing with role-specific legal exposure scenarios.

## Data and timing
Public: FINRA role disclosure guidance and public filings provide context, not permission or actual role economics.
Licensed: Executable loan quotes and market financing marks.
Permissioned: Approved role and principal mapping, capacity, indemnity terms, risk limits.
Decision clock: Pre-trade after role authorization and quote receipt, before expiry.
Leakage/survivorship: Treating agent as principal, later route classification and unobserved rejected quotes.
- https://www.finra.org/rules-guidance/rulebooks/finra-rules/4314 — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://www.sec.gov/search-filings/edgar-application-programming-interfaces — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 150; annual benefit 110 net of incremental execution frictions, launch delay 7 months; driver $550m average eligible routed exposure x 2 bp net annual contribution. Undiscounted ROI = (B*(24-d)/12-C)/C = +3.9%; at 50% benefit -48.1%; zero benefit -100%; break-even annual benefit 105.9k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: High; conditional on legal and internal approval. Publication potential: Intermediation-role economics in securities lending; originality unverified. Novelty: Not cash vs TRS or sponsor guaranty: role choice within stock lending.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
