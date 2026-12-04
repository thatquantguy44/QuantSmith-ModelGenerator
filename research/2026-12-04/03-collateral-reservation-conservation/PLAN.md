# PLAN — Collateral Reservation Conservation and Double-Pledge Proof
Design only. Market: US and European custody/secured finance.

**Pipeline:** Capture Settled quantity, reservation/pledge/release IDs, ownership, reuse rights, versions, acknowledgments, event times; normalize to custody lot × legal account × event ID × sequence; apply clock policy: Before accepting each proposed reservation; only confirmed prior settlement/release events can increase usable balance. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build End-of-day account balance reconciliation before Serializable event-sourced lot ledger and invariant checker. Keep feature construction and available opportunity sets identical; advanced alternative Formal state-machine model checking and bounded concurrency fuzzing only after baseline comparison. Decision output: Reject conflicting collateral reservations before release or transfer.

**Implementation interfaces:** `adapters/collateral_reservation_conservation.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Custody feeds may not expose lot rights; ambiguous acknowledgments; legal reuse must not be inferred. Require negative fixtures: Duplicate reserve, concurrent write, late release, partial cancellation and unknown rights must fail closed. Holdout metric Unauthorized allocations, false blocks, replay reproducibility, p99 validation latency; gate Zero unauthorized allocations across adversarial fixtures; >=30% lower false blocks on adjudicated cases; p99 <=100 ms prototype target. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** Assume 2,000 reviewed exceptions/year × 0.5 hours × $100/hour plus $50k demonstrably avoidable incident cost = $150k/year; no tail-loss monetization without evidence. Independent economic signoff required. Very high for synthetic control prototype.
