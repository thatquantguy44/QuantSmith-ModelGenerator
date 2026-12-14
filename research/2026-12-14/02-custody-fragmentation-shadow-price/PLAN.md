# PLAN — Custody Account Inventory Fragmentation Shadow Price
A — Securities finance | US and EU custody | ID 02
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed custody_fragmentation_shadow_price features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: account/security balance, permitted transfer path, cutoff, settlement confirmation and obligation; as-of before daily transfer window.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline aggregate security FIFO with reactive transfer; candidate time-expanded min-cost flow; advanced robust multi-period flow with uncertain settlement duration. Compare same decision universe, costs and constraints. min Σ_ab k_ab x_ab + Σ_b p_b u_b; x=shares moved, u=unmet shares, k/p=USD per share; balances plus inflows−outflows≥0, transfers only approved and settled by cutoff.
## Controls
Stress account segregation and collateral rights cannot be inferred. Fixture: same CUSIP in segregated account; late transfer. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. medium-high/high synthetic.
