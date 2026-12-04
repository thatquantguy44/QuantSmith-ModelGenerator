# TOOLING — Legal-Parent Concentration Limits under Ownership Uncertainty
Proposed Python 3.11 domain package `qmg.research.legal_parent_concentration_bounds`; suggested dependencies networkx, scipy, ortools, polars; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: gleif, dtcc public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed corporate hierarchy/identifier mapping; separate private adapter, never expose keys/data.
- Schema and fixtures: LEI × effective relationship vintage × exposure date; validate Parent change, missing LEI, multiple plausible parents, invalid guarantee inference with pytest/Hypothesis.
- `baseline.py`: Immediate LEI limit check plus manual review; `model.py`: Interval graph grouping and robust limit test; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Seeded breach recall, false escalations, unknown coverage, solver latency.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: 2,000 escalations/year × 0.5h × $100/hour = $100k maximum labor pool; assume 60% realized = $60k/year.
