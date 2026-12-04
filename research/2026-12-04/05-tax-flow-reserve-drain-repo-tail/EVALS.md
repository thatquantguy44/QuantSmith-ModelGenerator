# EVALS — Treasury Tax-Flow Reserve Drain and Repo Tail Alerts
Design only; no runs. H1: Release-aligned cash-flow innovations improve upper-quantile repo spread forecasts by 10% versus calendar and lagged spread predictors.

Comparator: Calendar dummy plus lagged spread quantile. Candidate: Quantile regression with flow surprise relative to rolling seasonal expectation. Advanced: Mixed-frequency state-space quantile model with structural breaks. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Pinball loss, coverage, false alarms, economic contingency cost. **Preregistered gate:** 10% lower held-out pinball loss and coverage within ±3 percentage points; risk alert only if tradability unverified If evidence insufficient, mark inconclusive not pass. Stress Treasury cash flows endogenous to debt management; reserve data weekly, not intraday; calendar confounding.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Shift release forward illegally and require rejection; holiday lag; placebo unrelated cash categories. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: $1bn contingent funding × 1 bp annual avoided premium = $100k; validate substitute pricing and event frequency.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $120k; annual operating benefit after direct incremental execution costs $100k; launch delay 4 months; benefit accrued uniformly for 20 months = $166.7k. Net project ROI=(benefit−cost)/cost=+38.9%; half-benefit sensitivity -30.6%; zero benefit −100%. Lever: reduced contingency funding costs. $1bn contingent funding × 1 bp annual avoided premium = $100k; validate substitute pricing and event frequency. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
