# South African PGM Powertrain-Mix Demand and Relative Margin
**B18 · Domestic/global quantitative markets · South Africa / global autos / platinum and palladium · 90/100 · design only**
## Research question
EV and hybrid adoption affect autocatalyst demand differently; headline total vehicle sales can obscure PGM-specific demand. Decision hypothesis: Powertrain-weighted PGM demand scenarios improve annual producer margin forecasts by 10% vs aggregate auto sales and metal prices.
## Mathematical specification
D_m,t=Σ_p N_p,t ℓ_m,p,t; N vehicles by powertrain, ℓ grams of metal m per vehicle, D grams; margin=Σ_m P_m Q_m−cost; loading intervals, no assumed exact substitution, regional mix constraints.
## Design
Data: IEA sales by powertrain, USGS supply, loadings ranges, producer volumes/cost, prices and FX. Availability: Use only observed historical EV data released at t; projections explicit scenario, never actual; annual report release vintages.
Baseline: Aggregate car sales and trailing PGM prices. Candidate: Physical demand accounting with scenario ranges. Advanced: Hierarchical substitution elasticity and producer margin model.
Metrics: margin MAE, demand interval coverage, sensitivity. Go/no-go: ≥10% lower margin MAE; rank stability across loading bounds; if not, publish scenario only.
Risk: Unknown catalyst loadings and recycled supply; metal prices endogenous.. Capacity: Quarterly/annual scenario tool; commodity hedges require licensed price/depth and contract basis.
Difficulty: Medium. Production feasibility: High scenario; medium empirical. Publication potential: Physical input substitution and uncertainty bounds.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $140k (development, data and maintenance); launch after 7 months; annual operating benefit net of direct incremental execution costs $75k, assumed from 375 analyst hours × $160 plus $15k annual reusable data savings. Gross 24-month benefit $106.3k; net ROI -24.1% = (benefit−cost)/cost. At 50% benefit realization ROI -62.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $98.8k.
## Sources and novelty
- [USGS platinum-group metals statistics](https://www.usgs.gov/centers/national-minerals-information-center/platinum-group-metals-statistics-and-information) — Commodity industry statistics; not real-time prices or vehicle catalyst loadings. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [IEA Global EV Data Explorer](https://www.iea.org/data-and-statistics/data-tools/global-ev-data-explorer) — Historical and projected EV data; separate projections from observations. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed PGM prices, catalyst loadings, producer estimates. Permissioned: Approved commodity/producer exposure scenarios (not in public repository).
Earlier fertilizer and palm-oil substitution involve agriculture; this is automotive technology mix and PGM margins.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
