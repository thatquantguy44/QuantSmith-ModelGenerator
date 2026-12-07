# TASKS — A04 — Cash Equity versus Total-Return Swap Financing Frontier
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: spot quotes, swap financing spread, dividend terms, reset dates, initial/variation margin, legal/tax treatment | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: swap quote indicative only; dividend adjustment differs; fail closed | AC-01 deterministic expected state |
| T3 | Build Physical cash financing benchmark under same exposure | AC-02 units, costs and identical opportunities |
| T4 | Implement Constrained scenario cost frontier, ablate Distributionally robust allocation including basis, tax and closeout scenarios | AC-03 holdout net annualized cost bps, hedge error, margin ES, feasible capacity |
| T5 | Check Public swap prints omit negotiated economics; tax/legal equivalence not assumed. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_swap_cash_financing_frontier_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥5% cost reduction at matched exposure; no worse stress ES or eligibility breaches
