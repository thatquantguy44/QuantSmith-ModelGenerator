# FICC Intraday Margin Cash Buffer under Settlement Shocks
**QMG-20261130-04 | A — Securities finance | US cleared Treasury and agency repo | priority 94/100 | proposed design**

## Research case and economic decision
**Problem:** End-of-day margin forecasts may miss correlated calls and payment deadlines during intraday volatility. **Decision:** size an intraday cash buffer and sequence funding actions for margin calls. **Hypothesis (unverified):** Can a cash-flow/clearing-call scenario buffer cut buffer cost >=8% versus a fixed peak buffer while preserving 99.5% on-time simulated payments?

**Economic value:** Cash/funding lines and loss-of-access tail scenarios constrain any apparent optimization. **Capacity/execution:** Official risk documents describe mechanism, not anyone's member-specific margin history.

**Research method:** Compare Fixed historical-peak buffer against scenario linear program using public methodology proxies; extend to distributionally robust chance-constrained receding-horizon control only if the baseline loses in prospective replay. **Metrics:** Cost of carry, breach probability, missed deadlines, extreme shortfall USD. **Difficulty:** High. **Production feasibility:** Public stress simulator feasible; member economics blocked.

**Purely illustrative 24-month ROI:** (assumed $200k gross annual value × (24−8)/12 active years × 70% adoption × 65% usable-capacity/net-execution factor − assumed $180k all-in 24-month build, operations and data cost) / $180k = **-32.6%** ($121.3k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** CCP liquidity engineering; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
