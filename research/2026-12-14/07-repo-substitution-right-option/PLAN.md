# PLAN — Repo Collateral Substitution Right Option Premium
A — Securities finance | US and European repo | ID 07
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed repo_substitution_right_option features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: agreement right and notice period, eligible collateral state, forward carry, substitution fee and observed quotes; freeze initial information before trade.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline same rate for optional and nonoptional deals; candidate scenario option value with constrained exercise; advanced least-squares Monte Carlo and robust eligibility scenarios. Compare same decision universe, costs and constraints. O=E[C_hold−min_a C_a] with no-action available (same scenario and feasible action set); USD cost difference discounted across allowable times; substitute only if coverage, eligibility and consent satisfied.
## Controls
Stress counterfactual quotes sparse; rights may be conditional or costly. Fixture: no eligible replacement and prohibited substitution. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. high/medium.
