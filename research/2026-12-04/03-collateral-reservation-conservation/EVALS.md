# EVALS — Collateral Reservation Conservation and Double-Pledge Proof
Design only; no runs. H1: An event-sourced conservation validator rejects every synthetic unauthorized double-pledge case and cuts false inventory exceptions by 30% versus static balance reconciliation.

Comparator: End-of-day account balance reconciliation. Candidate: Serializable event-sourced lot ledger and invariant checker. Advanced: Formal state-machine model checking and bounded concurrency fuzzing. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Unauthorized allocations, false blocks, replay reproducibility, p99 validation latency. **Preregistered gate:** Zero unauthorized allocations across adversarial fixtures; >=30% lower false blocks on adjudicated cases; p99 <=100 ms prototype target If evidence insufficient, mark inconclusive not pass. Stress Custody feeds may not expose lot rights; ambiguous acknowledgments; legal reuse must not be inferred.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Duplicate reserve, concurrent write, late release, partial cancellation and unknown rights must fail closed. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: Assume 2,000 reviewed exceptions/year × 0.5 hours × $100/hour plus $50k demonstrably avoidable incident cost = $150k/year; no tail-loss monetization without evidence.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $100k; annual operating benefit after direct incremental execution costs $150k; launch delay 4 months; benefit accrued uniformly for 20 months = $250.0k. Net project ROI=(benefit−cost)/cost=+150.0%; half-benefit sensitivity +25.0%; zero benefit −100%. Lever: manual exception and incident savings. Assume 2,000 reviewed exceptions/year × 0.5 hours × $100/hour plus $50k demonstrably avoidable incident cost = $150k/year; no tail-loss monetization without evidence. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
