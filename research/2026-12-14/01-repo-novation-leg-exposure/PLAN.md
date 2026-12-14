# PLAN — Repo Novation Leg-Level Exposure Transition
A — Securities finance | US Treasury repo | ID 01
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed repo_novation_leg_exposure features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: leg_id, original counterparty, CCP acceptance, effective guarantee, collateral and rejection events; action before exposure report using received and effective clocks.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline trade-level cleared flag; candidate event-sourced leg guarantee state machine; advanced SMT verification of permissible transitions. Compare same decision universe, costs and constraints. E(t)=Σ_l max(V_l(t)-C_l(t),0)·1{g_l(t)=0}; l=leg, V/C=USD replacement value/collateral, g=approved guarantee effective flag. Cleared exposure reported separately; no double counting.
## Controls
Stress novation terms differ by product; unmatched acceptance cannot imply guarantee. Fixture: end leg accepted while start leg is not; late reversal. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. medium/high synthetic; live blocked.
