# TASKS — STRIPS Reconstitution and Coupon-Collateral Scarcity
**QMG-20261130-09 | A — Securities finance | US Treasury stripped principal/coupon securities | priority 89/100 | proposed design**

- [ ] **T-09-01 / REQ-09-1:** Verify file-level strip, stripsdata schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-09-02 / REQ-09-1:** Make a synthetic US Treasury stripped principal/coupon securities fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-09-03 / REQ-09-2:** Implement Do nothing; finance each strip independently; done when deterministic replay yields unit-checked Net bp on matched par, settlement failures, quote depth, worst-case funding shortfall.
- [ ] **T-09-04 / REQ-09-2:** Implement deterministic conversion cost and eligibility screen and conservative abstention; done when limits enforce All required legs and legal eligibility present; transformation and financing both settle before liability deadline.
- [ ] **T-09-05 / AC-09-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if verified executable improvement <3 bp or coverage breach occurs in stress.
- [ ] **T-09-06 / AC-09-2:** Inject: Remove one coupon leg; candidate must abstain rather than invent a reconstitution. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-09-07 / NFR-09-1:** Obtain entitlement and human decision on approved STRIPS positions, transformation rights, repo funding quotes; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
