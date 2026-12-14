# TASKS — Daylight Overdraft Cost Attribution for SFT Settlement
A — Securities finance | US Fedwire-linked settlement | ID 05
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: timestamped payment and securities settlement cash flows, collateralized capacity, approved tariff; compute after events, optimize before next queue cutoff. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: offsetting credits arrive before versus after debit | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement pro rata gross payment amount | REQ-02/AC-02; independent economics | Not started |
| T04 | Build time-ordered path reconstruction and marginal counterfactual; ablate sampled Shapley allocation with event feasible scenarios | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: reconcile total cost within 1%; ≥5% reduction in simulated controllable fee | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate actual intraday pricing policy and legal eligibility not established by historical page and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_daylight_credit_attribution_asof, test_daylight_credit_attribution_negative, test_daylight_credit_attribution_baseline, test_daylight_credit_attribution_gate. No tests run.
