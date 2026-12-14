# TASKS — Thai Tourism Forward Bookings and Baht Receipt Risk
B — Domestic/global quant | Thailand EM FX | ID 17
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: BOT booking/occupancy release, arrivals, receipts, FX and tourism season; first release timestamp, quarter ahead target. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: booking spike with cancellations and unavailable receipt vintage | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement seasonal arrivals and FX history | REQ-02/AC-02; independent economics | Not started |
| T04 | Build mixed-frequency distributed lag; ablate hierarchical regional booking state-space and quantile FX model | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% receipts RMSE reduction; FX Brier noninferior | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate bookings not realized stays; receipt data release vintages needed and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_thai_tourism_booking_fx_asof, test_thai_tourism_booking_fx_negative, test_thai_tourism_booking_fx_baseline, test_thai_tourism_booking_fx_gate. No tests run.
