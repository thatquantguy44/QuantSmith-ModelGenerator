# EU ETS Free Allocation Shortfall and Industrial Margin
**B — Domestic/global quantitative research | EU industrial equities/credit | 95/100 | proposal only**

Decision/problem: Measure carbon cost exposure after free allocations and uncertain allowance inventories.

H1 / preregistered proposed gate: Improve next-year EBITDA margin MAE 10% versus gross emissions, ≥98% operator-parent precision.

Mathematical design: C_s=p_s max(0,E_s−A_s−B_s); E tonnes emitted, A eligible free allowances, B usable banked allowances, p EUR/tonne; hedge/pass-through separate, unknown B bounded.

Data and availability: installation,operator,parent vintage,verified emissions,allocation,publication date,price; freeze ownership and released amounts. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: gross emissions × carbon price. Candidate: exposure intervals and panel. Advanced: joint pass-through and stochastic production.

Evaluation: margin MAE, mapping precision, coverage; operator sale and delay. Risk: registry not hedge or allowance bank data; no forced zero inventories.

Economics: Illustrative only, not measured: 24-month project expenditure $145k (engineering, data, maintenance); annual operating benefit $105k net of incremental execution costs, assumed after 6 months. Driver: $210m monitored exposure × 5bp assumed annual net risk value. ROI=(B*(24-d)/12−C)/C=+8.6%; 50% benefit=-45.7%; zero benefit=−100%; break-even annual benefit $96.7k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium-high; carbon incidence. Difficulty medium-high (editorial assumption). Novelty relative to archive: Prior ETS auctions/futures carry, not firm compliance gap.

Public source starting points checked December 18, 2026:
- [EU Union Registry](https://climate.ec.europa.eu/areas-action/carbon-markets/eu-emissions-trading-system-eu-ets/union-registry_en) — Public emissions, allocation and compliance; ownership linkage needs care.

Licensed: EUA history and issuer market data. Permissioned: authorized hedge/inventory if needed; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, networkx, statsmodels, cvxpy.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
