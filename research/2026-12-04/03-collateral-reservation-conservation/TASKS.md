# TASKS — Collateral Reservation Conservation and Double-Pledge Proof
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm custody lot × legal account × event ID × sequence and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Duplicate reserve, concurrent write, late release, partial cancellation and unknown rights must fail closed | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement End-of-day account balance reconciliation, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Serializable event-sourced lot ledger and invariant checker, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Formal state-machine model checking and bounded concurrency fuzzing only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Unauthorized allocations, false blocks, replay reproducibility, p99 validation latency with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Custody feeds may not expose lot rights; ambiguous acknowledgments; legal reuse must not be inferred; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_collateral_reservation_conservation_asof; test_collateral_reservation_conservation_baseline; test_collateral_reservation_conservation_negative; test_collateral_reservation_conservation_holdout; test_collateral_reservation_conservation_rights. Definition of done: Zero unauthorized allocations across adversarial fixtures; >=30% lower false blocks on adjudicated cases; p99 <=100 ms prototype target Independent evidence, not narrative completion.
