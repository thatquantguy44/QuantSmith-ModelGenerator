# TOOLING — Global Bank Ultimate-Risk Transfer Divergence
Proposed Python 3.11 domain package `qmg.research.global_bank_ultimate_risk_divergence`; suggested dependencies pandas, scipy, statsmodels; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: bis, ids public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed country/bank credit market spreads and issuer mapping; separate private adapter, never expose keys/data.
- Schema and fixtures: reporting banking system × counterparty country × quarterly vintage; validate Mismatched claim sector, zero denominator, reporting-system change, sign inversion with pytest/Hypothesis.
- `baseline.py`: Immediate-counterparty claim share; `model.py`: Matched series panel with normalized risk-transfer difference; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Country stress rank error, ES scenario sensitivity, coverage.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: $150m assumed country risk coverage × 6 bps annual net decision benefit = $90k; no systemic-loss attribution.
