# PLAN — Sponsored Repo Contingent Guaranty Cost Allocation
A — Securities finance | US centrally cleared Treasury repo | ID 10
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed sponsor_guaranty_cost features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: sponsor agreement, member rules, positions, stress loss and approved resource costs; decision before pricing from then-current terms.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline flat basis-point surcharge; candidate marginal scenario expected loss; advanced cooperative-game allocation of nonlinear contingent liquidity cost. Compare same decision universe, costs and constraints. K_i=E[L(S)−L(S\i)]+λ[ES(L(S))−ES(L(S\i))]; S=portfolio, L=USD contractual sponsor loss; charge attribution separately reconcile total, only approved scope.
## Controls
Stress rare stress and rule interpretation; no assumed guarantee scope. Fixture: two offsetting trades and guarantee termination. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. high/medium.
