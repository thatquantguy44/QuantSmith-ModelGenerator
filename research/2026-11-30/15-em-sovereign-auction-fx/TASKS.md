# TASKS — Emerging-Market Sovereign Auction Tail and Currency Forward Stress
**QMG-20261130-15 | B — Domestic/global quant markets | South Africa and Indonesia local sovereign bonds and FX forwards | priority 92/100 | proposed design**

- [ ] **T-15-01 / REQ-15-1:** Verify file-level satreas, indoauction schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-15-02 / REQ-15-1:** Make a synthetic South Africa and Indonesia local sovereign bonds and FX forwards fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-15-03 / REQ-15-2:** Implement Global USD plus local-rate beta; done when deterministic replay yields unit-checked Forward basis forecast, net hedge P&L, drawdown and country heterogeneity.
- [ ] **T-15-04 / REQ-15-2:** Implement country-hierarchical auction-tail local projection and conservative abstention; done when limits enforce Pre-auction yield must exist and be timestamped; country capital controls and deliverable/NDF distinctions override trade plan.
- [ ] **T-15-05 / AC-15-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if effect fails in both countries or post-cost hedging does not improve expected shortfall.
- [ ] **T-15-06 / AC-15-2:** Inject: Substitute final auction tail before official release; reject any benefit from pre-publication leakage. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-15-07 / NFR-15-1:** Obtain entitlement and human decision on approved country risk limits and hedge trades; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
