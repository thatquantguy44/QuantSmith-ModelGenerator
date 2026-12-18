# Spin-Off Loan Multi-Asset Entitlement Ledger
**A — Securities finance | US equities | 97/100 | proposal only**

Decision/problem: Resolve parent, child and fractional cash obligations without treating unsettled claims as inventory.

H1 / preregistered proposed gate: Catch every seeded omission/duplicate and cut verified exception costs 20%.

Mathematical design: e_j=q a_j−d_j; q eligible loan shares, a_j approved entitlement per share in asset j, d_j settled delivery. Unpaid quantities nonnegative except approved reversals; cash-in-lieu separate.

Data and availability: loan_id,event_id,asset,record date,ratio,settlement IDs; use accepted announcement versions known by decision, never final fractional price before release. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: parent-only quantity reconciliation. Candidate: rational arithmetic multi-asset ledger. Advanced: SMT-verified obligation DAG.

Evaluation: unexplained quantity per asset and cost; revised ratio, fraction, duplicate settlement fixtures. Risk: custodian distribution need not equal contractual borrower obligation.

Economics: Illustrative only, not measured: 24-month project expenditure $110k (engineering, data, maintenance); annual operating benefit $125k net of incremental execution costs, assumed after 4 months. Driver: 1,000 avoided exceptions × $125 net annually. ROI=(B*(24-d)/12−C)/C=+89.4%; 50% benefit=-5.3%; zero benefit=−100%; break-even annual benefit $66.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; formal conservation across assets. Difficulty medium (editorial assumption). Novelty relative to archive: Prior stock split adjusts one quantity; this creates multiple child obligations.

Public source starting points checked December 18, 2026:
- [DTCC distributions](https://www.dtcc.com/products-and-services/asset-services/corporate-actions-processing/distributions) — Spin-offs and other distributions; not open participant records.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.

Licensed: corporate-action and identifier history. Permissioned: approved agreement and delivery records; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Decimal, fractions, Polars, Hypothesis, Z3.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
