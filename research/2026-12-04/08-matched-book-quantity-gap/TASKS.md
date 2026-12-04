# TASKS — Matched-Book Security-Specific Quantity Gap Control
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm security × book × decision timestamp and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Zero inventory, borrow termination, quote capacity shock, locked restricted stock | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Fixed maximum uncovered shares per security, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Convex asymmetric replacement cost inventory controller, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Robust multi-period control with borrow supply scenarios and transaction fees only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Net replacement cost, uncovered duration, fill rate, tail shortage with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Borrow quote selection, hidden owner recalls; shared lots double-counted; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_matched_book_quantity_gap_asof; test_matched_book_quantity_gap_baseline; test_matched_book_quantity_gap_negative; test_matched_book_quantity_gap_holdout; test_matched_book_quantity_gap_rights. Definition of done: 10% reduction in replacement cost; no deterioration in fill beyond 1pp; zero unapproved shortfalls Independent evidence, not narrative completion.
