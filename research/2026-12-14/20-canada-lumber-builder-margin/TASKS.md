# TASKS — Canadian Lumber Producer Price Pass-Through to US Builders
B — Domestic/global quant | Canada/US equities and lumber | ID 20
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: StatCan monthly IPPI vintages, US builder filings/contract inputs, FX and lumber quotes; decision after release and before earnings. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: index base change and CAD conversion orientation | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement spot lumber price change and prior margin | REQ-02/AC-02; independent economics | Not started |
| T04 | Build distributed lag with firm exposure; ablate partial identification of contract pass-through and regime change | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% margin MAE improvement with holdout issuer coverage≥70% | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate index broad product mix, tariffs and contract timing confound causality and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_canada_lumber_builder_margin_asof, test_canada_lumber_builder_margin_negative, test_canada_lumber_builder_margin_baseline, test_canada_lumber_builder_margin_gate. No tests run.
