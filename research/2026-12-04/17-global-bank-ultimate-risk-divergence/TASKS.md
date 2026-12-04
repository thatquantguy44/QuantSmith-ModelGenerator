# TASKS — Global Bank Ultimate-Risk Transfer Divergence
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm reporting banking system × counterparty country × quarterly vintage and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Mismatched claim sector, zero denominator, reporting-system change, sign inversion | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Immediate-counterparty claim share, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Matched series panel with normalized risk-transfer difference, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Robust hierarchical stress model with coverage and reporting-break bounds only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Country stress rank error, ES scenario sensitivity, coverage with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Aggregate reporting breaks, guarantees incomplete, nationality vs residence confusion; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_global_bank_ultimate_risk_divergence_asof; test_global_bank_ultimate_risk_divergence_baseline; test_global_bank_ultimate_risk_divergence_negative; test_global_bank_ultimate_risk_divergence_holdout; test_global_bank_ultimate_risk_divergence_rights. Definition of done: 10% rank-error reduction; no comparison on mismatched universes; report bounds where data missing Independent evidence, not narrative completion.
