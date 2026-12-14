# TASKS — Mutual Fund Capital-Gain Distribution Tax Drag Nowcast
B — Domestic/global quant | US taxable fund allocation | ID 15
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: fund filings, announced estimates and dates, distribution outcomes, NAV, turnover; use only public announcements available before allocation. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: announcement after decision; zero distribution fund | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement prior-year distribution yield | REQ-02/AC-02; independent economics | Not started |
| T04 | Build hierarchical two-part distribution-size model; ablate interval forecast with flows and embedded gains uncertainty | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% lower MAE and calibrated 80% interval coverage; no leakage | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate holdings market value not tax basis; tax treatment varies and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_fund_capital_gain_distribution_asof, test_fund_capital_gain_distribution_negative, test_fund_capital_gain_distribution_baseline, test_fund_capital_gain_distribution_gate. No tests run.
