# TASKS — Japan Board Independence Transition and Capital Allocation Persistence
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm listed company × governance report version × fiscal period and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Future director disclosure placebo, unchanged boards, delisted companies, translation mismatch | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Lagged ROIC and industry medians, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Staggered matched event study with pretrend diagnostics, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Doubly robust cohort-specific treatment effects and selection sensitivity only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate ROIC/capex MAE, pretrends, effect persistence, net overlay with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Reverse causality; company self-selection, translation lag, JPX latest-version search bias; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_japan_board_independence_transition_asof; test_japan_board_independence_transition_baseline; test_japan_board_independence_transition_negative; test_japan_board_independence_transition_holdout; test_japan_board_independence_transition_rights. Definition of done: 10% MAE gain and acceptable pretrends; no causal claim under failed overlap or identification Independent evidence, not narrative completion.
