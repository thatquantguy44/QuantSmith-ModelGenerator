# Japan Wage-Release Surprise and JGB Term Premium
**QMG-20261130-13 | B — Domestic/global quant markets | Japan wages, nominal JGBs and yen | priority 94/100 | proposed design**

## Research case and economic decision
**Problem:** Nominal wage news could change inflation expectations or real-growth expectations; same sign of JGB response is not guaranteed. **Decision:** adjust Japanese duration risk on dated wage releases. **Hypothesis (unverified):** Does contractual-earnings surprise improve 2- to 10-year JGB curve move forecasting beyond Tankan and inflation consensus?

**Economic value:** JGB futures margin and overseas FX hedge costs bound deployable duration. **Capacity/execution:** Subtract JGB futures spread, DV01 slippage, FX hedge carry and release-time fill latency.

**Research method:** Compare Tankan-only JGB duration neutral against local projections by wage surprise and inflation regime; extend to Bayesian yield-curve decomposition with cross-asset controls only if the baseline loses in prospective replay. **Metrics:** OOS yield forecast bp, DV01-adjusted net return, drawdown, regime stability. **Difficulty:** Medium. **Production feasibility:** Official wage releases usable; pre-release expectations and ticks licensed.

**Purely illustrative 24-month ROI:** (assumed $155k gross annual value × (24−6)/12 active years × 70% adoption × 65% usable-capacity/net-execution factor − assumed $160k all-in 24-month build, operations and data cost) / $160k = **-33.9%** ($105.8k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Wage-inflation-risk decomposition; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
