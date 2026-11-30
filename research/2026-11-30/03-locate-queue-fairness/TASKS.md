# TASKS — Concurrent Locate Queue Fairness and Capacity Allocation
**QMG-20261130-03 | A — Securities finance | US equity stock-loan locates | priority 95/100 | proposed design**

- [ ] **T-03-01 / REQ-03-1:** Verify file-level regsho, finra schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-03-02 / REQ-03-1:** Make a synthetic US equity stock-loan locates fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-03-03 / REQ-03-2:** Implement Timestamp FIFO with hard capacity check; done when deterministic replay yields unit-checked Expired reserved shares, realized fill, fairness gaps, revoked-locate rate, processing latency.
- [ ] **T-03-04 / REQ-03-2:** Implement min-cost flow with calibrated conversion probabilities and conservative abstention; done when limits enforce One share cannot satisfy two locates; legal priority, borrower caps, expiration, and audit order override objective.
- [ ] **T-03-05 / AC-03-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if expired capacity reduction <15%, a protected group loses >2 pp fill, or duplicate commitment >0.
- [ ] **T-03-06 / AC-03-2:** Inject: Duplicate-inventory synthetic race and request-order randomization; assert zero over-allocation. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-03-07 / NFR-03-1:** Obtain entitlement and human decision on approved timestamped locate, actual fill, revocation and inventory logs; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
