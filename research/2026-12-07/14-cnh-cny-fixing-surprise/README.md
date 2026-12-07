# China RMB Fixing Surprise and Offshore Hedge Basis
**B14 · Domestic/global quantitative markets · China / Hong Kong FX · 94/100 · design only**
## Research question
Official fixing and offshore tradable exchange rates may diverge; hedgers need to distinguish a policy signal from ordinary carry. Decision hypothesis: A pre-fix expected-parity residual improves one-day CNH hedge-error MAE by 10% over prior-close basis.
## Mathematical specification
s_t=log(Fix_t)−log(E_{t−}[Fix_t]); b_t=log(CNH_t)−log(CNY_t); min_h E[(r_exposure−h r_hedge)^2]+c|Δh|; h bounded by authorized offshore notional. Quotes USD/CNY convention fixed.
## Design
Data: official central parity, prior CNY close, basket currencies, CNH/CNY quotes, forward points, holidays. Availability: Expectation frozen before fixing; trading decision only after actual publication and executable offshore quote; align local clocks.
Baseline: Prior-close basis and fixed hedge. Candidate: Release-aligned residual + error-correction hedge. Advanced: Regime-switching state-space with robust hedge bounds.
Metrics: hedge RMSE, cost-adjusted tracking error, tail loss. Go/no-go: ≥10% lower hedge RMSE and no worse 95% ES at same cost; no CNY access assumption.
Risk: Fixing formation may change and offshore/onshore access differs; no claim of intervention.. Capacity: Offshore instruments only where approved; depth/spread, rollover and capital constraints.
Difficulty: Medium-high. Production feasibility: Medium-high with licensed prices. Publication potential: Microstructure of segmented FX hedges.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $145k (development, data and maintenance); launch after 7 months; annual operating benefit net of direct incremental execution costs $105k, assumed from $100m eligible hedge exposure × 10.5 bps annual net tracking-cost saving scenario. Gross 24-month benefit $148.8k; net ROI +2.6% = (benefit−cost)/cost. At 50% benefit realization ROI -48.7%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $102.4k.
## Sources and novelty
- [CFETS exchange rate working group](https://www.chinamoney.org.cn/english/cfxerw/) — Daily business-day RMB central parity and historical rates; forward and onshore execution not supplied here. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed timestamped CNY/CNH/NDF prices and execution. Permissioned: Approved currency exposure and permitted instruments (not in public repository).
Batch 16 Japan intervention/skew studies official intervention events; this tests daily fixing residual and hedging segmentation.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
