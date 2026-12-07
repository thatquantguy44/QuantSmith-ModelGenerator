# US Corporate Defined-Benefit Pension Discount-Rate Exposure
**B20 · Domestic/global quantitative markets · US listed corporates / credit and equity · 88/100 · design only**
## Research question
Corporate pension funded-status changes can affect contributions, leverage and future cash flows independently of operating earnings. Decision hypothesis: Disclosure-derived liability duration and asset allocation improve next-year contribution-risk MAE by 10% over funded status alone.
## Mathematical specification
ΔL≈−D_L L Δy+0.5 C_L L Δy²; ΔA=Σ_k A_k r_k; deficit=max(L+ΔL−A−ΔA,0); L,A USD, D years, C year²; constrain scenarios to disclosed plan and distinguish economic from accounting contributions.
## Design
Data: as-filed pension note assets/liabilities, discount rate, sensitivities, planned contributions, asset mix, yield/returns. Availability: At filing accession; do not use later amended note; current yield scenario not realized future cash flow; holdout next annual contribution.
Baseline: Funded ratio and trailing contributions. Candidate: Disclosure-based duration/asset stress and panel forecast. Advanced: Hierarchical plan-level duration inference and stochastic cash-flow policy.
Metrics: contribution MAE USD scaled by assets, stress ranking, extraction accuracy. Go/no-go: ≥10% lower MAE and ≥98% verified numeric field precision; separate contributions from accounting expense.
Risk: Discount-rate sensitivity disclosure incomplete; funding regulation and sponsor discretion confound.. Capacity: Annual risk research first; public accounting not position-level hedge; no trading assumed.
Difficulty: Medium. Production feasibility: High prototype; medium empirical. Publication potential: Pension disclosure sensitivity and cash-flow risk.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $115k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $95k, assumed from 500 analyst hours × $150 plus $20k annual avoided model rework. Gross 24-month benefit $150.4k; net ROI +30.8% = (benefit−cost)/cost. At 50% benefit realization ROI -34.6%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $72.6k.
## Sources and novelty
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Submissions and XBRL APIs; use actual accession/publication and original document rather than revised facts. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [SEC financial statement and notes data](https://www.sec.gov/data-research/sec-markets-data/financial-statement-notes-data-sets) — As-filed numeric and text disclosures in monthly bulk files; availability of individual note fields varies. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed issuer bond spreads, equity returns and pension data. Permissioned: Approved credit scenarios/holdings (not in public repository).
Batch 18 global pension rebalancing concerns pension portfolio trades; this addresses corporate sponsor liabilities and contributions.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
