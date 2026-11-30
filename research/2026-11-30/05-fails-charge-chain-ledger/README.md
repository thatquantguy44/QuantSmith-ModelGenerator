# Treasury Fail-Charge Pass-Through Chain Ledger
**QMG-20261130-05 | A — Securities finance | US Treasury delivery chains | priority 93/100 | proposed design**

## Research case and economic decision
**Problem:** A multi-leg fail can create both incoming and outgoing charges; unmatched dates and exemptions leak recoveries. **Decision:** reconcile assessed and recoverable fails charges across settlement legs. **Hypothesis (unverified):** Does a bitemporal leg ledger identify >=10% more valid recoverable charges than a weekly net-fails spreadsheet at <=1% false claim rate?

**Economic value:** USD recovery bounded by assessed valid charges, disputed charge cost and operational effort. **Capacity/execution:** TMPG recommendation is not a universal contract obligation; legal terms control.

**Research method:** Compare Weekly net fails by issue and counterparty against deterministic event-sourced leg matching with tolerance windows; extend to graph-based chain diagnosis and calibrated claim-review queue only if the baseline loses in prospective replay. **Metrics:** Validated recovery USD net of cost, false charge rate, unmatched legs, reviewer hours. **Difficulty:** Medium. **Production feasibility:** Synthetic event ledger readily buildable; financial validation permissioned.

**Purely illustrative 24-month ROI:** (assumed $145k gross annual value × (24−4)/12 active years × 80% adoption × 80% usable-capacity/net-execution factor − assumed $105k all-in 24-month build, operations and data cost) / $105k = **+47.3%** ($154.7k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Auditable cash-flow graph and controls; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
