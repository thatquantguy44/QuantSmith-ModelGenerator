# COFER Methodology Break and Global Currency Allocation Risk
**QMG-20261130-17 | B — Domestic/global quant markets | Global reserve currencies USD, EUR, JPY, GBP | priority 90/100 | proposed design**

## Research case and economic decision
**Problem:** IMF COFER methodological backcast can be mistaken for first-public reserve flows in a historical FX signal. **Decision:** prevent spurious reserve-flow narratives in strategic currency allocation. **Hypothesis (unverified):** Does a release-vintage and valuation-adjusted COFER signal improve quarterly currency risk budgeting over latest-vintage momentum, and does the latter fail a strict first-public replay?

**Economic value:** Slow quarterly cycle, limited independent samples; allocation risk control not a daily trading alpha claim. **Capacity/execution:** Deduct forward carry, rebalance spread and portfolio allocation turnover on quarterly decisions.

**Research method:** Compare Static allocation and latest-vintage trend (tested only as intentionally unsafe comparator) against reconstructed first-release COFER valuation-adjusted flow with abstention; extend to hierarchical macro regime model, monitored for methodological break only if the baseline loses in prospective replay. **Metrics:** Vintage-replay leakage rate, quarterly turnover, expected shortfall and post-cost allocation benefit. **Difficulty:** Medium. **Production feasibility:** Source verification high; first-public back archive explicitly BLOCKED.

**Purely illustrative 24-month ROI:** (assumed $110k gross annual value × (24−5)/12 active years × 80% adoption × 80% usable-capacity/net-execution factor − assumed $120k all-in 24-month build, operations and data cost) / $120k = **-7.1%** ($111.5k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Reserve-valuation data engineering and honest backtesting; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
