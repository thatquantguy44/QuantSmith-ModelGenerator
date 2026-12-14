# TASKS — Coffee Crop-Year Revision and Calendar Carry
B — Domestic/global quant | Brazil/Vietnam/global coffee | ID 18
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: USDA report prior and current released vintages, crop year, export and inventory, futures quotes; December 16 release unavailable today; use actual release clock. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: unreleased report and revised crop-year mapping | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement seasonal spread and lagged inventories | REQ-02/AC-02; independent economics | Not started |
| T04 | Build release-event local projections; ablate state-space marketed supply with crop-year scenarios | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% lower holdout MAE; positive after-cost paper economics required for trading | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate Brazil/Vietnam grades differ, two reports/year limits effective n and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_coffee_crop_revision_carry_asof, test_coffee_crop_revision_carry_negative, test_coffee_crop_revision_carry_baseline, test_coffee_crop_revision_carry_gate. No tests run.
