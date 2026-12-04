# TOOLING — Cross-Border Fertilizer Cost Shock and Crop Input Margin
Proposed Python 3.11 domain package `qmg.research.fertilizer_crop_input_margin`; suggested dependencies numpy, pandas, pymc, cvxpy; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: wb, fert, trade public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed local fertilizer/farmgate quotes and crop futures; separate private adapter, never expose keys/data.
- Schema and fixtures: crop × country × season × release vintage; validate Zero fertilizer exposure, outdated price survey rejected, exchange conversion, yield drought with pytest/Hypothesis.
- `baseline.py`: Crop-price-only margin proxy; `model.py`: Structural input-output margin scenario with lagged procurement; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Margin MAE, hedge ES, sensitivity to input price, FX and yield.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: $40m illustrative agricultural exposure × 20 bps annual net decision benefit = $80k; local contracts and liquidity must be verified.
