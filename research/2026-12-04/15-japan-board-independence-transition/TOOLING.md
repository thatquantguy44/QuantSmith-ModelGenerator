# TOOLING — Japan Board Independence Transition and Capital Allocation Persistence
Proposed Python 3.11 domain package `qmg.research.japan_board_independence_transition`; suggested dependencies polars, statsmodels, linearmodels; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: jpx, jpx2 public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed Japanese financials, corporate action and market return history; separate private adapter, never expose keys/data.
- Schema and fixtures: listed company × governance report version × fiscal period; validate Future director disclosure placebo, unchanged boards, delisted companies, translation mismatch with pytest/Hypothesis.
- `baseline.py`: Lagged ROIC and industry medians; `model.py`: Staggered matched event study with pretrend diagnostics; `policy.py`: enforce SPEC feasibility; `evaluate.py`: ROIC/capex MAE, pretrends, effect persistence, net overlay.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: $100m hypothetical research coverage × 8 bps annual net decision value = $80k; transaction and FX constraints apply.
