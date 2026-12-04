---
name: settlement-cancel-replace-race
description: "Design and evaluate Settlement Cancel/Replace Race Replay using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to quarantine unsafe state transitions before retrying instructions.

1. Read SPEC/SOURCES and identify settlement intent × instruction version × event arrival order; inventory approved Intent ID, version, submitted/acknowledged/cancelled/settled messages, amount, timestamps, terminal flags.
2. Enforce Validate at message receipt; use ingestion time for knowledge and authoritative sequence for state; late events replayed without retrospective decisions. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Cancel-after-fill, duplicate ack, reordered replacement, split settlement, disconnected endpoint; verify economic and temporal invariants.
4. Build Latest message status plus manual retry; test against synthetic cost scenario and feasible decisions.
5. Fit Deterministic finite-state event replay and idempotency keys on train only; compare Property-based state-machine tests with bounded concurrency model checking only on preregistered validation.
6. Score Duplicate economic instructions, false blocks, retry precision, p99 latency on untouched holdout; apply Zero duplicated economic obligations across seeded races; >=25% fewer false retries in adjudicated replay; p99 <=100ms prototype. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
