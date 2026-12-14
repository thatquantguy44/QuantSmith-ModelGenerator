# TASKS — Index Dispersion Hedge under Correlation-Skew Asymmetry
B — Domestic/global quant | US equity index options | ID 16
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: index and constituent option bid/ask, weights, realized returns, strike/tenor, corporate actions; synchronized quotes before hedge. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: non-PSD correlation and missing component quote | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement ATM correlation hedge with constant weights | REQ-02/AC-02; independent economics | Not started |
| T04 | Build skew-slice correlation stress and constrained hedge; ablate PSD scenario covariance and robust vega allocation | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% lower 95% ES with carry within 5%; no arbitrage violations | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate index and component skew mismatch, quote depth, historical membership and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_correlation_skew_dispersion_asof, test_correlation_skew_dispersion_negative, test_correlation_skew_dispersion_baseline, test_correlation_skew_dispersion_gate. No tests run.
