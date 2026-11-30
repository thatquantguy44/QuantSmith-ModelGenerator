# TASKS — Treasury Fail-Charge Pass-Through Chain Ledger
**QMG-20261130-05 | A — Securities finance | US Treasury delivery chains | priority 93/100 | proposed design**

- [ ] **T-05-01 / REQ-05-1:** Verify file-level tmpg, dealer schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-05-02 / REQ-05-1:** Make a synthetic US Treasury delivery chains fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-05-03 / REQ-05-2:** Implement Weekly net fails by issue and counterparty; done when deterministic replay yields unit-checked Validated recovery USD net of cost, false charge rate, unmatched legs, reviewer hours.
- [ ] **T-05-04 / REQ-05-2:** Implement deterministic event-sourced leg matching with tolerance windows and conservative abstention; done when limits enforce No double-counting of charges; contract/legal reviewer determines charge applicability and waiver.
- [ ] **T-05-05 / AC-05-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if incremental valid recovery <10% or unsupported claim rate >1% in blind sample.
- [ ] **T-05-06 / AC-05-2:** Inject: Introduce duplicate/cancelled legs, stale corrections and different day-count; assert no duplicate recoveries. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-05-07 / NFR-05-1:** Obtain entitlement and human decision on approved settlements, contract terms, dispute and charge ledger; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
