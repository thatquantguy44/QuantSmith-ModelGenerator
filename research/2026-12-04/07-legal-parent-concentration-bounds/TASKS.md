# TASKS — Legal-Parent Concentration Limits under Ownership Uncertainty
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm LEI × effective relationship vintage × exposure date and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Parent change, missing LEI, multiple plausible parents, invalid guarantee inference | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Immediate LEI limit check plus manual review, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Interval graph grouping and robust limit test, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Mixed-integer assignment bounds with uncertainty provenance only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Seeded breach recall, false escalations, unknown coverage, solver latency with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Accounting ownership not legal risk group; orphan/suppressed records; stale links; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_legal_parent_concentration_bounds_asof; test_legal_parent_concentration_bounds_baseline; test_legal_parent_concentration_bounds_negative; test_legal_parent_concentration_bounds_holdout; test_legal_parent_concentration_bounds_rights. Definition of done: 100% seeded breach recall; 20% fewer false escalations versus all-unknown-worst-case; zero unapproved automatic passes Independent evidence, not narrative completion.
