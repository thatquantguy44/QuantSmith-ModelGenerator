# TASKS — FICC Intraday Margin Cash Buffer under Settlement Shocks
**QMG-20261130-04 | A — Securities finance | US cleared Treasury and agency repo | priority 94/100 | proposed design**

- [ ] **T-04-01 / REQ-04-1:** Verify file-level ficc, ficcfaq schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-04-02 / REQ-04-1:** Make a synthetic US cleared Treasury and agency repo fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-04-03 / REQ-04-2:** Implement Fixed historical-peak buffer; done when deterministic replay yields unit-checked Cost of carry, breach probability, missed deadlines, extreme shortfall USD.
- [ ] **T-04-04 / REQ-04-2:** Implement scenario linear program using public methodology proxies and conservative abstention; done when limits enforce Funding lead time, CCP notice rules, authorized credit lines and no negative available cash.
- [ ] **T-04-05 / AC-04-1:** Hold out later events and compute cost/capacity-aware comparison; done only if No-go if >0.5% simulated payment lateness or cost saving <8% after stresses.
- [ ] **T-04-06 / AC-04-2:** Inject: Replay missing/inverted notices and 3-sigma price gap; fails closed to larger buffer. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-04-07 / NFR-04-1:** Obtain entitlement and human decision on approved clearing notices, positions, account cash and credit line terms; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
