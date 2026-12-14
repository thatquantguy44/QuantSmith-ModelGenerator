# TASKS — Fixed-Term Securities Loan Break-Fee Pricing
A — Securities finance | US and UK equity lending | ID 06
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: signed term, break schedule, quote date, fee and return completion histories; estimate only from contracts available at quote. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: nonbreakable term and zero-break-fee contract | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement fixed-term premium using historical mean life | REQ-02/AC-02; independent economics | Not started |
| T04 | Build competing-risk survival with contract payoff; ablate joint fee and termination hazard with real-option valuation | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% lower net contribution MAE; calibrated termination Brier | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate termination right, recall and borrower behavior endogenous and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_term_loan_break_fee_asof, test_term_loan_break_fee_negative, test_term_loan_break_fee_baseline, test_term_loan_break_fee_gate. No tests run.
