# TOOLING — Hedge-Fund Financing Concentration Partial-Identification Monitor
Proposed Python 3.11 domain package `qmg.research.hedge_fund_funding_concentration_bounds`; suggested dependencies cvxpy, scipy, pandas; exact pins/hashes BLOCKED until environment/solver/API compatibility checked. No modules implemented.

- Adapter: hf, scoos, scoos26, ofr public source capture; cache immutable payload hashes and access timestamps. Licensed inputs: Licensed aggregate dealer financing and market stress data; separate private adapter, never expose keys/data.
- Schema and fixtures: public release vintage × aggregate segment × quarter/month; validate Two latent allocations with same marginals; wide-bound negative control; missing segment with pytest/Hypothesis.
- `baseline.py`: Trailing aggregate gross leverage percentile; `model.py`: Linear/conic partial-identification bounds and stress flag; `policy.py`: enforce SPEC feasibility; `evaluate.py`: Stress recall at fixed false alarm rate, bound width, calibration, lead time.
- Shared `qmg_core.temporal` (as-of joins), `source_registry` (license/version), `economics` (cost/capacity), `evaluation` (blocked splits), `evidence` (claims and manifests).
- Reusable API shape: `fit(train, cfg)->Model`, `score(model, state, as_of)->Result`, `compare(baseline, candidate, frozen_holdout)->Metrics`. Return explicit missing/blocked codes; no fabricated predictions.

Capacity hypothesis: Monitoring efficiency scenario: 8 analysts × 1h/week × 48 weeks × $150 = $57.6k/year ceiling; use $55k annually, no avoided systemic-loss claim.
