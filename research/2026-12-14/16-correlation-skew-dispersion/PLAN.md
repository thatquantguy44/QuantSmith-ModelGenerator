# PLAN — Index Dispersion Hedge under Correlation-Skew Asymmetry
B — Domestic/global quant | US equity index options | ID 16
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed correlation_skew_dispersion features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: index and constituent option bid/ask, weights, realized returns, strike/tenor, corporate actions; synchronized quotes before hedge.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline ATM correlation hedge with constant weights; candidate skew-slice correlation stress and constrained hedge; advanced PSD scenario covariance and robust vega allocation. Compare same decision universe, costs and constraints. ρ=(σ_I²−Σw_i²σ_i²)/(2Σ_{i<j}w_iw_jσ_iσ_j); implied vols annualized, weights fixed as-of; enforce feasible covariance PSD, vega and gamma limits; compare strike slices consistently.
## Controls
Stress index and component skew mismatch, quote depth, historical membership. Fixture: non-PSD correlation and missing component quote. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. high/medium.
