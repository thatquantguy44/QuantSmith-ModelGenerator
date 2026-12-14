# PLAN — SFT Confirmation Unit and Quotation Semantics Validator
A — Securities finance | US and international SFT | ID 08
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed sft_confirmation_unit_validator features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: paired confirmation fields and versioned schema plus approved convention definitions; validate at receipt before booking.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline string/field equality; candidate typed units and dimensional normalization; advanced SMT equivalence plus evidence-assisted schema mapping. Compare same decision universe, costs and constraints. N_cash=N_face·p/u·(1−h); p=quoted price in units u per par; h=approved fractional haircut; r_bps=r_decimal×10^4; reject incompatible currencies/conventions; use Decimal.
## Controls
Stress normalization cannot override ambiguous legal terms. Fixture: 100 bp vs 1%; price per 100 vs per 1; haircut vs initial margin. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. medium/very high synthetic.
