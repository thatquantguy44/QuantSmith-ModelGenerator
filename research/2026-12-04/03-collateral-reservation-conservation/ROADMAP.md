# ROADMAP — Collateral Reservation Conservation and Double-Pledge Proof
Illustrative planning durations, no promised delivery. Difficulty Medium.

- **Weeks 1–2: source gate.** Confirm Settled quantity, reservation/pledge/release IDs, ownership, reuse rights, versions, acknowledgments, event times, availability policy and licensed needs. Stop if no decision-relevant grain or legal rights.
- **Weeks 3–4: baseline gate.** Build synthetic custody lot × legal account × event ID × sequence fixtures, End-of-day account balance reconciliation, negative controls (Duplicate reserve, concurrent write, late release, partial cancellation and unknown rights must fail closed). Stop if baseline infeasible or temporal clock unclear.
- **Weeks 5–8: candidate gate.** Implement Serializable event-sourced lot ledger and invariant checker; freeze independent test design and capacity assumptions. Evaluate Unauthorized allocations, false blocks, replay reproducibility, p99 validation latency. Stop if Zero unauthorized allocations across adversarial fixtures; >=30% lower false blocks on adjudicated cases; p99 <=100 ms prototype target is not satisfied; record inconclusive outcomes.
- **Weeks 9–12: independent shadow review.** Test realistic costs, monitoring, abstention, fallback and approvals. Consider Formal state-machine model checking and bounded concurrency fuzzing only if measurable improvement warrants added complexity.

Illustrative ROI uses 4-month launch delay; this is separate from initial research milestone estimates. No deployment authorized.
