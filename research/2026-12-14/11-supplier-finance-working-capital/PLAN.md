# PLAN — Supplier-Finance Adjusted Working-Capital Quality
B — Domestic/global quant | US equities and credit | ID 11
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed supplier_finance_working_capital features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: filings/accession, AP, COGS, disclosed obligations and classification, cash flows; first dissemination then next session.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline reported DPO and cash flow trend; candidate evidence-backed adjustment with logistic panel; advanced partial identification and survival model for financing unwind. Compare same decision universe, costs and constraints. AP*=AP−S where S=disclosed supplier-finance obligations included in AP; DPO*=365 AP*/COGS; classify unknown overlap as interval; USD units; COGS>0.
## Controls
Stress disclosure classification and accounting overlap; do not subtract unknown balances. Fixture: obligation outside AP; amended filing arrives later. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. medium/high public prototype.
