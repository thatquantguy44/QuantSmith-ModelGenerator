# EVALS — Bilateral Repo Default Closeout Valuation Dispersion
Design only; no runs. H1: Size-aware executable valuation intervals reduce stressed liquidation pricing error by 15% versus mid marks and retain nominal 90% coverage.

Comparator: Last available midpoint with standard spread. Candidate: Size-stratified quote interval and constrained signed valuation. Advanced: Robust liquidation schedule with liquidity impact and price uncertainty. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Absolute pricing error, interval coverage, audit evidence completeness. **Preregistered gate:** 15% lower error and 85–95% empirical coverage on independent episodes; zero unsupported legal valuations If evidence insufficient, mark inconclusive not pass. Stress Defaults rare; stressed trade sample selection; hypothetical bids not executable; legal terms differ.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Crossed/stale bids, missing agreement scope, sign reversal, invalid quote size, no market case. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: Assume 400 independently reviewed valuation cases/year × $250 saved review cost = $100k/year; exclude unobserved default loss gains.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $175k; annual operating benefit after direct incremental execution costs $100k; launch delay 7 months; benefit accrued uniformly for 17 months = $141.7k. Net project ROI=(benefit−cost)/cost=-19.0%; half-benefit sensitivity -59.5%; zero benefit −100%. Lever: review efficiency; no assumed trading alpha. Assume 400 independently reviewed valuation cases/year × $250 saved review cost = $100k/year; exclude unobserved default loss gains. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
