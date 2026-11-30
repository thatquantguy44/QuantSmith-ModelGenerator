# TASKS — COFER Methodology Break and Global Currency Allocation Risk
**QMG-20261130-17 | B — Domestic/global quant markets | Global reserve currencies USD, EUR, JPY, GBP | priority 90/100 | proposed design**

- [ ] **T-17-01 / REQ-17-1:** Verify file-level cofer, coferfaq, research_cofer schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-17-02 / REQ-17-1:** Make a synthetic Global reserve currencies USD, EUR, JPY, GBP fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-17-03 / REQ-17-2:** Implement Static allocation and latest-vintage trend (tested only as intentionally unsafe comparator); done when deterministic replay yields unit-checked Vintage-replay leakage rate, quarterly turnover, expected shortfall and post-cost allocation benefit.
- [ ] **T-17-04 / REQ-17-2:** Implement reconstructed first-release COFER valuation-adjusted flow with abstention and conservative abstention; done when limits enforce Aggregate holdings only; country-specific transactions cannot be inferred; max allocation and turnover caps.
- [ ] **T-17-05 / AC-17-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if no historical first-release archive or after-cost risk reduction <=0; release-vintage integrity itself remains useful.
- [ ] **T-17-06 / AC-17-2:** Inject: Train on post-2025 backcast and test pre-methodology period; reject false foresight by construction. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-17-07 / NFR-17-1:** Obtain entitlement and human decision on approved strategic portfolio weights, limits and rebalance costs; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
