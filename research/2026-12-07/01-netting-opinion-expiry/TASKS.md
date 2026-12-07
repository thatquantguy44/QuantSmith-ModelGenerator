# TASKS — A01 — SFT Netting-Opinion Expiry and Exposure Bounds
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: agreement_version, jurisdiction, entity, opinion_effective/expiry, product_scope, signed_exposure_usd, approval_id | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: expired opinion with future-dated renewal; two affiliates under separate agreements | AC-01 deterministic expected state |
| T3 | Build Static counterparty netting flag | AC-02 units, costs and identical opportunities |
| T4 | Implement Bitemporal scope evaluator with conservative scenario partitions, ablate SMT-backed satisfiability and robust exposure bounds | AC-03 holdout unsupported-offset recall, false escalation rate, exposure bound width |
| T5 | Check Legal opinions are not interchangeable across jurisdictions; labels require counsel. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_netting_opinion_expiry_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: 100% seeded invalid offsets caught; ≥20% fewer false escalations on adjudicated holdout; zero unauthorized netting
