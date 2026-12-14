# TASKS — Repo Novation Leg-Level Exposure Transition
A — Securities finance | US Treasury repo | ID 01
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: leg_id, original counterparty, CCP acceptance, effective guarantee, collateral and rejection events; action before exposure report using received and effective clocks. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: end leg accepted while start leg is not; late reversal | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement trade-level cleared flag | REQ-02/AC-02; independent economics | Not started |
| T04 | Build event-sourced leg guarantee state machine; ablate SMT verification of permissible transitions | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: zero seeded premature offsets; ≥20% fewer false alerts at unchanged recall | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate novation terms differ by product; unmatched acceptance cannot imply guarantee and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_repo_novation_leg_exposure_asof, test_repo_novation_leg_exposure_negative, test_repo_novation_leg_exposure_baseline, test_repo_novation_leg_exposure_gate. No tests run.
