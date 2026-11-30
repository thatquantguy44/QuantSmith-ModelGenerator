# Option Expiry Open Interest and Intraday Hedge-Liquidity Limits
**QMG-20261130-18 | B — Domestic/global quant markets | US listed index options and index futures | priority 89/100 | proposed design**

## Research case and economic decision
**Problem:** Published option open interest does not identify dealer net gamma; naive exposure proxies can invert hedging direction. **Decision:** throttle intraday volatility hedge sizing around expiry. **Hypothesis (unverified):** Does an uncertainty-bounded OI exposure envelope reduce intraday hedge slippage >=5% over volume-only rules without assuming dealer position sign?

**Economic value:** Index future depth and option liquidity decay sharply near expiry; size caps necessary. **Capacity/execution:** Use executable index future bid/ask and options surface with conservative inventory direction.

**Research method:** Compare Volume and realized-volatility fixed sizing against robust gamma-exposure envelope and risk cap; extend to partially observed inventory filter with independent direction evidence only if the baseline loses in prospective replay. **Metrics:** Hedge slippage bp, 99% shortfall, direction errors, opportunity cost. **Difficulty:** High. **Production feasibility:** Public OI risk envelope possible; execution quotes licensed.

**Purely illustrative 24-month ROI:** (assumed $160k gross annual value × (24−7)/12 active years × 70% adoption × 65% usable-capacity/net-execution factor − assumed $185k all-in 24-month build, operations and data cost) / $185k = **-44.3%** ($103.1k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Identifiability of public OI and hedging flows; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
