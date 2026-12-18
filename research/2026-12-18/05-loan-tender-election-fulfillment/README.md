# Voluntary Tender Election Fulfillment on Open Loans
**A — Securities finance | US/EU equity lending | 93/100 | proposal only**

Decision/problem: Fulfill owner-authorized elections before cutoff without overriding rights.

H1 / preregistered proposed gate: Reduce weighted unmet eligible elections 10%, zero unauthorized instructions.

Mathematical design: min Σ_o p_o u_o+Σ_or c_r x_or; Σ_r x_or+u_o=D_o; D election shares, x feasible settled shares, u unmet, p opportunity loss; route capacity and owner rights hard.

Data and availability: election,loan,owner authorization,option,cutoff,return ack,settlement; proration only when released; decisions before approved deadline. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: first-come recall. Candidate: deadline min-cost flow. Advanced: stochastic completion and tender proration.

Evaluation: weighted unmet, expense, deadlines; revoked election and revised cutoff. Risk: tender eligibility and acceptance distinct; no overrides.

Economics: Illustrative only, not measured: 24-month project expenditure $130k (engineering, data, maintenance); annual operating benefit $100k net of incremental execution costs, assumed after 6 months. Driver: 500 elections × $200 net avoidable cost annually. ROI=(B*(24-d)/12−C)/C=+15.4%; 50% benefit=-42.3%; zero benefit=−100%; break-even annual benefit $86.7k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Medium; constrained corporate-action operations. Difficulty medium-high (editorial assumption). Novelty relative to archive: Proxy recall concerns voting; spin-offs are mandatory entitlements.

Public source starting points checked December 18, 2026:
- [DTCC reorganizations](https://www.dtcc.com/products-and-services/asset-services/corporate-actions-processing/reorganizations) — Election workflow reference, not open historical election records.
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.

Licensed: historical offer terms and corporate actions. Permissioned: authorized elections and loan events; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: OR-Tools, SimPy, Polars, lifelines.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
