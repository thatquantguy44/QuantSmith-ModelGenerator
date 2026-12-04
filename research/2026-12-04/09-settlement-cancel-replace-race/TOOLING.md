# TOOLING — Settlement Cancel/Replace Race Replay
Proposed Python 3.11 domain package `qmg.research.settlement_cancel_replace_race`; suggested dependencies hypothesis, pydantic, sqlite3, pytest; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: dtcc public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed messaging schemas and sandbox venue simulator; separate private adapter, never expose keys/data.
- Schema and fixtures: settlement intent × instruction version × event arrival order; validate Cancel-after-fill, duplicate ack, reordered replacement, split settlement, disconnected endpoint with pytest/Hypothesis.
- `baseline.py`: Latest message status plus manual retry; `model.py`: Deterministic finite-state event replay and idempotency keys; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Duplicate economic instructions, false blocks, retry precision, p99 latency.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: 4,000 review cases/year × 0.3h × $100/hour = $120k annual ceiling; assume 75% savings = $90k/year.
