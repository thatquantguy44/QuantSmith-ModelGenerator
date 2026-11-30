# TASKS — Australia Iron-Ore Export Revisions and AUD/Mining Equity Exposure
**QMG-20261130-16 | B — Domestic/global quant markets | Australia iron ore, AUD/USD and Australian listed miners | priority 91/100 | proposed design**

- [ ] **T-16-01 / REQ-16-1:** Verify file-level abs, pink schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-16-02 / REQ-16-1:** Make a synthetic Australia iron ore, AUD/USD and Australian listed miners fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-16-03 / REQ-16-2:** Implement Iron-ore price-only hedge; done when deterministic replay yields unit-checked Incremental OOS R2, hedged drawdown, cost-adjusted relative return.
- [ ] **T-16-04 / REQ-16-2:** Implement price/quantity decomposition in matched release windows and conservative abstention; done when limits enforce Unit and export-revision controls, FX and equity trading hours, market/sector neutrality for equity leg.
- [ ] **T-16-05 / AC-16-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if quantity coefficient CI spans zero or no hedging improvement across three release-year splits.
- [ ] **T-16-06 / AC-16-2:** Inject: Replace first-published ABS quantities with revisions: performance lift must not survive production vintage audit. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-16-07 / NFR-16-1:** Obtain entitlement and human decision on approved benchmark exposures and trading costs; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
