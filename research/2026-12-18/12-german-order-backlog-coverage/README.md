# German Unfilled Order Coverage and Industrial Revenue
**B — Domestic/global quantitative research | Germany/EU industrial equities | 96/100 | proposal only**

Decision/problem: Estimate backlog conversion rather than assume new orders become revenue.

H1 / preregistered proposed gate: Improve next-quarter revenue-growth MAE 10% beyond new orders and production.

Mathematical design: K=B/max(Y,ε); B backlog and Y turnover in compatible units or official months-of-orders; ΔB=N−F−C+u only for compatible levels, N new orders, F fulfilled, C cancellations, u residual.

Data and availability: sector,month,release,backlog,turnover,orders,price adjustment,vintage; join release time to next session; prior issuer exposures. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: lagged orders and production. Candidate: mixed-frequency distributed lag. Advanced: state-space latent conversion residual.

Evaluation: MAE, sector holdout; incompatible units and future revisions. Risk: indices not additive; residual is not observed cancellations.

Economics: Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $100k net of incremental execution costs, assumed after 5 months. Driver: $200m monitored exposure × 5bp assumed annual decision value. ROI=(B*(24-d)/12−C)/C=+31.9%; 50% benefit=-34.0%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High public prototype; industry transmission. Difficulty medium (editorial assumption). Novelty relative to archive: US inventory and Poland procurement projects differ from backlog conversion.

Public source starting points checked December 18, 2026:
- [Destatis manufacturing](https://www.destatis.de/EN/Themes/Economic-Sectors-Enterprises/Industry-Manufacturing/_node.html) — Unfilled orders and coverage; not firm-level cancellations.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.

Licensed: European historical issuer segments and prices. Permissioned: optional approved earnings scenarios; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: statsmodels, PyMC, Polars.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
