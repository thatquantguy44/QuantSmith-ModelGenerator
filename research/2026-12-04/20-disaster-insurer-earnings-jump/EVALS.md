# EVALS — Declared Disaster Exposure and Property Insurer Earnings Jump Risk
Design only; no runs. H1: Exposure-weighted declaration counts improve next-report catastrophe-loss risk Brier score by 10% relative to nationwide declaration counts.

Comparator: Nationwide event count plus trailing loss ratio. Candidate: Exposure-weighted hierarchical event classifier. Advanced: Partial identification of unknown regional exposure plus severity covariates when approved. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Brier, calibration, tail earnings error, option hedge economics. **Preregistered gate:** 10% Brier improvement; no declaration-to-insured-loss causal assumption; no trading claim without quotes If evidence insufficient, mark inconclusive not pass. Stress Administrative declaration selection, geographic exposure incomplete, policy coverage/reinsurance unknown.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Zero exposure state, amendment lag, duplicate declaration, severity absent, delisted insurer. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: $60m illustrative insurer risk coverage × 10 bps annual net decision value = $60k; no presumed catastrophic loss avoidance.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $155k; annual operating benefit after direct incremental execution costs $60k; launch delay 7 months; benefit accrued uniformly for 17 months = $85.0k. Net project ROI=(benefit−cost)/cost=-45.2%; half-benefit sensitivity -72.6%; zero benefit −100%. Lever: earnings-risk research value. $60m illustrative insurer risk coverage × 10 bps annual net decision value = $60k; no presumed catastrophic loss avoidance. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
