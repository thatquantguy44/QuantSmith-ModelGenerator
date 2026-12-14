# TASKS — Exclusive Securities-Lending Mandate Bid Valuation
A — Securities finance | US and European fund lending | ID 09
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: public fund reports, mandate terms, historical loan opportunity and revenue, guarantee/fees; bid clock prior to award. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: zero eligible demand; owner recall stress | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement trailing average revenue less flat buffer | REQ-02/AC-02; independent economics | Not started |
| T04 | Build hierarchical cash-flow simulation; ablate distributionally robust bid cap under demand and recall shocks | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% reduction in loss-making simulated awards; participation within 5pp | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate selection of won mandates and unknown competing bids and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_exclusive_lending_mandate_bid_asof, test_exclusive_lending_mandate_bid_negative, test_exclusive_lending_mandate_bid_baseline, test_exclusive_lending_mandate_bid_gate. No tests run.
