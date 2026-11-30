# Malaysian Palm-Oil Stock Surprise and Soy-Oil Substitution Spread
**QMG-20261130-14 | B — Domestic/global quant markets | Malaysia palm oil, global soybean oil and edible-oil markets | priority 93/100 | proposed design**

## Research case and economic decision
**Problem:** Palm supply surprises can transmit to substitute edible-oil prices but effect depends on inventory and trade policy. **Decision:** calibrate monthly cross-commodity hedge after official palm-stock release. **Hypothesis (unverified):** Does first-public Malaysian closing-stock surprise forecast 10-day palm minus soybean-oil spread better than production-only surprise?

**Economic value:** Capacity constrained by palm futures depth, soy hedge cross-market hours and price limits. **Capacity/execution:** Normalize palm and soy contracts, then subtract cross-exchange spread, FX, margin and limit moves.

**Research method:** Compare Production-only release surprise against inventory surprise with season and India-import controls; extend to sparse regime-switching substitution elasticity and constrained hedge only if the baseline loses in prospective replay. **Metrics:** 10-day spread MAE, net hedge P&L, sensitivity to import-policy events. **Difficulty:** Medium. **Production feasibility:** Official monthly data feasible; cross-exchange futures licensed.

**Purely illustrative 24-month ROI:** (assumed $160k gross annual value × (24−5)/12 active years × 70% adoption × 70% usable-capacity/net-execution factor − assumed $145k all-in 24-month build, operations and data cost) / $145k = **-14.4%** ($124.1k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Substitution elasticity under policy shocks; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
