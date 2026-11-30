# Concurrent Locate Queue Fairness and Capacity Allocation
**QMG-20261130-03 | A — Securities finance | US equity stock-loan locates | priority 95/100 | proposed design**

## Research case and economic decision
**Problem:** First-come allocation can strand shares in expiring requests and create preventable failures or unfair access. **Decision:** allocate finite lendable shares among simultaneous eligible locate requests. **Hypothesis (unverified):** Does expiration-aware allocation cut expired capacity by >=15% without worsening the minimum borrower fill ratio by >2 pp versus timestamp FIFO?

**Economic value:** Capacity measured in shares and approved borrower limits; quote slippage and revoke costs deducted. **Capacity/execution:** No private lending quotes or client identities in public; all worked examples synthetic.

**Research method:** Compare Timestamp FIFO with hard capacity check against min-cost flow with calibrated conversion probabilities; extend to online constrained bandit with conservative off-policy evaluation only if the baseline loses in prospective replay. **Metrics:** Expired reserved shares, realized fill, fairness gaps, revoked-locate rate, processing latency. **Difficulty:** Medium. **Production feasibility:** Deterministic synthetic simulator feasible; production depends on internal authorized event logs.

**Purely illustrative 24-month ROI:** (assumed $145k gross annual value × (24−4)/12 active years × 80% adoption × 75% usable-capacity/net-execution factor − assumed $125k all-in 24-month build, operations and data cost) / $125k = **+16.0%** ($145.0k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Queue fairness and online allocation; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
