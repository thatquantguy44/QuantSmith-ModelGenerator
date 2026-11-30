# South African Fiscal Surprise and Inflation-Linked Bond Breakevens
**QMG-20261130-19 | B — Domestic/global quant markets | South Africa nominal and inflation-linked sovereign bonds and ZAR | priority 88/100 | proposed design**

## Research case and economic decision
**Problem:** A fiscal surprise may move both nominal and linker yields, and naive breakeven change can include liquidity and FX risk. **Decision:** separate inflation compensation from credit/fiscal premium at budget release. **Hypothesis (unverified):** Do first-public budget borrowing and debt-service revisions explain 5-day real-versus-nominal yield changes beyond global rates and inflation releases?

**Economic value:** Linker liquidity and ZAR hedge spreads likely dominate paper results at scale. **Capacity/execution:** Subtract thin linker bid/ask, duration hedge cost, tax difference and FX hedge where relevant.

**Research method:** Compare Global-rate beta and prior inflation breakeven against matched-duration budget event study with liquidity controls; extend to joint curve and ZAR latent fiscal/inflation decomposition only if the baseline loses in prospective replay. **Metrics:** Matched-duration breakeven bp error, liquidity-adjusted net hedge, drawdown. **Difficulty:** High. **Production feasibility:** Public budget event study feasible; liquid quotes require license.

**Purely illustrative 24-month ROI:** (assumed $140k gross annual value × (24−8)/12 active years × 70% adoption × 60% usable-capacity/net-execution factor − assumed $165k all-in 24-month build, operations and data cost) / $165k = **-52.5%** ($78.4k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Emerging fiscal news and linker market design; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
