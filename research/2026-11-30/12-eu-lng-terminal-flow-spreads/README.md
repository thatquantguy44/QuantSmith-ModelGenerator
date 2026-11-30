# European LNG Terminal Bottlenecks and TTF Calendar Spreads
**QMG-20261130-12 | B — Domestic/global quant markets | EU LNG import terminals and European natural gas | priority 95/100 | proposed design**

## Research case and economic decision
**Problem:** Physical LNG receipts can be delayed by terminal utilization and upstream routing even when storage levels look stable. **Decision:** hedge TTF front/next-month spread exposure to observable terminal flow congestion. **Hypothesis (unverified):** Do first-public terminal flow shortfalls predict next-week TTF calendar-spread changes beyond storage and weather baselines?

**Economic value:** Exchange depth, collateral and weather revisions determine capacity; physical data are not price quotes. **Capacity/execution:** Deduct TTF futures bid/ask, margin, roll and cross-border gas transmission limits.

**Research method:** Compare Storage-only calendar spread regression against regional pipeline/LNG flow residual with storage controls; extend to graph state-space supply routing plus robust hedge sizing only if the baseline loses in prospective replay. **Metrics:** Hedge CVaR, spread forecast MAE, post-fee hedge benefit, outage abstain rate. **Difficulty:** High. **Production feasibility:** Daily public research feasible; execution and commercial AIS optional.

**Purely illustrative 24-month ROI:** (assumed $175k gross annual value × (24−7)/12 active years × 75% adoption × 65% usable-capacity/net-execution factor − assumed $180k all-in 24-month build, operations and data cost) / $180k = **-32.9%** ($120.9k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Energy network and derivative transmission; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
