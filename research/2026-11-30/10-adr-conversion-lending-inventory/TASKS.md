# TASKS — ADR Conversion Latency and Lending Inventory Mobility
**QMG-20261130-10 | A — Securities finance | US ADRs and home-market underlying shares (Japan, UK examples) | priority 88/100 | proposed design**

- [ ] **T-10-01 / REQ-10-1:** Verify file-level adr, edgarapi schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-10-02 / REQ-10-1:** Make a synthetic US ADRs and home-market underlying shares (Japan, UK examples) fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-10-03 / REQ-10-2:** Implement Zero conversion; serve ADR borrows from existing ADR inventory; done when deterministic replay yields unit-checked Incremental executable fill pp, net fee USD, conversion miss, settlement fail rate.
- [ ] **T-10-04 / REQ-10-2:** Implement cost-and-time threshold with hard calendar filter and conservative abstention; done when limits enforce Depositary agreement, local holidays, FX settlement and custody ownership must all permit conversion.
- [ ] **T-10-05 / AC-10-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if fill improvement <4 pp or fails exceed existing ADR lending baseline.
- [ ] **T-10-06 / AC-10-2:** Inject: Inject reverse split ratio change and holiday mismatch; must reject stale ratio conversion. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-10-07 / NFR-10-1:** Obtain entitlement and human decision on approved inventory, depositary instruction, local custodian settlement evidence; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
