# TOOLING — 13F Reported Ownership Crowding and Liquidity Exit Sensitivity
Proposed Python 3.11 domain package `qmg.research.13f_ownership_exit_sensitivity`; suggested dependencies scipy.sparse, polars, duckdb, statsmodels; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: f13, edgar public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed market depth, price history, survivorship-free securities mapping; separate private adapter, never expose keys/data.
- Schema and fixtures: manager × security × accession × public time; validate Same gross ownership different overlap, confidential omission, stale amendment, delisted issue with pytest/Hypothesis.
- `baseline.py`: Institutional ownership share and ADV; `model.py`: Sparse overlap graph with stale-vintage confidence weights; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Tail loss pinball, market impact prediction, calibration, capacity.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: $100m illustrative monitored equity book × 8 bps annual avoided impact = $80k; no assumption of realizable sales from old holdings.
