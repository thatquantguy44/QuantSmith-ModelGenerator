# TASKS — Sponsored Repo Trade Submission and Settlement Queue Control
**QMG-20261130-08 | A — Securities finance | US FICC sponsored Treasury repo | priority 90/100 | proposed design**

- [ ] **T-08-01 / REQ-08-1:** Verify file-level sponsor, ficc schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-08-02 / REQ-08-1:** Make a synthetic US FICC sponsored Treasury repo fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-08-03 / REQ-08-2:** Implement FIFO submission with fixed buffer; done when deterministic replay yields unit-checked On-time novation rate, rework, throughput, processing cost and aged exceptions.
- [ ] **T-08-04 / REQ-08-2:** Implement deadline-aware earliest-due-date with rejection priority and conservative abstention; done when limits enforce Trade eligibility, sponsor/member workflow, authorization and cutoff/time-zone calendar hard-coded.
- [ ] **T-08-05 / AC-08-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if relative late novation drop <20% or rejects/rework increase.
- [ ] **T-08-06 / AC-08-2:** Inject: Simulate day-end outage and duplicate trade submission; ensure idempotent deduplication. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-08-07 / NFR-08-1:** Obtain entitlement and human decision on approved sponsor RTTM submission, reject and settlement logs; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
