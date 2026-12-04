# EVALS — Global Bank Ultimate-Risk Transfer Divergence
Design only; no runs. H1: Ultimate-risk versus immediate-counterparty differences improve out-of-sample country stress loss ranking by 10% over immediate claims alone.

Comparator: Immediate-counterparty claim share. Candidate: Matched series panel with normalized risk-transfer difference. Advanced: Robust hierarchical stress model with coverage and reporting-break bounds. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Country stress rank error, ES scenario sensitivity, coverage. **Preregistered gate:** 10% rank-error reduction; no comparison on mismatched universes; report bounds where data missing If evidence insufficient, mark inconclusive not pass. Stress Aggregate reporting breaks, guarantees incomplete, nationality vs residence confusion.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Mismatched claim sector, zero denominator, reporting-system change, sign inversion. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: $150m assumed country risk coverage × 6 bps annual net decision benefit = $90k; no systemic-loss attribution.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $140k; annual operating benefit after direct incremental execution costs $90k; launch delay 5 months; benefit accrued uniformly for 19 months = $142.5k. Net project ROI=(benefit−cost)/cost=+1.8%; half-benefit sensitivity -49.1%; zero benefit −100%. Lever: risk screening improvement. $150m assumed country risk coverage × 6 bps annual net decision benefit = $90k; no systemic-loss attribution. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
