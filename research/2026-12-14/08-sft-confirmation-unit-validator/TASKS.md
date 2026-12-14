# TASKS — SFT Confirmation Unit and Quotation Semantics Validator
A — Securities finance | US and international SFT | ID 08
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: paired confirmation fields and versioned schema plus approved convention definitions; validate at receipt before booking. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: 100 bp vs 1%; price per 100 vs per 1; haircut vs initial margin | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement string/field equality | REQ-02/AC-02; independent economics | Not started |
| T04 | Build typed units and dimensional normalization; ablate SMT equivalence plus evidence-assisted schema mapping | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: 100% seeded unit error detection; ≥25% lower false breaks | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate normalization cannot override ambiguous legal terms and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_sft_confirmation_unit_validator_asof, test_sft_confirmation_unit_validator_negative, test_sft_confirmation_unit_validator_baseline, test_sft_confirmation_unit_validator_gate. No tests run.
