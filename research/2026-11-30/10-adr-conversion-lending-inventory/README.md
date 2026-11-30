# ADR Conversion Latency and Lending Inventory Mobility
**QMG-20261130-10 | A — Securities finance | US ADRs and home-market underlying shares (Japan, UK examples) | priority 88/100 | proposed design**

## Research case and economic decision
**Problem:** Quoted ADR and local-share supply is not immediately fungible: ratio, depositary fee, FX and local custody timing matter. **Decision:** decide whether ADR cancellation/deposit can release useful borrow inventory. **Hypothesis (unverified):** Can a time-safe conversion decision raise executable borrow fill by >=4 pp while keeping settlement fails <= baseline?

**Economic value:** Capacity is the lesser of available local shares and depositary throughput, net of FX and transfer. **Capacity/execution:** Filed ADR agreements show possible terms, not currently executable conversion capacity.

**Research method:** Compare Zero conversion; serve ADR borrows from existing ADR inventory against cost-and-time threshold with hard calendar filter; extend to stochastic network flow with FX and custody failure scenarios only if the baseline loses in prospective replay. **Metrics:** Incremental executable fill pp, net fee USD, conversion miss, settlement fail rate. **Difficulty:** High. **Production feasibility:** Public terms parser possible; actual capacity permissioned.

**Purely illustrative 24-month ROI:** (assumed $140k gross annual value × (24−7)/12 active years × 75% adoption × 70% usable-capacity/net-execution factor − assumed $135k all-in 24-month build, operations and data cost) / $135k = **-22.9%** ($104.1k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Cross-market inventory transfer research; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
