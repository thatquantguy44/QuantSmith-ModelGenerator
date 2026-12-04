# EVALS — US Regional Propane Inventory Segmentation and Location Basis
Design only; no runs. H1: PADD-specific stock surprises conditional on transport proxies improve weekly location-basis MAE by 10% over US aggregate stocks.

Comparator: National stock z-score and seasonal basis. Candidate: Location-pair error correction with regional stock shocks. Advanced: Physical flow constrained state-space model with latent bottleneck. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Basis MAE, hedge RMSE, net cost, tail basis risk. **Preregistered gate:** 10% lower forecast/hedge error and nonnegative net hedge utility after spreads; block execution without location contracts If evidence insufficient, mark inconclusive not pass. Stress Stocks may not measure usable inventory; pipeline constraints unobserved; seasonal changes.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Swap PADD labels, no-flow bottleneck, publication lag, zero liquidity. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: $50m annual hedge exposure × 20 bps net improved basis economics = $100k/year; capacity limited to regional contracts/physical volume.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $140k; annual operating benefit after direct incremental execution costs $100k; launch delay 5 months; benefit accrued uniformly for 19 months = $158.3k. Net project ROI=(benefit−cost)/cost=+13.1%; half-benefit sensitivity -43.5%; zero benefit −100%. Lever: reduced regional basis risk. $50m annual hedge exposure × 20 bps net improved basis economics = $100k/year; capacity limited to regional contracts/physical volume. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
