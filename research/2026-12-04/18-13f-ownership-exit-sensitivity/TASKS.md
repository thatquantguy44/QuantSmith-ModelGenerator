# TASKS — 13F Reported Ownership Crowding and Liquidity Exit Sensitivity
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm manager × security × accession × public time and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Same gross ownership different overlap, confidential omission, stale amendment, delisted issue | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Institutional ownership share and ADV, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Sparse overlap graph with stale-vintage confidence weights, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Dynamic low-rank ownership overlap and stress propagation bounds only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Tail loss pinball, market impact prediction, calibration, capacity with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress 13F missing shorts, derivatives and nonreporting institutions; double-counted managers, corporate actions; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_13f_ownership_exit_sensitivity_asof; test_13f_ownership_exit_sensitivity_baseline; test_13f_ownership_exit_sensitivity_negative; test_13f_ownership_exit_sensitivity_holdout; test_13f_ownership_exit_sensitivity_rights. Definition of done: 10% lower tail pinball loss after lag controls; no causal forced-sale claim; net risk utility nonnegative Independent evidence, not narrative completion.
