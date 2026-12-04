# TOOLING — Matched-Book Security-Specific Quantity Gap Control
Proposed Python 3.11 domain package `qmg.research.matched_book_quantity_gap`; suggested dependencies cvxpy, numpy, polars; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: ofr, dtcc public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed equity borrow fee and availability market data; separate private adapter, never expose keys/data.
- Schema and fixtures: security × book × decision timestamp; validate Zero inventory, borrow termination, quote capacity shock, locked restricted stock with pytest/Hypothesis.
- `baseline.py`: Fixed maximum uncovered shares per security; `model.py`: Convex asymmetric replacement cost inventory controller; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Net replacement cost, uncovered duration, fill rate, tail shortage.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: $300m assumed addressable gross matched-book notional × 4 bps annual net gap saving = $120k; ensure no overlapping inventory benefits.
