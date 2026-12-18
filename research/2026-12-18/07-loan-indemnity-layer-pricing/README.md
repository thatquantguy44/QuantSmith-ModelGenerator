# Securities Loan Indemnity Deductible Attachment
**A — Securities finance | US agency lending | 91/100 | proposal only**

Decision/problem: Estimate contract-specific contingent indemnity layers.

H1 / preregistered proposed gate: Improve stress-cost MAE 10% over proportional allocation and reproduce fixture payouts exactly.

Mathematical design: P_s=min(L,max(0,X_s−D)); X covered loss, D deductible, L limit; expected payout Σp_s P_s plus capital/expense. Exclusions applied first.

Data and availability: coverage ID, exclusions, limits, loss definition, collateral closeout; known approved scope before quote; realized loss labels later. All rows require observed_at, published_at, available_at, version, source and license; available_at≤decision_at.

Baseline: proportional notional cost. Candidate: payout waterfall Monte Carlo. Advanced: robust tail allocation with sparse-loss bounds.

Evaluation: payout exactness, stress MAE; exclusions and exhausted aggregate limit. Risk: deductibles are hypothetical contract terms, not universal market features.

Economics: Illustrative only, not measured: 24-month project expenditure $155k (engineering, data, maintenance); annual operating benefit $90k net of incremental execution costs, assumed after 7 months. Driver: $300m hypothetical covered balance × 3bp avoided annual underpricing. ROI=(B*(24-d)/12−C)/C=-17.7%; 50% benefit=-58.9%; zero benefit=−100%; break-even annual benefit $109.4k. No double counting; actual capacity/adoption/costs unverified.

Difficulty/feasibility/publication: Low-medium; contingent guarantee layer pricing. Difficulty high (editorial assumption). Novelty relative to archive: Wrong-way risk models loss; sponsor guaranty is different protection.

Public source starting points checked December 18, 2026:
- [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submission histories and XBRL; footnotes require evidence parsing.
- [ICMA repo introduction](https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/1-what-is-a-repo/) — Temporary collateral use; not specific legal terms.

Licensed: credit and liquidation marks. Permissioned: authorized coverage terms and claims; never publish records. No exact entitlement or paper-level novelty established. Tool proposals: numpy, scipy, Decimal, Hypothesis.

## Documents
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
