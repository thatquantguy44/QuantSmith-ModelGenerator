---
name: collateral-reservation-conservation
description: "Design and evaluate Collateral Reservation Conservation and Double-Pledge Proof using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to reject conflicting collateral reservations before release or transfer.

1. Read SPEC/SOURCES and identify custody lot × legal account × event ID × sequence; inventory approved Settled quantity, reservation/pledge/release IDs, ownership, reuse rights, versions, acknowledgments, event times.
2. Enforce Before accepting each proposed reservation; only confirmed prior settlement/release events can increase usable balance. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Duplicate reserve, concurrent write, late release, partial cancellation and unknown rights must fail closed; verify economic and temporal invariants.
4. Build End-of-day account balance reconciliation; test against synthetic cost scenario and feasible decisions.
5. Fit Serializable event-sourced lot ledger and invariant checker on train only; compare Formal state-machine model checking and bounded concurrency fuzzing only on preregistered validation.
6. Score Unauthorized allocations, false blocks, replay reproducibility, p99 validation latency on untouched holdout; apply Zero unauthorized allocations across adversarial fixtures; >=30% lower false blocks on adjudicated cases; p99 <=100 ms prototype target. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
