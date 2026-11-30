# TASKS — Treasury Buyback Acceptance and CUSIP Repo Specialness
**QMG-20261130-01 | A — Securities finance | US off-the-run Treasury notes and bonds | priority 97/100 | proposed design**

- [ ] **T-01-01 / REQ-01-1:** Verify file-level buybacks, dealer schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-01-02 / REQ-01-1:** Make a synthetic US off-the-run Treasury notes and bonds fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-01-03 / REQ-01-2:** Implement Maturity-matched prior-day GC-minus-special spread; done when deterministic replay yields unit-checked Out-of-event incremental bp after borrow/fail charges; 95% shortfall; matched event count.
- [ ] **T-01-04 / REQ-01-2:** Implement matched difference-in-differences with announcement-time controls and conservative abstention; done when limits enforce Cash, authorized CUSIP and concentration ceilings; no inventory commitment without live quote and settlement confirmation.
- [ ] **T-01-05 / AC-01-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Falsify if matched lower confidence bound for incremental spread is <=0 bp or cost-inclusive gain is <=0 on holdout.
- [ ] **T-01-06 / AC-01-2:** Inject: Shift buyback acceptance dates +20 trading days and compare unaccepted CUSIPs; no positive placebo. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-01-07 / NFR-01-1:** Obtain entitlement and human decision on approved CUSIP positions, available borrow and funding limits; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
