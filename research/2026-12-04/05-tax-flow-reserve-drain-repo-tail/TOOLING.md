# TOOLING — Treasury Tax-Flow Reserve Drain and Repo Tail Alerts
Proposed Python 3.11 domain package `qmg.research.tax_flow_reserve_drain_repo_tail`; suggested dependencies statsmodels, pandas, scipy; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: dts, dtsclock, h41, ofr public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed executable secured funding quotes and intraday reserve proxies; separate private adapter, never expose keys/data.
- Schema and fixtures: publication event × next eligible session; validate Shift release forward illegally and require rejection; holiday lag; placebo unrelated cash categories with pytest/Hypothesis.
- `baseline.py`: Calendar dummy plus lagged spread quantile; `model.py`: Quantile regression with flow surprise relative to rolling seasonal expectation; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Pinball loss, coverage, false alarms, economic contingency cost.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: $1bn contingent funding × 1 bp annual avoided premium = $100k; validate substitute pricing and event frequency.
