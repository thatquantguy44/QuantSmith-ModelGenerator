# TASKS — A10 — Counterparty Credit-Line Capacity Allocation under Loan Demand
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: loan request, available inventory, fee, stressed marginal exposure coefficient, approved line and usage, response outcome | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: line reduced before quote expiry, concurrent requests, no eligible capacity | AC-01 deterministic expected state |
| T3 | Build Highest net fee per security then hard credit cap | AC-02 units, costs and identical opportunities |
| T4 | Implement Constrained LP/MILP with dual credit shadow prices, ablate Stochastic lookahead with robust line usage and acceptance probabilities | AC-03 holdout net contribution USD, credit usage, fill rate, opportunity regret |
| T5 | Check Marginal exposure not always additive; conservative approved approximation then exact check. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_credit_line_capacity_shadow_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥5% higher cost-adjusted contribution with zero incremental limit breaches; noninferior fill rate
