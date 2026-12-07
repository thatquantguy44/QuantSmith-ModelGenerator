# India Small-Cap Mutual Fund Flow Pressure and Exit Costs
**B16 · Domestic/global quantitative markets · India domestic equities · 92/100 · design only**
## Research question
Fund category subscriptions and redemptions may be large relative to small-cap trading depth; ownership snapshots alone miss flow pressure. Decision hypothesis: Flow-to-lagged-holdings pressure improves next-month liquidity-tail pinball loss by 10% vs ADV and volatility.
## Mathematical specification
P_i,t=Σ_f Flow_f,t w_i,f,t−1 / max(ADV_i,t−1,ε), in trading days; Flow INR, w lagged portfolio share, ADV INR/day. Estimate Q90(spread/impact|P,X); cap proposed trade ≤5% trailing ADV and actual mandate.
## Design
Data: AMFI release category flows, fund-level flows/AUM, lagged disclosed holdings, ADV, quotes, fees. Availability: Only published monthly reports and previously available holdings; fund-level missingness not imputed from aggregate as fact.
Baseline: ADV/volatility-only liquidity risk. Candidate: Flow-weighted pressure quantile panel. Advanced: Hierarchical fund redemption scenarios and nonlinear impact.
Metrics: pinball loss, tail alert recall, realized slippage. Go/no-go: ≥10% lower pinball loss with matched alert rate; stable across excluded fund families.
Risk: Flows react to returns; public aggregate insufficient for stock attribution.. Capacity: Start category-level monitor; fund-level data and capacity constraints required for execution.
Difficulty: Medium-high. Production feasibility: High aggregate monitor; medium stock-level. Publication potential: Flow-to-market-depth transmission.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $140k (development, data and maintenance); launch after 7 months; annual operating benefit net of direct incremental execution costs $110k, assumed from $100m turnover × 11 bps annual avoided execution cost. Gross 24-month benefit $155.8k; net ROI +11.3% = (benefit−cost)/cost. At 50% benefit realization ROI -44.3%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $98.8k.
## Sources and novelty
- [AMFI monthly data](https://www.amfiindia.com/research-information/amfi-monthly) — Published monthly fund reports; category aggregates alone cannot identify stock-level flows. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed fund-level flows, holdings, executable Indian equity data. Permissioned: Approved orders and slippage for validation (not in public repository).
Batch 20 13F ownership crowding measures reported ownership stocks; here fund subscriptions/redemptions and exit impact in India.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
