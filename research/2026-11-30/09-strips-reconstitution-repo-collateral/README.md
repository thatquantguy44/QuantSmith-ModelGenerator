# STRIPS Reconstitution and Coupon-Collateral Scarcity
**QMG-20261130-09 | A — Securities finance | US Treasury stripped principal/coupon securities | priority 89/100 | proposed design**

## Research case and economic decision
**Problem:** Separate strip legs can tie up cash and transfer capacity even when reconstitution would restore a financeable note or bond. **Decision:** evaluate reconstitution as a collateral availability option. **Hypothesis (unverified):** Does cost-aware strip reconstitution improve collateral-covered funding value >=3 bp versus holding the strip basket, after all fees and settlement latency?

**Economic value:** Often limited by matched leg availability and bid/ask; cap gains by executable par. **Capacity/execution:** Public monthly STRIPS totals do not identify who holds legs or prove transformation capacity.

**Research method:** Compare Do nothing; finance each strip independently against deterministic conversion cost and eligibility screen; extend to integer matching with time-window and stressed execution constraints only if the baseline loses in prospective replay. **Metrics:** Net bp on matched par, settlement failures, quote depth, worst-case funding shortfall. **Difficulty:** High. **Production feasibility:** Aggregate public feasibility; live transformation rights blocked.

**Purely illustrative 24-month ROI:** (assumed $165k gross annual value × (24−8)/12 active years × 70% adoption × 65% usable-capacity/net-execution factor − assumed $145k all-in 24-month build, operations and data cost) / $145k = **-31.0%** ($100.1k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Treasury strip/whole financing option; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
