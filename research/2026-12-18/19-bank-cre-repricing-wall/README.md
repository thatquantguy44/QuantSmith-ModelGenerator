# US Bank CRE Repricing versus Maturity Wall
**B — Domestic/global quantitative research | US regional bank credit | 89/100 | proposal only**

Decision/problem: Separate contractual resets from balloon maturities in CRE stress monitoring.

H1 / preregistered proposed gate: Improve four-quarter CRE delinquency Brier score 10% versus concentration/lagged delinquency.

Mathematical design: DSCR_s=NOI_s/(I_s+A_s); I interest, A scheduled principal service; maturity balloon separately. Exposure-weight stress with missing bucket bounds.

Data and availability: bank,quarter,release,CRE class,disclosed reset/maturity,delinquency,macro; accepted filing only; failed/merged banks retained. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: CRE/assets and historic delinquency. Candidate: interval stress features + logistic panel. Advanced: hierarchical competing-risk refinancing.

Evaluation: Brier, calibration, tail recall; missing maturities and failed banks. Risk: aggregate Call Reports lack loan terms/NOI; do not infer exact maturity.

Economics: Illustrative only, not measured: 24-month project expenditure $150k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 7 months. Driver: $190m hypothetical bank exposure × 5bp assumed annual risk value. ROI=(B*(24-d)/12−C)/C=-10.3%; 50% benefit=-55.1%; zero benefit=−100%; break-even annual benefit $105.9k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium-low until detailed data; credit transmission. Difficulty high (editorial assumption). Novelty relative to archive: Prior deposit beta and CMBS focus funding and securities, not loan reset vs maturity.

Public source starting points checked December 18, 2026:
- [FDIC BankFind](https://banks.data.fdic.gov/bankfind-suite/financialreporting) — Quarterly bank financial data; detailed loan terms not established.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.

Licensed: bank spreads and loan histories. Permissioned: approved loan terms if needed; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Polars, statsmodels, PyMC.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
