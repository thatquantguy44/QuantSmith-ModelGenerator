# EVALS — Fund Securities-Lending Yield Opportunity Attribution
Design only; no runs. H1: A composition-adjusted public-fund model reduces out-of-sample annual revenue prediction error by 10% versus AUM-only and produces stable unexplained residuals.

Comparator: Style median lending revenue per NAV. Candidate: Hierarchical partial pooling and composition-adjusted residuals. Advanced: Partial identification of lendable fraction with uncertainty decomposition. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Weighted MAE, interval coverage, residual stability, matched-style error. **Preregistered gate:** 10% MAE improvement in held-out fund families; no attribution to fee or utilization without actual supporting data If evidence insufficient, mark inconclusive not pass. Stress Unobserved restrictions and revenue conventions; N-CEN schema gap; reporting selection and survivorship.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Delisted funds, zero-report versus missing, fiscal year shift, no-holdings counterfactual. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: Assume $250m confirmed addressable assets × 4 bps annual incremental net fee = $100k; public residuals alone cannot justify this realization.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $125k; annual operating benefit after direct incremental execution costs $100k; launch delay 5 months; benefit accrued uniformly for 19 months = $158.3k. Net project ROI=(benefit−cost)/cost=+26.7%; half-benefit sensitivity -36.7%; zero benefit −100%. Lever: verified incremental net lending income. Assume $250m confirmed addressable assets × 4 bps annual incremental net fee = $100k; public residuals alone cannot justify this realization. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
