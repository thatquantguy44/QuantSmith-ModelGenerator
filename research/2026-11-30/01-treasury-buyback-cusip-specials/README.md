# Treasury Buyback Acceptance and CUSIP Repo Specialness
**QMG-20261130-01 | A — Securities finance | US off-the-run Treasury notes and bonds | priority 97/100 | proposed design**

## Research case and economic decision
**Problem:** Buyback acceptances retire deliverable supply, but aggregate repo indicators cannot identify which CUSIP becomes scarce. **Decision:** reserve CUSIP-specific borrow inventory before buyback settlement. **Hypothesis (unverified):** Do CUSIPs accepted in a buyback display at least 2 bp more subsequent repo specialness than maturity-matched unaccepted eligible CUSIPs, after announcement information is held fixed?

**Economic value:** Begin with aggregate event study; executable capacity needs approved CUSIP-level borrow and quotes. **Capacity/execution:** Issue liquidity, repo quote depth, fail fees and concentration limits may overwhelm a few bp.

**Research method:** Compare Maturity-matched prior-day GC-minus-special spread against matched difference-in-differences with announcement-time controls; extend to hierarchical event response plus constrained CVaR reservation only if the baseline loses in prospective replay. **Metrics:** Out-of-event incremental bp after borrow/fail charges; 95% shortfall; matched event count. **Difficulty:** High. **Production feasibility:** Research prototype high; live reservation blocked by rights and inventory.

**Purely illustrative 24-month ROI:** (assumed $180k gross annual value × (24−6)/12 active years × 75% adoption × 75% usable-capacity/net-execution factor − assumed $150k all-in 24-month build, operations and data cost) / $150k = **+1.2%** ($151.9k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Treasury supply-shock microstructure research; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
