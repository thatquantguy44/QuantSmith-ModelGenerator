# Cash Equity versus Total-Return Swap Financing Frontier
**A04 · Securities finance · US and UK institutional equity financing · 94/100 · design only**
## Research question
Physical and synthetic long exposures differ in financing spread, margin, dividends and counterparty limits. Decision hypothesis: A matched cash/TRS cost frontier reduces realized all-in holding cost by 5% for legally comparable exposures.
## Mathematical specification
min_x Σ_j x_j(carry_j+margin_cost_j+tax_j+execution_j)+λ ES95(L(x)); x_j USD exposure allocation; Σ x_j=N, 0≤x_j≤eligible capacity_j, matched delta/dividend exposure and approved counterparties.
## Design
Data: spot quotes, swap financing spread, dividend terms, reset dates, initial/variation margin, legal/tax treatment. Availability: Use executable quotes before decision; terms effective and received at t; never use realized dividends as expectations.
Baseline: Physical cash financing benchmark under same exposure. Candidate: Constrained scenario cost frontier. Advanced: Distributionally robust allocation including basis, tax and closeout scenarios.
Metrics: net annualized cost bps, hedge error, margin ES, feasible capacity. Go/no-go: ≥5% cost reduction at matched exposure; no worse stress ES or eligibility breaches.
Risk: Public swap prints omit negotiated economics; tax/legal equivalence not assumed.. Capacity: Limit pilot to authorized matched products; include unwind and collateral funding; no live trading.
Difficulty: High. Production feasibility: Medium after quote/terms access. Publication potential: Financing frontier with counterparty and basis constraints.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $180k (development, data and maintenance); launch after 8 months; annual operating benefit net of direct incremental execution costs $150k, assumed from $300m equivalent exposure × 5 bps annual net savings. Gross 24-month benefit $200.0k; net ROI +11.1% = (benefit−cost)/cost. At 50% benefit realization ROI -44.4%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $135.0k.
## Sources and novelty
- [SEC security-based swap repositories](https://www.sec.gov/about/divisions-offices/division-trading-markets/security-based-swap-markets/security-based-swap-data-repositories) — Public dissemination framework, not proof of full executable financing terms. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [BIS CRE50 counterparty credit risk terminology](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/50/inforce/2019-12-15/published/2024-07-05) — Defines netting sets by legally enforceable arrangements; local applicability requires counsel. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed executable TRS and equity pricing. Permissioned: Approved financing terms, eligibility and costs (not in public repository).
Batch 13 options parity estimates synthetic borrow; here long cash versus TRS contractual financing allocation.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
