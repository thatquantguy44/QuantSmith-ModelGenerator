# TASKS — A09 — DvP Settlement Gridlock Cycle Feasibility
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: obligation edge, cash USD, security ID, shares, deadlines, balances, platform capability, legal netting permission | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: three-node cash cycle but one leg lacks securities; reject non-atomic platform | AC-01 deterministic expected state |
| T3 | Build FIFO with cash prefunding | AC-02 units, costs and identical opportunities |
| T4 | Implement MILP cycle selection with cash and security conservation, ablate Rolling horizon decomposition plus adversarial arrival stress | AC-03 holdout peak prefund, weighted lateness, throughput, invariant violations |
| T5 | Check Payment-system research cannot establish legal DvP batch support; no unilateral netting. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_dvp_gridlock_cycle_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥10% lower peak cash with zero additional missed deadlines or conservation violations
