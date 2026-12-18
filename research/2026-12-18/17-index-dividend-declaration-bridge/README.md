# Index Dividend Futures Declaration-to-Settlement Bridge
**B — Domestic/global quantitative research | US index derivatives | 91/100 | proposal only**

Decision/problem: Distinguish realized dividend points, declared and undeclared cash flows.

H1 / preregistered proposed gate: Reduce settlement forecast MAE 10% versus seasonal baseline, no increase in hedge ES.

Mathematical design: D_T=D_realized,t+Σ_i w_it d_i; w shares/divisor exposure, d eligible remaining ordinary dividend dollars. min_x Var(D_T−x F_T)+cost with liquidity and margin bounds.

Data and availability: index members,divisor,declaration/ex-date,ordinary flag,contract calendar,quote; freeze announcement and membership as-of. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: trailing seasonal dividend growth. Candidate: declared point bridge plus issuer hazard. Advanced: hierarchical suspension and hedge optimization.

Evaluation: settlement MAE, hedge RMSE, ES; special dividend/rebalance. Risk: membership and executable history licensing; declared dividends can change.

Economics: Illustrative only, not measured: 24-month project expenditure $145k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 7 months. Driver: $190m equivalent hypothetical exposure × 5bp net annual value, depth cap. ROI=(B*(24-d)/12−C)/C=-7.2%; 50% benefit=-53.6%; zero benefit=−100%; break-even annual benefit $102.4k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; dividend forecast and risk premium. Difficulty high (editorial assumption). Novelty relative to archive: Options parity used dividend inputs for borrow, not dividend risk.

Public source starting points checked December 18, 2026:
- [CME dividend futures primer](https://www.cmegroup.com/articles/2024/equity-index-dividend-futures-a-primer.html) — Dividend-point contract reference; licensed historical quotes separate.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.

Licensed: licensed index constituents/divisors and futures quotes. Permissioned: approved dividend exposure and limits; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, statsmodels, cvxpy, QuantLib.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
