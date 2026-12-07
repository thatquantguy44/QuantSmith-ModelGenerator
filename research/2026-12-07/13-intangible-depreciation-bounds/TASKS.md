# TASKS — B13 — US Intangible Capital Depreciation Identification Bounds
All implementation tasks BLOCKED/not started; require evidence, not generated completion claims.
| ID | Work | Acceptance |
|---|---|---|
| T1 | Obtain rights and versioned fields: as-filed R&D, capitalized software/intangibles, book equity, industry, delistings, return/ROIC outcomes | REQ-01 source/availability ledger approved |
| T2 | Construct synthetic negative fixture: R&D omitted versus zero; acquired intangible double count; delisted company | AC-01 deterministic expected state |
| T3 | Build Standard book-to-market and fixed-depreciation intangible factor | AC-02 units, costs and identical opportunities |
| T4 | Implement Partial-identification rank intervals and abstention, ablate Hierarchical depreciation estimation with robust portfolio constraints | AC-03 holdout ROIC MAE, rank stability, coverage, net turnover-adjusted return |
| T5 | Check Existing intangible factors are established; proposed novelty is uncertainty bounds, not capitalization itself. and capacity | AC-04 report constraints, ROI assumptions, stress |
| T6 | Independent reviewer and security check | AC-05 reject future data/rights violations |
Proposed tests: test_intangible_depreciation_bounds_fixture, test_asof_reject, test_baseline_parity, test_gate, test_private_boundary. None implemented. Gate: ≥5% ROIC MAE improvement vs fixed model, rank coverage ≥60%; net return reported not assumed
