# TOOLING — Money-Fund Repo Counterparty Rollover Concentration
Proposed Python 3.11 domain package `qmg.research.mmf_repo_rollover_concentration`; suggested dependencies duckdb, polars, statsmodels, scipy; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: nmfp, gleif, ofr public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed fund flow and bilateral repo market data; separate private adapter, never expose keys/data.
- Schema and fixtures: fund series × repo counterparty × disclosed maturity bucket × filing vintage; validate Treat missing family as unknown; simulate same gross maturity with two different concentrations; remove overlapping funds with pytest/Hypothesis.
- `baseline.py`: Total maturing reported repo dollars by bucket; `model.py`: Family-clustered rollover regression plus concentration stress; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Contraction forecast MAE, concentration, replacement liquidity cost, coverage.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: $1bn assumed funding × 2 bps annual avoidable replacement premium = $200k; only feasible substitute capacity counts.
