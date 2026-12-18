# Tiered Securities-Loan Fee Schedule Marginal Economics
**A — Securities finance | US/EU lending | 88/100 | proposal only**

Decision/problem: Optimize eligible volume subject to marginal versus all-volume rate schedules.

H1 / preregistered proposed gate: Improve modeled net contribution 5%, detect all seeded boundary errors.

Mathematical design: R(Q)=Σ_k f_k max(0,min(Q,b_k)−b_{k−1})Δ (marginal) or Q f_{k(Q)}Δ (all-volume); Q eligible balance, b thresholds, f fee, Δ year fraction; q≤available.

Data and availability: schedule,scope,volume units,tiers,rule type,effective version,balances; freeze before allocation; final realized volumes only outcome. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: flat mean fee. Candidate: piecewise fee ledger and allocation. Advanced: stochastic-demand MILP with tier cliffs.

Evaluation: marginal contribution and exact reconciliation; boundary, all-volume drop, overlap. Risk: hypothetical structures; scope and legal approval critical.

Economics: Illustrative only, not measured: 24-month project expenditure $100k (engineering, data, maintenance); annual operating benefit $85k net of incremental execution costs, assumed after 4 months. Driver: $425m eligible balances × 2bp assumed annual contribution. ROI=(B*(24-d)/12−C)/C=+41.7%; 50% benefit=-29.2%; zero benefit=−100%; break-even annual benefit $60.0k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High synthetic; nonlinear contract economics. Difficulty medium (editorial assumption). Novelty relative to archive: Prior minimum fee assurance covers floors not volume tier marginal incentives.

Public source starting points checked December 18, 2026:
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.
- [ICMA repo introduction](https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/) — Temporary collateral use; not specific legal terms.

Licensed: lending fee benchmarks. Permissioned: authorized tier schedules and balances; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: Decimal, OR-Tools, Polars, Hypothesis.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
