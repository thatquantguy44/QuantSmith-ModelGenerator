# EVALS — 13F Reported Ownership Crowding and Liquidity Exit Sensitivity
Design only; no runs. H1: Ownership overlap adjusted for filing staleness improves conditional downside liquidity-risk prediction by 10% over institutional ownership percentage.

Comparator: Institutional ownership share and ADV. Candidate: Sparse overlap graph with stale-vintage confidence weights. Advanced: Dynamic low-rank ownership overlap and stress propagation bounds. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Tail loss pinball, market impact prediction, calibration, capacity. **Preregistered gate:** 10% lower tail pinball loss after lag controls; no causal forced-sale claim; net risk utility nonnegative If evidence insufficient, mark inconclusive not pass. Stress 13F missing shorts, derivatives and nonreporting institutions; double-counted managers, corporate actions.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Same gross ownership different overlap, confidential omission, stale amendment, delisted issue. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: $100m illustrative monitored equity book × 8 bps annual avoided impact = $80k; no assumption of realizable sales from old holdings.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $120k; annual operating benefit after direct incremental execution costs $80k; launch delay 4 months; benefit accrued uniformly for 20 months = $133.3k. Net project ROI=(benefit−cost)/cost=+11.1%; half-benefit sensitivity -44.4%; zero benefit −100%. Lever: liquidity risk and execution planning. $100m illustrative monitored equity book × 8 bps annual avoided impact = $80k; no assumption of realizable sales from old holdings. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
