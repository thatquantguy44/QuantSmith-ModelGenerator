# TASKS — When-Issued Treasury Forward-Start Repo Allocation Risk
A — Securities finance | US Treasury primary market | ID 04
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: auction announcement and result release, own bid/allocation, forward repo quote, issue-day inventory; decision strictly before result. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: zero award and failed replacement quote | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement fixed fraction of requested auction size | REQ-02/AC-02; independent economics | Not started |
| T04 | Build empirical quantile allocation with asymmetric losses; ablate distributionally robust stochastic programming | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% cost reduction; fill rate noninferiority within 2pp | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate public auction results do not reveal own awards; endogenous bids and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_when_issued_forward_repo_asof, test_when_issued_forward_repo_negative, test_when_issued_forward_repo_baseline, test_when_issued_forward_repo_gate. No tests run.
