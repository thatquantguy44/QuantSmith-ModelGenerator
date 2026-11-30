# TASKS — Malaysian Palm-Oil Stock Surprise and Soy-Oil Substitution Spread
**QMG-20261130-14 | B — Domestic/global quant markets | Malaysia palm oil, global soybean oil and edible-oil markets | priority 93/100 | proposed design**

- [ ] **T-14-01 / REQ-14-1:** Verify file-level palm, pink schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-14-02 / REQ-14-1:** Make a synthetic Malaysia palm oil, global soybean oil and edible-oil markets fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-14-03 / REQ-14-2:** Implement Production-only release surprise; done when deterministic replay yields unit-checked 10-day spread MAE, net hedge P&L, sensitivity to import-policy events.
- [ ] **T-14-04 / REQ-14-2:** Implement inventory surprise with season and India-import controls and conservative abstention; done when limits enforce Tradable contracts, currency and unit conversions, price-limit and margin constraints.
- [ ] **T-14-05 / AC-14-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if incremental OOS spread R2 <=0 or realized benefit after spread/FX cost <=0.
- [ ] **T-14-06 / AC-14-2:** Inject: Backfill revised stock into earlier months and assert sentinel failure; exclude policy announcement overlap. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-14-07 / NFR-14-1:** Obtain entitlement and human decision on approved trading access and actual slippage if execution evaluated; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
