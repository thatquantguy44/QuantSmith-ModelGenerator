# Australia Iron-Ore Export Revisions and AUD/Mining Equity Exposure
**QMG-20261130-16 | B — Domestic/global quant markets | Australia iron ore, AUD/USD and Australian listed miners | priority 91/100 | proposed design**

## Research case and economic decision
**Problem:** Export values combine price and volume; conflating them can misstate mining income and currency exposure. **Decision:** shift cross-asset hedge when physical exports revise. **Hypothesis (unverified):** Do quantity-based first-release export surprises improve 20-day AUD and mining-equity relative returns beyond global iron-ore price changes?

**Economic value:** AUD depth high but issuer equity depth and export seasonality limit opportunity. **Capacity/execution:** Use post-release ASX/AUD quotes; subtract broker spread, FX hedge and stock turnover.

**Research method:** Compare Iron-ore price-only hedge against price/quantity decomposition in matched release windows; extend to Bayesian multi-output cross-asset exposure model only if the baseline loses in prospective replay. **Metrics:** Incremental OOS R2, hedged drawdown, cost-adjusted relative return. **Difficulty:** Medium. **Production feasibility:** ABS historical release pages public; market quotes licensed.

**Purely illustrative 24-month ROI:** (assumed $155k gross annual value × (24−6)/12 active years × 75% adoption × 65% usable-capacity/net-execution factor − assumed $160k all-in 24-month build, operations and data cost) / $160k = **-29.2%** ($113.3k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Terms-of-trade decomposition; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
