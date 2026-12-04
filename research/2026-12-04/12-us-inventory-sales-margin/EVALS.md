# EVALS — US Inventory-Sales Disagreement and Earnings Margin Compression
Design only; no runs. H1: Inventory-to-sales innovation conditional on gross margin and sector composition improves next-quarter margin MAE by 10% over lagged margins.

Comparator: Trailing issuer gross margin and sector growth. Candidate: Mixed-frequency panel regression with sector random effects. Advanced: State-space restocking vs involuntary inventory decomposition. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Margin MAE, directional accuracy, calibration, cost-adjusted overlay. **Preregistered gate:** 10% holdout MAE improvement and sign stability across demand regimes; no lookahead If evidence insufficient, mark inconclusive not pass. Stress Nominal price inflation, compositional changes, current-vintage revisions.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Use placebo future release, inflation shock, delisted issuer, missing COGS. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: $100m assumed monitored book × 10 bps annual net margin-risk decision value = $100k; turnover and liquidity must be independently costed.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $115k; annual operating benefit after direct incremental execution costs $100k; launch delay 4 months; benefit accrued uniformly for 20 months = $166.7k. Net project ROI=(benefit−cost)/cost=+44.9%; half-benefit sensitivity -27.5%; zero benefit −100%. Lever: earnings-risk decision value. $100m assumed monitored book × 10 bps annual net margin-risk decision value = $100k; turnover and liquidity must be independently costed. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
