# TOOLING — US Inventory-Sales Disagreement and Earnings Margin Compression
Proposed Python 3.11 domain package `qmg.research.us_inventory_sales_margin`; suggested dependencies duckdb, statsmodels, pandas; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: mtis, qfr, edgar public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed point-in-time sector memberships, consensus earnings and prices; separate private adapter, never expose keys/data.
- Schema and fixtures: sector × release month × issuer reporting quarter; validate Use placebo future release, inflation shock, delisted issuer, missing COGS with pytest/Hypothesis.
- `baseline.py`: Trailing issuer gross margin and sector growth; `model.py`: Mixed-frequency panel regression with sector random effects; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Margin MAE, directional accuracy, calibration, cost-adjusted overlay.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: $100m assumed monitored book × 10 bps annual net margin-risk decision value = $100k; turnover and liquidity must be independently costed.
