# TOOLING — Euro-Area Bank Lending Standards and SME Equity Credit Sensitivity
Proposed Python 3.11 domain package `qmg.research.euro_sme_credit_standards`; suggested dependencies statsmodels, pymc, linearmodels; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: ecb, ecb26, edgar public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed European issuer financials, benchmark and executable returns; separate private adapter, never expose keys/data.
- Schema and fixtures: issuer × country × quarterly release vintage; validate Lead BLS placebo, low-bank-dependence negative control, country holdout with pytest/Hypothesis.
- `baseline.py`: Country and sector macro logistic model; `model.py`: Hierarchical panel logit with credit supply/demand separation; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Brier score, calibration, earnings risk, net risk-adjusted overlay.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: $100m illustrative overlay × 12 bps annual net decision improvement = $120k, after turnover/FX; no alpha assumed until test.
