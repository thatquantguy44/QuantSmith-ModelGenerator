# PLAN — ETF Collateral Look-Through Issuer Concentration
A — Securities finance | US and European noncash collateral | ID 03
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed etf_collateral_lookthrough features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: fund holding vintage and disclosure time, collateral lots, issuer mapping, approved limits; decide before acceptance; stale holdings remain intervals.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline direct instrument issuer classification; candidate sparse exposure matrix with missing-weight bounds; advanced robust linear program across uncertain holdings. Compare same decision universe, costs and constraints. X_j=Σ_i v_i w_ij; v=USD collateral value, w=issuer weight; enforce X_j≤L_j when agreement requires; uncertain weights in bounded simplex; report worst-case X_j.
## Controls
Stress fund holdings lag, derivatives and cash complicate look-through. Fixture: two ETFs share issuer; unknown residual all in capped issuer. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. medium/high for synthetic.
