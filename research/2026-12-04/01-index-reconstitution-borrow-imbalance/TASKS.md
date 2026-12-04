# TASKS — Index Reconstitution Borrow-Imbalance Event Study
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm security × announcement vintage × session and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Placebo announcements; reverse signed flow; exclude final-list edits from earlier runs | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Trailing 20-session utilization by security, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Local matched event panel with signed flow proxy and pretrend tests, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Regression discontinuity near index thresholds with heterogeneous effects and uncertainty-aware reservation only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate MAE, utilization calibration, eligible fill rate, net fee opportunity cost with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Index eligibility endogeneity and float changes; AUM proxies not actual flows; sparse independent events; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_index_reconstitution_borrow_imbalance_asof; test_index_reconstitution_borrow_imbalance_baseline; test_index_reconstitution_borrow_imbalance_negative; test_index_reconstitution_borrow_imbalance_holdout; test_index_reconstitution_borrow_imbalance_rights. Definition of done: 10% lower MAE on held-out reconstitutions and noninferior eligible fill rate; zero inventory violations Independent evidence, not narrative completion.
