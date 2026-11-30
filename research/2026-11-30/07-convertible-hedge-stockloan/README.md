# Convertible Delta-Hedge Rebalance Borrow Demand
**QMG-20261130-07 | A — Securities finance | US convertible issuers and listed common equity | priority 91/100 | proposed design**

## Research case and economic decision
**Problem:** Convertible hedge shares can change as delta or conversion terms change, with stock-loan demand distinct from CDS-basis hedges. **Decision:** forecast borrow demand after conversion-price and corporate-action changes. **Hypothesis (unverified):** Does contract-adjusted convertible delta exposure improve 5-day borrow-demand ranking >=5% NDCG over short-interest and issuance-size controls?

**Economic value:** Capacity bounded by listed share availability and borrow cost, with convertible hedge uncertainty. **Capacity/execution:** No inference that all hedgers borrow; synthetic exposure is an upper bound, not actual client behavior.

**Research method:** Compare Short interest plus new issue notional rank against convertible terms parser + transparent delta approximation; extend to joint latent demand state-space model with issuance and unwind hazard only if the baseline loses in prospective replay. **Metrics:** Borrow demand rank NDCG@20, top-decile recall-adjusted margin, calibration. **Difficulty:** High. **Production feasibility:** Public event rank possible; actual borrow outcome requires permission.

**Purely illustrative 24-month ROI:** (assumed $165k gross annual value × (24−7)/12 active years × 70% adoption × 70% usable-capacity/net-execution factor − assumed $145k all-in 24-month build, operations and data cost) / $145k = **-21.0%** ($114.5k effective benefit). Zero realized benefit yields −100%. These are invented scenario inputs, not measured performance, backtest, business case approval or employer economics.

**Publication value (proposal):** Financing and capital-structure microstructure; literature and novelty need a separate review.

### Read next
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [SOURCES](SOURCES.md) · [EVALS](EVALS.md) · [HANDOFF](HANDOFF.md). The other nine files contain task, workflow, agent, skill and runtime design. None is executable implementation.
