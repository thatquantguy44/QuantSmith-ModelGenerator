# TOOLING — Bilateral Repo Default Closeout Valuation Dispersion
Proposed Python 3.11 domain package `qmg.research.repo_closeout_valuation_dispersion`; suggested dependencies numpy, scipy, cvxpy; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: icma, dtcc public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed executable bond/dealer quotes, liquidity and FX histories; separate private adapter, never expose keys/data.
- Schema and fixtures: agreement × security × quote timestamp × executable size; validate Crossed/stale bids, missing agreement scope, sign reversal, invalid quote size, no market case with pytest/Hypothesis.
- `baseline.py`: Last available midpoint with standard spread; `model.py`: Size-stratified quote interval and constrained signed valuation; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Absolute pricing error, interval coverage, audit evidence completeness.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: Assume 400 independently reviewed valuation cases/year × $250 saved review cost = $100k/year; exclude unobserved default loss gains.
