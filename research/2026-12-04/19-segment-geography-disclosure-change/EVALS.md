# EVALS — Segment Geography Disclosure Change Detector for Equity Risk
Design only; no runs. H1: Evidence-aware geographic exposure reconstruction achieves >=98% extraction precision and reduces false factor exposure changes by 30% vs latest-tag joins.

Comparator: Latest standardized geography tags with name matching. Candidate: Evidence-span extraction and constrained revenue bridge with abstention. Advanced: Human-labeled semantic matching with uncertainty calibration and change-point detection. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Precision, reconciliation error, false exposure changes, coverage. **Preregistered gate:** 98% precision; >=30% false-change reduction on blinded labeled filings; >=70% coverage; zero silently unbalanced tables If evidence insufficient, mark inconclusive not pass. Stress Segment labels ambiguous, overlapping geography and customer location, reporting currency, issuer selection.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Recast prior year, mixed dimension, missing total, overlapping region, prompt injection in filing. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: 4,000 filings/year × 0.25h × $100/hour = $100k/year assumed time savings; don't count overlapping XBRL pipeline benefits.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $105k; annual operating benefit after direct incremental execution costs $100k; launch delay 4 months; benefit accrued uniformly for 20 months = $166.7k. Net project ROI=(benefit−cost)/cost=+58.7%; half-benefit sensitivity -20.6%; zero benefit −100%. Lever: analyst extraction and reconciliation time. 4,000 filings/year × 0.25h × $100/hour = $100k/year assumed time savings; don't count overlapping XBRL pipeline benefits. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
