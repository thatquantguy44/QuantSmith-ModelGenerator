# Agency MBS Factor-Release Repo Coverage Shock
**QMG-20261130-06 | A — Securities finance | US Fannie Mae agency MBS pools | priority 92/100 | proposed design**

## Research case and economic decision
**Problem:** Monthly pool-factor updates change outstanding principal and secured financing coverage before operations can rebalance. **Decision:** precompute expected margin and principal-cash needs when factor files publish. **Hypothesis (unverified):** Does a first-release factor model lower next-day coverage shortfalls >=10% versus prior-month roll-forward with no larger cash buffer?

**Economic value:** Capacity limited by eligible pool cash flow and settlement windows, not an assumed tradable MBS alpha. **Capacity/execution:** Published factor is public; repo balances and eligible pool agreements are private.

**Research method:** Compare Prior-month factor with fixed prepayment rate against pool-level factor surprise model plus deterministic coverage calculator; extend to hierarchical prepayment state model and robust liquidity buffer only if the baseline loses in prospective replay. **Metrics:** Top-up forecast MAE USD, simulated shortfalls and excess cash, false alarms. **Difficulty:** Medium. **Production feasibility:** Public pool-factor fixture possible; actual top-up impacts blocked.

**Purely illustrative 24-month ROI:** (assumed $135k gross annual value × (24−5)/12 active years × 80% adoption × 80% usable-capacity/net-execution factor − assumed $115k all-in 24-month build, operations and data cost) / $115k = **+19.0%** ($136.8k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** MBS remittance operational research; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
