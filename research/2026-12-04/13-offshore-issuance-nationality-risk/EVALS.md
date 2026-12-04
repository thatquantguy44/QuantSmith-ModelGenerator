# EVALS — Offshore Corporate Issuance Nationality Misclassification Risk
Design only; no runs. H1: Nationality-adjusted issuance shares improve next-quarter corporate spread-risk forecasts by 10% versus residence aggregates.

Comparator: Residence-only debt ratio and macro controls. Candidate: Hierarchical panel local projection using residence-nationality gaps. Advanced: Multilevel currency valuation decomposition with robust missing-country shrinkage. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Spread forecast MAE, rank stability, coverage, hedge-adjusted economic test. **Preregistered gate:** 10% out-of-sample MAE improvement and robust results under FX valuation adjustment; no trade without executable spreads If evidence insufficient, mark inconclusive not pass. Stress Nationality is parent domicile not guarantee; FX denomination not unhedged exposure; aggregate face values.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Offshore conduit scenario, currency valuation shock, zero denominator, no hedge assumption. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: $150m illustrative credit exposure × 8 bps net annual risk-decision value = $120k; no assumption of access to every market.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $160k; annual operating benefit after direct incremental execution costs $120k; launch delay 6 months; benefit accrued uniformly for 18 months = $180.0k. Net project ROI=(benefit−cost)/cost=+12.5%; half-benefit sensitivity -43.8%; zero benefit −100%. Lever: better country credit risk allocation. $150m illustrative credit exposure × 8 bps net annual risk-decision value = $120k; no assumption of access to every market. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
