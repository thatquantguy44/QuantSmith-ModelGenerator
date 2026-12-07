# Euro-Area Signed Wage Agreement Coverage and Services Inflation
**B11 · Domestic/global quantitative markets · Euro area, country panels · 97/100 · design only**
## Research question
Forward wage tracker signals have uneven coverage and can mislead services-inflation forecasts. Decision hypothesis: Coverage-weighted signed-wage signals improve six-month services inflation MAE by 10% over autoregression and lagged wages.
## Mathematical specification
π_c,t+h=α_c+ρπ_c,t+β w_c,t(h)·κ_c,t(h)+γZ_c,t+ε; π annualized services inflation, w signed negotiated wage growth, κ employee coverage [0,1], h=6 months; compare unweighted wage model.
## Design
Data: wage tracker release vintage, coverage, smoothed/unsmoothed wages, HICP flash/final, productivity, country. Availability: After tracker public release, forecast future HICP; separate flash/final and freeze vintage; horizon coverage not realized wage data.
Baseline: AR services inflation plus lagged wages. Candidate: Coverage-weighted hierarchical distributed lag. Advanced: Measurement-error state-space model with partial pooling.
Metrics: MAE pp, interval coverage, country holdout stability. Go/no-go: ≥10% lower MAE vs both baselines; ≥80% empirical coverage for 90% interval; no one-country dependence.
Risk: Coverage endogeneity, overlapping wage horizons and energy/tax effects.. Capacity: Monthly risk nowcast first; trading requires executable rates costs and policy approval.
Difficulty: Medium. Production feasibility: High monitoring; medium pricing. Publication potential: Measurement-error macro forecasting.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $120k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $110k, assumed from 550 analyst hours × $160 plus $22k avoided research duplication. Gross 24-month benefit $174.2k; net ROI +45.1% = (benefit−cost)/cost. At 50% benefit realization ROI -27.4%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $75.8k.
## Sources and novelty
- [ECB wage tracker Nov 4 2026](https://www.ecb.europa.eu/press/pr/date/2026/html/ecb.pr261104~caf181d7ac.cs.html) — Forward-looking signed agreements with declining coverage at longer horizons; not a realized wage forecast. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Eurostat HICP release information](https://ec.europa.eu/eurostat/web/hicp/information-data) — Flash and final monthly releases differ; retain publication times and revisions. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed consensus expectations and rates instruments for P&L. Permissioned: Approved macro risk exposures for shadow monitoring (not in public repository).
Batch 17 India food CPI and Batch 19 Japan wages JGB differ: euro services inflation conditional on negotiated coverage.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
