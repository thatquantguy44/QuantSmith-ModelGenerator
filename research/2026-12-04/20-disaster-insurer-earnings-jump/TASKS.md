# TASKS — Declared Disaster Exposure and Property Insurer Earnings Jump Risk
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm insurer × state × declaration vintage × reporting period and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Zero exposure state, amendment lag, duplicate declaration, severity absent, delisted insurer | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Nationwide event count plus trailing loss ratio, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Exposure-weighted hierarchical event classifier, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Partial identification of unknown regional exposure plus severity covariates when approved only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Brier, calibration, tail earnings error, option hedge economics with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Administrative declaration selection, geographic exposure incomplete, policy coverage/reinsurance unknown; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_disaster_insurer_earnings_jump_asof; test_disaster_insurer_earnings_jump_baseline; test_disaster_insurer_earnings_jump_negative; test_disaster_insurer_earnings_jump_holdout; test_disaster_insurer_earnings_jump_rights. Definition of done: 10% Brier improvement; no declaration-to-insured-loss causal assumption; no trading claim without quotes Independent evidence, not narrative completion.
