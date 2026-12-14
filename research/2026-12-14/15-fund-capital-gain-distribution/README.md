# README — Mutual Fund Capital-Gain Distribution Tax Drag Nowcast
B — Domestic/global quant | US taxable fund allocation | ID 15
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**15 · Mutual Fund Capital-Gain Distribution Tax Drag Nowcast** (B — Domestic/global quant; US taxable fund allocation; priority 93/100)

Problem: Investors may underestimate taxable fund distributions ahead of portfolio selection. Decision/value: Estimate distribution risk before taxable allocations; no personalized tax advice. H1: Preannounced distribution and realized-gain features improve distribution-size MAE 10% over historical yield.

Formulation: D_i=G_i/N_i; G=USD distributable realized gains after applicable offsets, N=shares; estimated tax drag τD/P with assumed tax rate τ and NAV P; uncertainty if tax basis unknown.

Data/time: fund filings, announced estimates and dates, distribution outcomes, NAV, turnover; use only public announcements available before allocation. Baseline: prior-year distribution yield. Candidate: hierarchical two-part distribution-size model. Advanced: interval forecast with flows and embedded gains uncertainty. Gate: ≥10% lower MAE and calibrated 80% interval coverage; no leakage. Risk: holdings market value not tax basis; tax treatment varies. Difficulty/feasibility: medium/high for public estimates. Publication direction: Fund distribution forecasting and after-tax implementation. Novelty: Different from prior wash-sale optimization: fund-level distributed gain uncertainty.

Hypothetical 24-month total project expenditure $110k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 5 months. Driver: $60m hypothetical eligible assets × 15 bp annual avoidable tax drag. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+29.5%; at half benefit -35.2%; at zero benefit −100%; annual break-even $69.5k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [SEC N-PORT data](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets); [IRS Publication 550](https://www.irs.gov/publications/p550); [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces). Licensed: historical distributions, fund NAV and survivorship-free universe. Permissioned: approved hypothetical tax scenarios. Tools (proposed): polars,statsmodels,pymc.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
