# README — Index Dispersion Hedge under Correlation-Skew Asymmetry
B — Domestic/global quant | US equity index options | ID 16
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**16 · Index Dispersion Hedge under Correlation-Skew Asymmetry** (B — Domestic/global quant; US equity index options; priority 92/100)

Problem: ATM implied correlation can understate asymmetric downside co-movement and dispersion hedge risk. Decision/value: Choose bounded dispersion hedge given correlation-skew and executable option costs. H1: Skew-aware hedge reduces heldout downside hedge ES 10% at equal carry budget.

Formulation: ρ=(σ_I²−Σw_i²σ_i²)/(2Σ_{i<j}w_iw_jσ_iσ_j); implied vols annualized, weights fixed as-of; enforce feasible covariance PSD, vega and gamma limits; compare strike slices consistently.

Data/time: index and constituent option bid/ask, weights, realized returns, strike/tenor, corporate actions; synchronized quotes before hedge. Baseline: ATM correlation hedge with constant weights. Candidate: skew-slice correlation stress and constrained hedge. Advanced: PSD scenario covariance and robust vega allocation. Gate: ≥10% lower 95% ES with carry within 5%; no arbitrage violations. Risk: index and component skew mismatch, quote depth, historical membership. Difficulty/feasibility: high/medium. Publication direction: Asymmetric correlation hedge and dispersion implementation. Novelty: Not volatility surface repair or covariance break controller: cross-sectional option-implied downside correlation.

Hypothetical 24-month total project expenditure $165k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 8 months. Driver: $30m hypothetical risk capital × 30 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-27.3%; at half benefit -63.6%; at zero benefit −100%; annual break-even $123.8k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Cboe implied correlation](https://www.cboe.com/us/indices/implied). Licensed: licensed full historical options chains, constituent weights and depth. Permissioned: approved paper hedge costs and risk limits. Tools (proposed): numpy,scipy,cvxpy.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
