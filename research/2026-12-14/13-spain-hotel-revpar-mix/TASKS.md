# TASKS — Spain Hotel Occupancy–Room-Rate Mix Earnings Nowcast
B — Domestic/global quant | Spain and European hotel equities | ID 13
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: INE regional/category ADR, room occupancy/RevPAR, issuer location mix, financials; use vintage published monthly after release. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: zero occupancy, category reweighting with unchanged rates | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement national overnight stay growth | REQ-02/AC-02; independent economics | Not started |
| T04 | Build fixed-weight decomposition and distributed lag panel; ablate hierarchical region/category state-space with capacity changes | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% lower revenue MAE; reconcile reported RevPAR where comparable | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate bed occupancy not room occupancy; changing portfolio mix and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_spain_hotel_revpar_mix_asof, test_spain_hotel_revpar_mix_negative, test_spain_hotel_revpar_mix_baseline, test_spain_hotel_revpar_mix_gate. No tests run.
