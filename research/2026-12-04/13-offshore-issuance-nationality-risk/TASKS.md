# TASKS — Offshore Corporate Issuance Nationality Misclassification Risk
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm country × currency × maturity bucket × vintage quarter and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Offshore conduit scenario, currency valuation shock, zero denominator, no hedge assumption | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Residence-only debt ratio and macro controls, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Hierarchical panel local projection using residence-nationality gaps, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Multilevel currency valuation decomposition with robust missing-country shrinkage only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Spread forecast MAE, rank stability, coverage, hedge-adjusted economic test with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Nationality is parent domicile not guarantee; FX denomination not unhedged exposure; aggregate face values; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_offshore_issuance_nationality_risk_asof; test_offshore_issuance_nationality_risk_baseline; test_offshore_issuance_nationality_risk_negative; test_offshore_issuance_nationality_risk_holdout; test_offshore_issuance_nationality_risk_rights. Definition of done: 10% out-of-sample MAE improvement and robust results under FX valuation adjustment; no trade without executable spreads Independent evidence, not narrative completion.
