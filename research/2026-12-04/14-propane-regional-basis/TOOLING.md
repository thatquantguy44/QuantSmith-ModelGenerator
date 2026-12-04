# TOOLING — US Regional Propane Inventory Segmentation and Location Basis
Proposed Python 3.11 domain package `qmg.research.propane_regional_basis`; suggested dependencies statsmodels, scipy, cvxpy; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: eia, trade public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed Mont Belvieu and regional propane quotes/futures, logistics flow data; separate private adapter, never expose keys/data.
- Schema and fixtures: PADD × weekly release vintage × location quote; validate Swap PADD labels, no-flow bottleneck, publication lag, zero liquidity with pytest/Hypothesis.
- `baseline.py`: National stock z-score and seasonal basis; `model.py`: Location-pair error correction with regional stock shocks; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Basis MAE, hedge RMSE, net cost, tail basis risk.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: $50m annual hedge exposure × 20 bps net improved basis economics = $100k/year; capacity limited to regional contracts/physical volume.
