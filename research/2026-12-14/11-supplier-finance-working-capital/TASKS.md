# TASKS — Supplier-Finance Adjusted Working-Capital Quality
B — Domestic/global quant | US equities and credit | ID 11
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: filings/accession, AP, COGS, disclosed obligations and classification, cash flows; first dissemination then next session. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: obligation outside AP; amended filing arrives later | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement reported DPO and cash flow trend | REQ-02/AC-02; independent economics | Not started |
| T04 | Build evidence-backed adjustment with logistic panel; ablate partial identification and survival model for financing unwind | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% lower Brier; ≥98% extraction precision on adjudicated spans | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate disclosure classification and accounting overlap; do not subtract unknown balances and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_supplier_finance_working_capital_asof, test_supplier_finance_working_capital_negative, test_supplier_finance_working_capital_baseline, test_supplier_finance_working_capital_gate. No tests run.
