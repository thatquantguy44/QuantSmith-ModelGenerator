# International ETF Holiday Fair-Value Hedge Error
**B19 · Domestic/global quantitative markets · US-listed funds holding Asia/Europe equities · 89/100 · design only**
## Research question
Underlying exchanges may be closed while ETFs trade, so reported premium can mix stale valuation with genuine liquidity cost. Decision hypothesis: Market-clock-adjusted proxy fair value reduces next-open basket hedge error by 10% versus unadjusted local-close NAV and simple regional beta.
## Mathematical specification
FV_t=Σ_i w_i P_i,last FX_i,t exp(β_i r_proxy,t); weights known at t, P local close and FX USD conversion; hedge z minimizes expected squared reopening error plus costs; cap participation and no claim of creation access.
## Design
Data: ETF quotes, public holdings snapshots, official NAV methodology, local calendars/closes, FX and proxy futures. Availability: Freeze as-of holdings and local market close; only proxy moves observed before decision; next open is outcome, not feature.
Baseline: Local-close NAV and simple regional beta. Candidate: Market-clock conditional fair-value interval. Advanced: Kalman latent value with asynchronous observations and robust hedge.
Metrics: next-open hedge RMSE, interval coverage, net spread cost. Go/no-go: ≥10% lower RMSE vs both baselines; report official fair-valued NAV separately; no arbitrage claim.
Risk: ETF portfolio may change and fair valuation vendor methodology is unknown.. Capacity: Shadow only for liquid ETFs; include FX and hedge bid/ask, no AP assumption.
Difficulty: Medium. Production feasibility: Medium-high; timestamped pricing gate. Publication potential: Asynchronous portfolio valuation.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $135k (development, data and maintenance); launch after 6 months; annual operating benefit net of direct incremental execution costs $100k, assumed from $100m annual eligible hedge turnover × 10 bps avoided tracking cost. Gross 24-month benefit $150.0k; net ROI +11.1% = (benefit−cost)/cost. At 50% benefit realization ROI -44.4%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $90.0k.
## Sources and novelty
- [SEC filing example on international fair valuation](https://www.sec.gov/Archives/edgar/data/1415726/000143774923011700/inetfs20230419c_497.htm) — Example of different international closing times and valuation adjustments; not universal NAV methodology. (page checked 2026-12-07; actual dataset coverage and rights not verified).
- [SEC N-PORT datasets](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Publicly disseminated fund holdings; bulk releases quarterly, cannot establish individual loan-return clocks or owner-specific permissions. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed synchronized ETF and constituent prices, historical holdings. Permissioned: Approved basket hedge and execution data (not in public repository).
Batch 14 TRACE credit ETF stress is bond illiquidity; Batch 16 ADR price discovery is cross-listed single stocks; this is holiday basket fair value.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
