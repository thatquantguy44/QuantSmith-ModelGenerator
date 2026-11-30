# TASKS — Japan Wage-Release Surprise and JGB Term Premium
**QMG-20261130-13 | B — Domestic/global quant markets | Japan wages, nominal JGBs and yen | priority 94/100 | proposed design**

- [ ] **T-13-01 / REQ-13-1:** Verify file-level wages, tankan, jgb schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-13-02 / REQ-13-1:** Make a synthetic Japan wages, nominal JGBs and yen fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-13-03 / REQ-13-2:** Implement Tankan-only JGB duration neutral; done when deterministic replay yields unit-checked OOS yield forecast bp, DV01-adjusted net return, drawdown, regime stability.
- [ ] **T-13-04 / REQ-13-2:** Implement local projections by wage surprise and inflation regime and conservative abstention; done when limits enforce All control series use pre-release snapshots; hedge FX if comparing USD returns; no same-second fill assumed.
- [ ] **T-13-05 / AC-13-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if out-of-sample beta intervals include zero across most maturities or post-fee gain <=0.
- [ ] **T-13-06 / AC-13-2:** Inject: Use revisions as fake initial wages and verify inflated result is excluded; placebo on prior trading day. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-13-07 / NFR-13-1:** Obtain entitlement and human decision on approved duration limits and execution history if implemented; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
