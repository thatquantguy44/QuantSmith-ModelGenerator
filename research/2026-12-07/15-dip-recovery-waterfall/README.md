# US Chapter 11 DIP Priority and Recovery Waterfall
**B15 · Domestic/global quantitative markets · US distressed corporate credit · 93/100 · design only**
## Research question
Headline debt/EBITDA overlooks court-authorized DIP priming and collateral priority; recovery estimates may misrank claims. Decision hypothesis: Court-order-aware priority waterfalls reduce held-out unsecured recovery MAE by 10% versus leverage-only estimates.
## Mathematical specification
R_j=min(C_j,max(A−Σ_{k≺j} R_k,0)) for strictly senior claims j, asset value A and claim cap C_j USD; pari passu group distributes pro rata; scenarios include disputed liens and admin costs; recovery rate R_j/C_j.
## Design
Data: case docket, motion/order date, DIP amount/priority, claims, asset scenario, confirmed plan and distributions. Availability: Only orders/documents publicly available by valuation date; distinguish motion from granted order; labels mature after actual distribution.
Baseline: Leverage and industry median recovery. Candidate: Evidence-extracted legal-priority waterfall and scenario bounds. Advanced: Bayesian asset value with disputed-claim scenarios and censored recovery.
Metrics: recovery MAE pp, interval coverage, extraction precision. Go/no-go: ≥10% lower MAE, ≥98% priority extraction precision on adjudicated sample; no inferred missing order.
Risk: RECAP coverage selection; recoveries delayed; legal interpretation requires specialist.. Capacity: Research sample 100 cases target; paid docket data and licensed bond histories gate scaling.
Difficulty: High. Production feasibility: Medium; case completeness blocker. Publication potential: Document-grounded recovery bounds.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $165k (development, data and maintenance); launch after 9 months; annual operating benefit net of direct incremental execution costs $100k, assumed from 400 analyst hours × $150 plus $40k annual avoided manual case work. Gross 24-month benefit $125.0k; net ROI -24.2% = (benefit−cost)/cost. At 50% benefit realization ROI -62.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $132.0k.
## Sources and novelty
- [US Courts bankruptcy filings statistics](https://www.uscourts.gov/data-news/reports/statistical-reports/bankruptcy-filings-statistics) — Aggregate bankruptcy filings, not individual creditor recoveries. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Free Law Project RECAP API documentation](https://wiki.free.law/c/courtlistener/help/api/rest/v4/recap) — Docket retrieval and document access documentation; completeness and paid access vary. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submissions and XBRL APIs; use actual accession/publication and original document rather than revised facts. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed restructuring case and bond recovery databases/PACER access. Permissioned: Approved analyst annotations and portfolios (not in public repository).
Prior BDC marks and frontier DSA address different credit assets; no previous court-ordered priority waterfall.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
