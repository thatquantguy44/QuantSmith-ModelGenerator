# TOOLING — Fund Securities-Lending Yield Opportunity Attribution
Proposed Python 3.11 domain package `qmg.research.fund_lending_yield_attribution`; suggested dependencies duckdb, pyarrow, pymc, statsmodels; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: nport, ncen, edgar public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed fee/utilization market panel and fund classifications; separate private adapter, never expose keys/data.
- Schema and fixtures: fund series × fiscal year × holding disclosure vintage; validate Delisted funds, zero-report versus missing, fiscal year shift, no-holdings counterfactual with pytest/Hypothesis.
- `baseline.py`: Style median lending revenue per NAV; `model.py`: Hierarchical partial pooling and composition-adjusted residuals; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Weighted MAE, interval coverage, residual stability, matched-style error.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: Assume $250m confirmed addressable assets × 4 bps annual incremental net fee = $100k; public residuals alone cannot justify this realization.
