# TOOLING — Index Reconstitution Borrow-Imbalance Event Study
Proposed Python 3.11 domain package `qmg.research.index_reconstitution_borrow_imbalance`; suggested dependencies polars, statsmodels, linearmodels, scipy; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: idx, idx2 public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed historical index weights, AUM estimates, market and stock-loan data; separate private adapter, never expose keys/data.
- Schema and fixtures: security × announcement vintage × session; validate Placebo announcements; reverse signed flow; exclude final-list edits from earlier runs with pytest/Hypothesis.
- `baseline.py`: Trailing 20-session utilization by security; `model.py`: Local matched event panel with signed flow proxy and pretrend tests; `policy.py`: enforce SPEC feasibility; `evaluate.py`: MAE, utilization calibration, eligible fill rate, net fee opportunity cost.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: Illustration: $500m eligible inventory × 3 bps annual captured incremental revenue = $150k; actual opportunity capped by verified available shares and fee elasticity.
