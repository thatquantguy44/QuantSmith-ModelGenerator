# WORKFLOW — Settlement Cancel/Replace Race Replay
1. Define Quarantine unsafe state transitions before retrying instructions. and freeze H1/metric threshold.
2. Capture source snapshots for Intent ID, version, submitted/acknowledged/cancelled/settled messages, amount, timestamps, terminal flags; validate timing: Validate at message receipt; use ingestion time for knowledge and authoritative sequence for state; late events replayed without retrospective decisions.
3. Run synthetic negative cases (Cancel-after-fill, duplicate ack, reordered replacement, split settlement, disconnected endpoint); quarantine missing/invalid observations.
4. Generate feasible baseline (Latest message status plus manual retry) and cost ledger.
5. Train or construct Deterministic finite-state event replay and idempotency keys; compare advanced alternative on validation only.
6. Replay same frozen holdout with Duplicate economic instructions, false blocks, retry precision, p99 latency; stress Venue-specific cancellation semantics; lost acknowledgments; terminal state ambiguity; compute actual capacity and costs only with evidence.
7. Gate: Zero duplicated economic obligations across seeded races; >=25% fewer false retries in adjudicated replay; p99 <=100ms prototype. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
