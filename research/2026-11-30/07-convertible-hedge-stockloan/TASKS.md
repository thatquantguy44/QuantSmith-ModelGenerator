# TASKS — Convertible Delta-Hedge Rebalance Borrow Demand
**QMG-20261130-07 | A — Securities finance | US convertible issuers and listed common equity | priority 91/100 | proposed design**

- [ ] **T-07-01 / REQ-07-1:** Verify file-level trace, edgarapi, research_lending schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-07-02 / REQ-07-1:** Make a synthetic US convertible issuers and listed common equity fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-07-03 / REQ-07-2:** Implement Short interest plus new issue notional rank; done when deterministic replay yields unit-checked Borrow demand rank NDCG@20, top-decile recall-adjusted margin, calibration.
- [ ] **T-07-04 / REQ-07-2:** Implement convertible terms parser + transparent delta approximation and conservative abstention; done when limits enforce Issuance date and conversion adjustment effective dates; hedge sizing bounded by public issue outstanding.
- [ ] **T-07-05 / AC-07-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if NDCG lift <5% or realized net financing benefit <=0 in untouched issuers.
- [ ] **T-07-06 / AC-07-2:** Inject: Remove convertible term updates published after test decision; hold out issuers and restructurings. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-07-07 / NFR-07-1:** Obtain entitlement and human decision on approved borrow locates, observed hedge flow and inventory; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
