# WORKFLOW — Collateral Reservation Conservation and Double-Pledge Proof
1. Define Reject conflicting collateral reservations before release or transfer. and freeze H1/metric threshold.
2. Capture source snapshots for Settled quantity, reservation/pledge/release IDs, ownership, reuse rights, versions, acknowledgments, event times; validate timing: Before accepting each proposed reservation; only confirmed prior settlement/release events can increase usable balance.
3. Run synthetic negative cases (Duplicate reserve, concurrent write, late release, partial cancellation and unknown rights must fail closed); quarantine missing/invalid observations.
4. Generate feasible baseline (End-of-day account balance reconciliation) and cost ledger.
5. Train or construct Serializable event-sourced lot ledger and invariant checker; compare advanced alternative on validation only.
6. Replay same frozen holdout with Unauthorized allocations, false blocks, replay reproducibility, p99 validation latency; stress Custody feeds may not expose lot rights; ambiguous acknowledgments; legal reuse must not be inferred; compute actual capacity and costs only with evidence.
7. Gate: Zero unauthorized allocations across adversarial fixtures; >=30% lower false blocks on adjudicated cases; p99 <=100 ms prototype target. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
