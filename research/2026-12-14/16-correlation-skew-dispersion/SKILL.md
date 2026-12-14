---
name: correlation-skew-dispersion
description: "Research procedure for Index Dispersion Hedge under Correlation-Skew Asymmetry"
---
# SKILL — Index Dispersion Hedge under Correlation-Skew Asymmetry
B — Domestic/global quant | US equity index options | ID 16
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Choose bounded dispersion hedge given correlation-skew and executable option costs.
1. Confirm hypothesis and authorized clock/fields: index and constituent option bid/ask, weights, realized returns, strike/tenor, corporate actions; synchronized quotes before hedge..
2. Register sources and units; build fixture non-PSD correlation and missing component quote.
3. Calculate ρ=(σ_I²−Σw_i²σ_i²)/(2Σ_{i<j}w_iw_jσ_iσ_j); implied vols annualized, weights fixed as-of; enforce feasible covariance PSD, vega and gamma limits; compare strike slices consistently.
4. Reproduce ATM correlation hedge with constant weights; implement skew-slice correlation stress and constrained hedge; ablate PSD scenario covariance and robust vega allocation.
5. Evaluate ≥10% lower 95% ES with carry within 5%; no arbitrage violations; stress index and component skew mismatch, quote depth, historical membership; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.
