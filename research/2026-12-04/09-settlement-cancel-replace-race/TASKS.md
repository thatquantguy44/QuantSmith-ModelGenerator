# TASKS — Settlement Cancel/Replace Race Replay
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm settlement intent × instruction version × event arrival order and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Cancel-after-fill, duplicate ack, reordered replacement, split settlement, disconnected endpoint | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Latest message status plus manual retry, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Deterministic finite-state event replay and idempotency keys, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Property-based state-machine tests with bounded concurrency model checking only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Duplicate economic instructions, false blocks, retry precision, p99 latency with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Venue-specific cancellation semantics; lost acknowledgments; terminal state ambiguity; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_settlement_cancel_replace_race_asof; test_settlement_cancel_replace_race_baseline; test_settlement_cancel_replace_race_negative; test_settlement_cancel_replace_race_holdout; test_settlement_cancel_replace_race_rights. Definition of done: Zero duplicated economic obligations across seeded races; >=25% fewer false retries in adjudicated replay; p99 <=100ms prototype Independent evidence, not narrative completion.
