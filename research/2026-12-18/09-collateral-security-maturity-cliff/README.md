# Collateral Security Maturity Coverage Cliff
**A — Securities finance | US Treasury collateral | 89/100 | proposal only**

Decision/problem: Preposition replacements for maturing pledged securities.

H1 / preregistered proposed gate: Reduce peak coverage-shortfall ES 10% without larger carrying budget.

Mathematical design: C_jt=Σ_i q_ijt v_it(1−h_ij)1{t<m_i}+K_jt; m redemption timestamp, K settled eligible cash; minimize carry and transfer cost with coverage/inventory constraints.

Data and availability: CUSIP,maturity,coupon,lot,pledge,coverage,lead time; issue terms known before planning; no unsettled proceeds counted. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: replace on maturity day. Candidate: time-expanded LP ladder. Advanced: robust settlement lag and redemption cash scenarios.

Evaluation: shortfall ES, cost; holiday maturity and pending proceeds. Risk: public Treasury stock not pledged inventory; contract rights differ.

Economics: Illustrative only, not measured: 24-month project expenditure $130k (engineering, data, maintenance); annual operating benefit $100k net of incremental execution costs, assumed after 6 months. Driver: $500m collateral × 2bp assumed net annual transfer/buffer cost reduction. ROI=(B*(24-d)/12−C)/C=+15.4%; 50% benefit=-42.3%; zero benefit=−100%; break-even annual benefit $86.7k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: High synthetic, medium integration; asset expiry economics. Difficulty medium-high (editorial assumption). Novelty relative to archive: Prior maturity gap is financing liabilities, not collateral asset expiry.

Public source starting points checked December 18, 2026:
- [Treasury MSPD](https://fiscaldata.treasury.gov/datasets/monthly-statement-public-debt/) — CUSIP maturity and coupon schedule; November vintage updated December 4.
- [ICMA repo introduction](https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/) — Temporary collateral use; not specific legal terms.

Licensed: bond marks and funding prices. Permissioned: encumbrances and authorized routes; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: cvxpy, HiGHS, Polars, SimPy.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
