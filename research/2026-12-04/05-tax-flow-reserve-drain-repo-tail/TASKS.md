# TASKS — Treasury Tax-Flow Reserve Drain and Repo Tail Alerts
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm publication event × next eligible session and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Shift release forward illegally and require rejection; holiday lag; placebo unrelated cash categories | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Calendar dummy plus lagged spread quantile, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Quantile regression with flow surprise relative to rolling seasonal expectation, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Mixed-frequency state-space quantile model with structural breaks only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Pinball loss, coverage, false alarms, economic contingency cost with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Treasury cash flows endogenous to debt management; reserve data weekly, not intraday; calendar confounding; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_tax_flow_reserve_drain_repo_tail_asof; test_tax_flow_reserve_drain_repo_tail_baseline; test_tax_flow_reserve_drain_repo_tail_negative; test_tax_flow_reserve_drain_repo_tail_holdout; test_tax_flow_reserve_drain_repo_tail_rights. Definition of done: 10% lower held-out pinball loss and coverage within ±3 percentage points; risk alert only if tradability unverified Independent evidence, not narrative completion.
