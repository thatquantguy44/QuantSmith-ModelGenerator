# PLAN — Daylight Overdraft Cost Attribution for SFT Settlement
A — Securities finance | US Fedwire-linked settlement | ID 05
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed daylight_credit_attribution features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: timestamped payment and securities settlement cash flows, collateralized capacity, approved tariff; compute after events, optimize before next queue cutoff.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline pro rata gross payment amount; candidate time-ordered path reconstruction and marginal counterfactual; advanced sampled Shapley allocation with event feasible scenarios. Compare same decision universe, costs and constraints. C=∫ r(t)[-B(t)-H(t)]^+dt; B=USD cash balance, H=eligible collateralized/free credit amount, r=USD per USD-time; apply approved cap and fee function; ΔC_i=C(all)-C(without i) as diagnostic not additive.
## Controls
Stress actual intraday pricing policy and legal eligibility not established by historical page. Fixture: offsetting credits arrive before versus after debit. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. medium-high/high synthetic.
