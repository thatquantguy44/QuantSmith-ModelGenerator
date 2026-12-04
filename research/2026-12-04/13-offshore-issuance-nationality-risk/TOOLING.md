# TOOLING — Offshore Corporate Issuance Nationality Misclassification Risk
Proposed Python 3.11 domain package `qmg.research.offshore_issuance_nationality_risk`; suggested dependencies pandas, statsmodels, pymc; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: ids, bis public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed corporate credit spreads, issuer guarantees and curve data; separate private adapter, never expose keys/data.
- Schema and fixtures: country × currency × maturity bucket × vintage quarter; validate Offshore conduit scenario, currency valuation shock, zero denominator, no hedge assumption with pytest/Hypothesis.
- `baseline.py`: Residence-only debt ratio and macro controls; `model.py`: Hierarchical panel local projection using residence-nationality gaps; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Spread forecast MAE, rank stability, coverage, hedge-adjusted economic test.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: $150m illustrative credit exposure × 8 bps net annual risk-decision value = $120k; no assumption of access to every market.
