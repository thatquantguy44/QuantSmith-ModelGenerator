# Repo Ex-Coupon Collateral Coverage Discontinuity
**A — Securities finance | US/UK bonds | 96/100 | proposal only**

Decision/problem: Separate coupon detachment valuation changes from genuine margin deficits.

H1 / preregistered proposed gate: Reduce false margin alerts 25% with zero seeded missed coverage deficits.

Mathematical design: G=R−[Σ_i q_i(P_i+AI_i)(1−h_i)/100+E]; R required coverage, q face, P clean price, AI accrued per 100, h haircut, E explicitly eligible receivable; otherwise E=0.

Data and availability: bond, coupon schedule, price convention, ex-date, receivable status, haircut; as-of approved terms and marks before margin run. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: clean price or stale dirty mark. Candidate: coupon-state coverage ledger. Advanced: scenario bounds for delayed coupon receipts.

Evaluation: false alerts, missed deficits and cent reconciliation; negative AI where allowed and double count fixtures. Risk: coupon receipt/ownership and ex-date conventions differ.

Economics: Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $110k net of incremental execution costs, assumed after 5 months. Driver: 1,100 investigations × $100 net annually. ROI=(B*(24-d)/12−C)/C=+45.1%; 50% benefit=-27.4%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High conditional on terms; valuation error taxonomy. Difficulty medium (editorial assumption). Novelty relative to archive: Not repo coupon cash-flow netting or principal accrual; target eligible coverage.

Public source starting points checked December 18, 2026:
- [ICMA repo introduction](https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/) — Temporary collateral use; not specific legal terms.
- [Treasury MSPD](https://fiscaldata.treasury.gov/datasets/monthly-statement-public-debt/) — CUSIP maturity and coupon schedule; November vintage updated December 4.

Licensed: clean/dirty marks and local bond calendars. Permissioned: authorized margin agreements and settled coupon records; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: QuantLib, Decimal, Polars, Hypothesis.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
