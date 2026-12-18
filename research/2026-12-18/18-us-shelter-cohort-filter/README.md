# US Continuing-Lease Shelter Inflation Cohort Filter
**B — Domestic/global quantitative research | US inflation and rates | 90/100 | proposal only**

Decision/problem: Model rent reset/sampling lags to improve duration risk estimates.

H1 / preregistered proposed gate: Reduce six-month shelter forecast RMSE 10% versus AR and raw new-rent proxy.

Mathematical design: π_t=Σ_{k=0}^K w_k n_{t−k}+ε_t; weights nonnegative sum one, n new/renewal rent proxy; approximation not exact BLS formula.

Data and availability: reference month,first release,CPI rent/OER,proxy vintage; monthly decisions after release; freeze lag weights before holdout. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: AR(3) and raw new-rent proxy. Candidate: nonnegative distributed lag. Advanced: latent lease-reset state-space model.

Evaluation: six-month RMSE, coverage; release delay and regime breaks. Risk: new renters not continuing renters; seasonal adjustment revisions.

Economics: Illustrative only, not measured: 24-month project expenditure $115k (engineering, data, maintenance); annual operating benefit $80k net of incremental execution costs, assumed after 5 months. Driver: $160m duration-sensitive hypothetical assets × 5bp annual decision value. ROI=(B*(24-d)/12−C)/C=+10.1%; 50% benefit=-44.9%; zero benefit=−100%; break-even annual benefit $72.6k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High conditional on proxy vintages; measurement lags. Difficulty medium (editorial assumption). Novelty relative to archive: Prior wages/services CPI studies wage transmission not housing cohorts.

Public source starting points checked December 18, 2026:
- [BLS shelter methodology](https://www.bls.gov/cpi/factsheets/owners-equivalent-rent-and-rent.htm) — Rent sampling every six months; includes continuing renters.

Licensed: licensed rental vintages and market curves. Permissioned: optional rates exposures; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: scipy, statsmodels, PyMC.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
