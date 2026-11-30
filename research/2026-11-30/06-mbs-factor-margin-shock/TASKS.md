# TASKS — Agency MBS Factor-Release Repo Coverage Shock
**QMG-20261130-06 | A — Securities finance | US Fannie Mae agency MBS pools | priority 92/100 | proposed design**

- [ ] **T-06-01 / REQ-06-1:** Verify file-level fannie, mbsguide schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-06-02 / REQ-06-1:** Make a synthetic US Fannie Mae agency MBS pools fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-06-03 / REQ-06-2:** Implement Prior-month factor with fixed prepayment rate; done when deterministic replay yields unit-checked Top-up forecast MAE USD, simulated shortfalls and excess cash, false alarms.
- [ ] **T-06-04 / REQ-06-2:** Implement pool-level factor surprise model plus deterministic coverage calculator and conservative abstention; done when limits enforce Factor revision vintage and publication time; no price or agreement term after next-day decision.
- [ ] **T-06-05 / AC-06-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if fewer than 10% simulated shortfalls prevented or buffer rises relative to baseline.
- [ ] **T-06-06 / AC-06-2:** Inject: Replace first-release factors with revisions and ensure later corrections cannot improve historical decisions. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-06-07 / NFR-06-1:** Obtain entitlement and human decision on approved repo outstanding balances, margins and top-up procedures; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
