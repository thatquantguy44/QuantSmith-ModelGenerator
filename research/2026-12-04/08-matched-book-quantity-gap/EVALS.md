# EVALS — Matched-Book Security-Specific Quantity Gap Control
Design only; no runs. H1: Quantity-gap control lowers stressed replacement costs by 10% versus threshold rebalancing at equal fill and risk limits.

Comparator: Fixed maximum uncovered shares per security. Candidate: Convex asymmetric replacement cost inventory controller. Advanced: Robust multi-period control with borrow supply scenarios and transaction fees. Use same available observations and action set, including no-action comparator if costs unavailable.

**Metrics:** Net replacement cost, uncovered duration, fill rate, tail shortage. **Preregistered gate:** 10% reduction in replacement cost; no deterioration in fill beyond 1pp; zero unapproved shortfalls If evidence insufficient, mark inconclusive not pass. Stress Borrow quote selection, hidden owner recalls; shared lots double-counted.

**Split protocol:** time-blocked holdout at release/event level, hold out issuers/families/countries where applicable, embargo overlapping labels, fit normalization/weights on train only; do not use current surviving universe. For deterministic controls, independent adjudicated event fixtures and property-based replay rather than random row splits. Estimate uncertainty via paired event-block bootstrap or exact invariant tests; disclose multiplicity and power.

**Negative tests:** Zero inventory, borrow termination, quote capacity shock, locked restricted stock. Audit available_at <= decision_at and source rights before scoring. Stress direct transaction costs, delay and capacity: $300m assumed addressable gross matched-book notional × 4 bps annual net gap saving = $120k; ensure no overlapping inventory benefits.

**Economics:** Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $160k; annual operating benefit after direct incremental execution costs $120k; launch delay 6 months; benefit accrued uniformly for 18 months = $180.0k. Net project ROI=(benefit−cost)/cost=+12.5%; half-benefit sensitivity -43.8%; zero benefit −100%. Lever: avoided replacement and overborrow costs. $300m assumed addressable gross matched-book notional × 4 bps annual net gap saving = $120k; ensure no overlapping inventory benefits. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.

Shadow only after AC-01–06 evidence; independent human signoff, fallback baseline or abstention. No model trained, no validated economic result.
