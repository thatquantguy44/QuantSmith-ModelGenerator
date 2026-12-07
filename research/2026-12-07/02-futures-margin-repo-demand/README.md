# Treasury Futures Margin Shock to Repo Demand
**A02 · Securities finance · US Treasury futures and repo · 96/100 · design only**
## Research question
Variation margin on leveraged Treasury hedges may induce funding demand separately from price or issuance shocks. Decision hypothesis: Lag-safe futures-margin proxies improve five-day funding-volume tail forecasts by 10% over repo-only history.
## Mathematical specification
Qτ(V_{t+5}|X_t)=aτ+bτ M_t+cτ Z_t; M_t=Σ_k max(0,-q_k ΔF_k m_k), q_k signed futures positions, m_k dollar multiplier, V future repo volume USD. q from last released aggregate; proxy not trader-level VM.
## Design
Data: contract, signed category position, futures settlement price, multiplier, rate/volume vintage, issuance controls. Availability: Weekly COT after actual Friday publication; settlement and OFR releases after their published timestamps; forecast next five sessions.
Baseline: Historical repo volume and rate lags. Candidate: Quantile regression using signed margin shock proxies. Advanced: State-space latent leverage with regime-dependent impulse responses.
Metrics: pinball loss, exceedance calibration, alert precision. Go/no-go: ≥10% lower holdout 90th-percentile pinball loss at comparable coverage; robust excluding 2020.
Risk: COT categories do not identify basis trades; reverse causality and double counting.. Capacity: Weekly risk alerts first; no inferred actionable CUSIP quote; licensed settlement history for sizing.
Difficulty: Medium-high. Production feasibility: High monitoring; medium causal identification. Publication potential: Cross-market transmission and forecast calibration.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $145k (development, data and maintenance); launch after 6 months; annual operating benefit net of direct incremental execution costs $110k, assumed from 550 risk-review hours × $160 plus $22k avoided investigation per year. Gross 24-month benefit $165.0k; net ROI +13.8% = (benefit−cost)/cost. At 50% benefit realization ROI -43.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $96.7k.
## Sources and novelty
- [OFR repo release](https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/) — Aggregate cleared and tri-party series are generally delayed one and two days respectively, preliminary daily update at 3 PM; not executable quotes. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [CFTC COT historical reports](https://www.cftc.gov/MarketReports/CommitmentsofTraders/index.htm) — Tuesday positions generally released Friday; categories are not strategy labels. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [Barth and Kahn, Hedge Funds and the Treasury Cash-Futures Disconnect (2021)](https://www.financialresearch.gov/working-papers/2021/04/01/hedge-funds-and-the-treasury-cash-futures-disconnect/) — Research on basis trade repo rollover and futures margin risk; proposed forecasting test is separate. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Futures settlements/margin schedules and executable repo quotes. Permissioned: Approved aggregate funding and margin history for causal validation (not in public repository).
Batch 20 hedge-fund concentration bounds and Batch 14 dealer absorption differ: this isolates margin cash-flow shocks and subsequent funding demand.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
