# Sponsored Repo Trade Submission and Settlement Queue Control
**QMG-20261130-08 | A — Securities finance | US FICC sponsored Treasury repo | priority 90/100 | proposed design**

## Research case and economic decision
**Problem:** Clearing access can be economically attractive but operational submission congestion can delay novation and settlement. **Decision:** queue eligible matched trades before clearing and funds settlement cutoffs. **Hypothesis (unverified):** Does deadline-aware submission sequencing reduce late novation by >=20% versus FIFO without increasing reject/rework rate?

**Economic value:** Capacity bounded by validated message throughput and cutoff; no assumed balance-sheet benefit absent approved values. **Capacity/execution:** Live FICC-specific times must be checked against current legal/operating documentation.

**Research method:** Compare FIFO submission with fixed buffer against deadline-aware earliest-due-date with rejection priority; extend to stochastic queue control calibrated to actual replay only if the baseline loses in prospective replay. **Metrics:** On-time novation rate, rework, throughput, processing cost and aged exceptions. **Difficulty:** Medium. **Production feasibility:** Synthetic queue simulator feasible; member telemetry permissioned.

**Purely illustrative 24-month ROI:** (assumed $145k gross annual value × (24−5)/12 active years × 80% adoption × 70% usable-capacity/net-execution factor − assumed $120k all-in 24-month build, operations and data cost) / $120k = **+7.1%** ($128.6k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Clearing operations and queueing research; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
