# TASKS — US Hospital Reimbursement Exposure and Credit Margins
B — Domestic/global quant | US healthcare credit/equities | ID 19
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: CMS cost report publication, facility-to-issuer history, rule effective dates and releases, financials; freeze exposure prior to rule announcement. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: facility sold before effective date; duplicate hospital | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement consolidated payer mix and trailing margin | REQ-02/AC-02; independent economics | Not started |
| T04 | Build facility exposure panel and scenario regression; ablate hierarchical measurement-error panel with ownership changes | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% margin MAE improvement; ≥98% mapping precision | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate CMS annual reports lag, payment mix and case severity; actual rule tables unverified and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_hospital_reimbursement_exposure_asof, test_hospital_reimbursement_exposure_negative, test_hospital_reimbursement_exposure_baseline, test_hospital_reimbursement_exposure_gate. No tests run.
