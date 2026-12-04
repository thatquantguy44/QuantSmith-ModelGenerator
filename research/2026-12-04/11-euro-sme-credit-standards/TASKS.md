# TASKS — Euro-Area Bank Lending Standards and SME Equity Credit Sensitivity
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm issuer × country × quarterly release vintage and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Lead BLS placebo, low-bank-dependence negative control, country holdout | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Country and sector macro logistic model, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Hierarchical panel logit with credit supply/demand separation, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Shift-share IV with pre-period exposure and sensitivity to instrument validity only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Brier score, calibration, earnings risk, net risk-adjusted overlay with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Credit demand and supply confounded, bank dependence selection, four quarterly observations/year; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_euro_sme_credit_standards_asof; test_euro_sme_credit_standards_baseline; test_euro_sme_credit_standards_negative; test_euro_sme_credit_standards_holdout; test_euro_sme_credit_standards_rights. Definition of done: 10% Brier improvement and stable effect across held-out countries; report associations if causal assumptions fail Independent evidence, not narrative completion.
