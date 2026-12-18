# Municipal Tax-Equivalent Crossover Curve
**B — Domestic/global quantitative research | US munis/Treasuries | 92/100 | proposal only**

Decision/problem: Estimate mandate-specific tax-adjusted relative value with credit/call/liquidity controls.

H1 / preregistered proposed gate: Reduce cost-adjusted relative-value forecast error 10% vs nominal ratio.

Mathematical design: g(τ)=y_m−(1−τ)y_T−a; tax-exempt yield y_m, matched taxable yield y_T, effective tax τ, credit/liquidity/call adjustment a in yield units; matched risk constraints.

Data and availability: CUSIP,trade time,yield convention,call schedule,tax status,curve,bid/ask; known terms and quotes only; no future corrections. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: nominal muni/Treasury ratio. Candidate: matched key-rate/call-adjusted curve. Advanced: robust after-tax utility optimization.

Evaluation: net yield error, tracking risk, turnover; AMT/taxable munis and call fixtures. Risk: tax rates heterogeneous; public trades not executable quotes.

Economics: Illustrative only, not measured: 24-month project expenditure $135k (engineering, data, maintenance); annual operating benefit $85k net of incremental execution costs, assumed after 6 months. Driver: $170m eligible hypothetical exposure × 5bp annual net value. ROI=(B*(24-d)/12−C)/C=-5.6%; 50% benefit=-52.8%; zero benefit=−100%; break-even annual benefit $90.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; tax clientele segmentation. Difficulty medium-high (editorial assumption). Novelty relative to archive: Prior muni calls and insurance focus exercise/credit, not tax crossover.

Public source starting points checked December 18, 2026:
- [MSRB EMMA](https://emma.msrb.org/EmmaHelp/DiscoveringTradePrices) — Public trade prices and yields; executable quotes/bulk history separate.
- [Treasury MSPD](https://fiscaldata.treasury.gov/datasets/monthly-statement-public-debt/) — CUSIP maturity and coupon schedule; November vintage updated December 4.

Licensed: historical executable quotes and reference data. Permissioned: approved mandate tax scenarios only; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: QuantLib, cvxpy, Polars.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
