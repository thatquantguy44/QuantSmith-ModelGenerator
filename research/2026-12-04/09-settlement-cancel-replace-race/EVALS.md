# EVALS — Settlement Cancel/Replace Race Replay
Design only; no runs. H1: Versioned replay catches every seeded duplicate economic instruction and reduces erroneous retries by at least 25% versus latest-status logic.

Comparator: Latest message status plus manual retry. Candidate: Deterministic finite-state event replay and idempotency keys. Advanced: Property-based state-machine tests with bounded concurrency model checking. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Duplicate economic instructions, false blocks, retry precision, p99 latency. **Preregistered gate:** Zero duplicated economic obligations across seeded races; >=25% fewer false retries in adjudicated replay; p99 <=100ms prototype If evidence insufficient, mark inconclusive not pass. Stress Venue-specific cancellation semantics; lost acknowledgments; terminal state ambiguity.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Cancel-after-fill, duplicate ack, reordered replacement, split settlement, disconnected endpoint. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: 4,000 review cases/year × 0.3h × $100/hour = $120k annual ceiling; assume 75% savings = $90k/year.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $95k; annual operating benefit after direct incremental execution costs $90k; launch delay 3 months; benefit accrued uniformly for 21 months = $157.5k. Net project ROI=(benefit−cost)/cost=+65.8%; half-benefit sensitivity -17.1%; zero benefit −100%. Lever: retry review labor avoided. 4,000 review cases/year × 0.3h × $100/hour = $120k annual ceiling; assume 75% savings = $90k/year. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
