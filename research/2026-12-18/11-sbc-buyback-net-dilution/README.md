# Stock Compensation Net Dilution versus Buyback Offset
**B — Domestic/global quantitative research | US equities | 97/100 | proposal only**

Decision/problem: Distinguish genuine net share shrinkage from employee issuance.

H1 / preregistered proposed gate: Improve next-year share growth MAE 10% over buyback yield and lagged growth.

Mathematical design: ΔS=I_emp+I_other−R+X; split-adjusted shares, I issuance, R shares repurchased, X documented adjustments/residual. Diluted weighted-average shares separate.

Data and availability: issuer,accession,period,end shares,repurchased shares,award settlement,split factor; accepted filing before next-session decision, preserve restatements. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: buyback yield and lagged share growth. Candidate: accession-aware share bridge + panel regression. Advanced: interval issuance residual and delisted-issuer panel.

Evaluation: MAE, residual, evidence precision 98%; split and treasury retirement. Risk: SBC expense not shares; weighted-average versus endpoint distinction.

Economics: Illustrative only, not measured: 24-month project expenditure $115k (engineering, data, maintenance); annual operating benefit $125k net of incremental execution costs, assumed after 4 months. Driver: $250m monitored equity × 5bp assumed annual net decision value. ROI=(B*(24-d)/12−C)/C=+81.2%; 50% benefit=-9.4%; zero benefit=−100%; break-even annual benefit $69.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High; accounting and asset pricing. Difficulty medium (editorial assumption). Novelty relative to archive: ATM dilution targets external issuance, not employee compensation offset.

Public source starting points checked December 18, 2026:
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.

Licensed: point-in-time shares, delisted returns, corporate actions. Permissioned: optional authorized portfolio exposure; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, DuckDB, statsmodels, lxml.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
