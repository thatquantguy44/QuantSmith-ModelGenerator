# TOOLING — Declared Disaster Exposure and Property Insurer Earnings Jump Risk
Proposed Python 3.11 domain package `qmg.research.disaster_insurer_earnings_jump`; suggested dependencies pandas, pymc, statsmodels; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: fema, edgar public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed insurer catastrophe exposures, reinsurance terms and options history; separate private adapter, never expose keys/data.
- Schema and fixtures: insurer × state × declaration vintage × reporting period; validate Zero exposure state, amendment lag, duplicate declaration, severity absent, delisted insurer with pytest/Hypothesis.
- `baseline.py`: Nationwide event count plus trailing loss ratio; `model.py`: Exposure-weighted hierarchical event classifier; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Brier, calibration, tail earnings error, option hedge economics.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: $60m illustrative insurer risk coverage × 10 bps annual net decision value = $60k; no presumed catastrophic loss avoidance.
