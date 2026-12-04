# TASKS — Money-Fund Repo Counterparty Rollover Concentration
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm fund series × repo counterparty × disclosed maturity bucket × filing vintage and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Treat missing family as unknown; simulate same gross maturity with two different concentrations; remove overlapping funds | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Total maturing reported repo dollars by bucket, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Family-clustered rollover regression plus concentration stress, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Hierarchical correlated withdrawal simulator with robust bounds for unidentified affiliations only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Contraction forecast MAE, concentration, replacement liquidity cost, coverage with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Sparse snapshots omit intervening trades; fund family links imperfect; repo amounts may be reported at different granularity; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_mmf_repo_rollover_concentration_asof; test_mmf_repo_rollover_concentration_baseline; test_mmf_repo_rollover_concentration_negative; test_mmf_repo_rollover_concentration_holdout; test_mmf_repo_rollover_concentration_rights. Definition of done: 10% MAE improvement; 90% nominal stress interval coverage checked; no unsupported fund-level renewal prediction Independent evidence, not narrative completion.
