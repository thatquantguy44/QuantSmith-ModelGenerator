# TOOLING — Segment Geography Disclosure Change Detector for Equity Risk
Proposed Python 3.11 domain package `qmg.research.segment_geography_disclosure_change`; suggested dependencies lxml, pydantic, duckdb, rapidfuzz; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: edgar, gleif public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed standardized geographic revenue and market factor data; separate private adapter, never expose keys/data.
- Schema and fixtures: issuer × filing accession × segment label × fiscal period; validate Recast prior year, mixed dimension, missing total, overlapping region, prompt injection in filing with pytest/Hypothesis.
- `baseline.py`: Latest standardized geography tags with name matching; `model.py`: Evidence-span extraction and constrained revenue bridge with abstention; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Precision, reconciliation error, false exposure changes, coverage.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: 4,000 filings/year × 0.25h × $100/hour = $100k/year assumed time savings; don't count overlapping XBRL pipeline benefits.
