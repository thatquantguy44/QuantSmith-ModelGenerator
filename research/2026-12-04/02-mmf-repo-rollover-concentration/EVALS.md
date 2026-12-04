# EVALS — Money-Fund Repo Counterparty Rollover Concentration
Design only; no runs. H1: A concentration-adjusted maturity score improves next-report-period funding contraction prediction by 10% over maturity buckets alone.

Comparator: Total maturing reported repo dollars by bucket. Candidate: Family-clustered rollover regression plus concentration stress. Advanced: Hierarchical correlated withdrawal simulator with robust bounds for unidentified affiliations. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Contraction forecast MAE, concentration, replacement liquidity cost, coverage. **Preregistered gate:** 10% MAE improvement; 90% nominal stress interval coverage checked; no unsupported fund-level renewal prediction If evidence insufficient, mark inconclusive not pass. Stress Sparse snapshots omit intervening trades; fund family links imperfect; repo amounts may be reported at different granularity.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Treat missing family as unknown; simulate same gross maturity with two different concentrations; remove overlapping funds. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: $1bn assumed funding × 2 bps annual avoidable replacement premium = $200k; only feasible substitute capacity counts.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $180k; annual operating benefit after direct incremental execution costs $200k; launch delay 6 months; benefit accrued uniformly for 18 months = $300.0k. Net project ROI=(benefit−cost)/cost=+66.7%; half-benefit sensitivity -16.7%; zero benefit −100%. Lever: avoided replacement premiums. $1bn assumed funding × 2 bps annual avoidable replacement premium = $200k; only feasible substitute capacity counts. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
