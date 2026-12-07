# UK Gilt LDI Nonlinear Duration-Liquidity Feedback
**B17 · Domestic/global quantitative markets · United Kingdom rates · 91/100 · design only**
## Research question
A linear DV01 stress ignores nonlinear forced selling when derivative margin drains pension liquidity. Decision hypothesis: Liquidity-triggered convex feedback improves held-out gilt curve stress-tail calibration over duration-only stress.
## Mathematical specification
Sell_s=max(0,VM_s−B_s)/cash_per_unit; Δy_s=shock_s+λ Sell_s; VM_s from signed derivative value change GBP, B liquid cash GBP, λ yield bps/unit sold; cap sales by eligible holdings, require stable or bounded fixed point.
## Design
Data: nominal/real gilt curves, swap DV01 proxies, stress buffer scenarios, market depth and historical liquidity. Availability: BoE curves only after published following-day update; no use of same-day future public curve; stress scenarios use as-of exposures.
Baseline: Linear duration shock with fixed liquidity cost. Candidate: Piecewise threshold feedback simulation. Advanced: Heterogeneous agent fixed point with endogenous market depth.
Metrics: tail exceedance calibration, stress yield error, sensitivity. Go/no-go: ≥10% lower holdout stress quantile loss; no calibration exclusively on 2022; bounded results under shocks.
Risk: Public curves do not reveal actual LDI leverage; microdata access required to validate causality.. Capacity: Scenario/risk tool only initially; no implied tradable gilt levels.
Difficulty: High. Production feasibility: Medium; leverage calibration blocker. Publication potential: Nonlinear systemic rates stress.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $160k (development, data and maintenance); launch after 8 months; annual operating benefit net of direct incremental execution costs $80k, assumed from 400 stress-review hours × $150 plus $20k annual scenario tooling savings. Gross 24-month benefit $106.7k; net ROI -33.3% = (benefit−cost)/cost. At 50% benefit realization ROI -66.7%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $120.0k.
## Sources and novelty
- [BoE UK yield curves](https://www.bankofengland.co.uk/statistics/yield-curves) — Fitted curves targeted for publication by noon following business day; not live executable quotes. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Pinter, An anatomy of the 2022 gilt market crisis (2023)](https://www.bankofengland.co.uk/working-paper/2023/an-anatomy-of-the-2022-gilt-market-crisis) — Transaction-level research documents LDI selling and illiquidity in 2022; underlying microdata not public. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed gilt/swap tick data and liquidity measures. Permissioned: Approved representative LDI exposure/liquidity scenarios (not in public repository).
Batch 15 covariance controller and Batch 18 pension rebalancing target allocation; this models sterling duration feedback and liquidity risk.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
