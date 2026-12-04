# TOOLING — Collateral Reservation Conservation and Double-Pledge Proof
Proposed Python 3.11 domain package `qmg.research.collateral_reservation_conservation`; suggested dependencies pydantic, hypothesis, duckdb, sqlite3; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: dtcc, icma public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed custody reference schemas if required; separate private adapter, never expose keys/data.
- Schema and fixtures: custody lot × legal account × event ID × sequence; validate Duplicate reserve, concurrent write, late release, partial cancellation and unknown rights must fail closed with pytest/Hypothesis.
- `baseline.py`: End-of-day account balance reconciliation; `model.py`: Serializable event-sourced lot ledger and invariant checker; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Unauthorized allocations, false blocks, replay reproducibility, p99 validation latency.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: Assume 2,000 reviewed exceptions/year × 0.5 hours × $100/hour plus $50k demonstrably avoidable incident cost = $150k/year; no tail-loss monetization without evidence.
