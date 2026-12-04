# EVALS — Euro-Area Bank Lending Standards and SME Equity Credit Sensitivity
Design only; no runs. H1: Credit-standard innovations interacted with pre-period bank-dependence improve next-quarter earnings downside Brier score by 10% over macro controls.

Comparator: Country and sector macro logistic model. Candidate: Hierarchical panel logit with credit supply/demand separation. Advanced: Shift-share IV with pre-period exposure and sensitivity to instrument validity. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Brier score, calibration, earnings risk, net risk-adjusted overlay. **Preregistered gate:** 10% Brier improvement and stable effect across held-out countries; report associations if causal assumptions fail If evidence insufficient, mark inconclusive not pass. Stress Credit demand and supply confounded, bank dependence selection, four quarterly observations/year.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Lead BLS placebo, low-bank-dependence negative control, country holdout. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: $100m illustrative overlay × 12 bps annual net decision improvement = $120k, after turnover/FX; no alpha assumed until test.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $145k; annual operating benefit after direct incremental execution costs $120k; launch delay 5 months; benefit accrued uniformly for 19 months = $190.0k. Net project ROI=(benefit−cost)/cost=+31.0%; half-benefit sensitivity -34.5%; zero benefit −100%. Lever: portfolio decision value. $100m illustrative overlay × 12 bps annual net decision improvement = $120k, after turnover/FX; no alpha assumed until test. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
