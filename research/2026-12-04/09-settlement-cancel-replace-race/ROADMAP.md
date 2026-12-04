# ROADMAP — Settlement Cancel/Replace Race Replay
Illustrative planning durations, no promised delivery. Difficulty Medium.

- **Weeks 1–2: source gate.** Confirm Intent ID, version, submitted/acknowledged/cancelled/settled messages, amount, timestamps, terminal flags, availability policy and licensed needs. Stop if no decision-relevant grain or legal rights.
- **Weeks 3–4: baseline gate.** Build synthetic settlement intent × instruction version × event arrival order fixtures, Latest message status plus manual retry, negative controls (Cancel-after-fill, duplicate ack, reordered replacement, split settlement, disconnected endpoint). Stop if baseline infeasible or temporal clock unclear.
- **Weeks 5–8: candidate gate.** Implement Deterministic finite-state event replay and idempotency keys; freeze independent test design and capacity assumptions. Evaluate Duplicate economic instructions, false blocks, retry precision, p99 latency. Stop if Zero duplicated economic obligations across seeded races; >=25% fewer false retries in adjudicated replay; p99 <=100ms prototype is not satisfied; record inconclusive outcomes.
- **Weeks 9–12: independent shadow review.** Test realistic costs, monitoring, abstention, fallback and approvals. Consider Property-based state-machine tests with bounded concurrency model checking only if measurable improvement warrants added complexity.

Illustrative ROI uses 3-month launch delay; this is separate from initial research milestone estimates. No deployment authorized.
