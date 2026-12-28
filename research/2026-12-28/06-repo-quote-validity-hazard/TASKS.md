# Repo firm-quote validity and execution timing

Q27-06 | A — Securities Finance | US Treasury repo RFQ

- [ ] T1 / REQ-Q27-06-02 — BLOCKED: obtain and document coverage/rights for Timestamped executable quotes where licensed; verify Aggregate repo rates are context only, not RFQ histories or executable offers. and clock At RFQ decision before quote expires; do not use eventual execution status as feature. DoD: source manifest and sample field lineage independently reviewed.
- [ ] T2 / AC-Q27-06-02 — BLOCKED: implement as-of adapter; test Selection of accepted quotes only, unobserved dealer responses and stale indicative quotes. DoD: future rows rejected and historical population preserved.
- [ ] T3 / REQ-Q27-06-01 — BLOCKED: implement Lowest displayed eligible rate at decision and synthetic golden outcomes for min_j E[C_j*I(fill)+(C_alt+penalty)*I(no fill)]; P(fill|age,size,tenor,market) via survival; C dollars for same notional/horizon, age measured from actual quote receipt; size <= firm quote size, current validity required. DoD: independently replicated baseline.
- [ ] T4 / REQ-Q27-06-03 — BLOCKED: implement Competing-risk quote expiration/rejection survival and negative fixture: Quote canceled before decision must be excluded even if price remains in screen cache. DoD: fail-closed test and typed output.
- [ ] T5 / AC-Q27-06-01 — BLOCKED: run untouched comparison; 5% lower all-in execution cost at fill noninferiority within 2 percentage points; no invalid quote selections. DoD: signed metrics report with intervals, capacity and costs.
- [ ] T6 / NFR-Q27-06-01 — BLOCKED: benchmark and shadow; High; internal logs and counterfactual support required. DoD: reviewed logs, rollback and explicit human approval.
No executable task has been completed; these are design tasks.
