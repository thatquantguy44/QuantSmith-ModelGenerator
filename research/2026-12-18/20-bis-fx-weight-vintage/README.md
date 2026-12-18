# BIS Effective FX Weight Vintage Import-Cost Exposure
**B — Domestic/global quantitative research | Multi-country including EM | 88/100 | proposal only**

Decision/problem: Estimate import-cost FX exposure using predetermined import weights.

H1 / preregistered proposed gate: Reduce six-month producer-price RMSE 10% versus broad NEER and lagged inflation.

Mathematical design: z_ct=Σ_j w_cj,v(t) Δlog(e_cjt); e local currency per partner currency, w latest available import weights ≥0 sum one; sign-consistent comparator; distributed pass-through lag.

Data and availability: country,partner,weight vintage/release,FX,producer price release; prohibit weights based on future trade years; country holdout. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: published NEER + AR. Candidate: frozen-weight panel distributed lag. Advanced: hierarchical time-varying pass-through with weight uncertainty.

Evaluation: RMSE, sign stability, country holdout; future weight and inverted FX tests. Risk: BIS weights reflect competition not importer-specific exposure; archived weights may be missing.

Economics: Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $75k net of incremental execution costs, assumed after 5 months. Driver: $150m hypothetical monitoring exposure × 5bp annual net value. ROI=(B*(24-d)/12−C)/C=-1.0%; 50% benefit=-50.5%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High public monitoring, vintage conditional; measurement error. Difficulty medium (editorial assumption). Novelty relative to archive: Trade shocks and portfolio FX hedge differ from vintage-weighted import-cost exposure.

Public source starting points checked December 18, 2026:
- [BIS effective rates](https://data.bis.org/topics/EER?m=6%257) — Trade-weighted nominal and real FX rates; weights vary over time.
- [BIS release calendar](https://data.bis.org/release-calendar?m=2642) — December 17 release lists November monthly and December 14 daily effective FX data.

Licensed: archived import weights/FX and tradable quotes. Permissioned: optional cross-country risk budgets; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, statsmodels, PyMC.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
