# TASKS — Proxy Agenda Uncertainty and Vote-Value Loan Recall
**QMG-20261130-02 | A — Securities finance | US listed equities and institutional beneficial owners | priority 96/100 | proposed design**

- [ ] **T-02-01 / REQ-02-1:** Verify file-level proxy, proxyguide, nyse schema, posting times, history and license; done when reproducible public sample manifest exists. **BLOCKED:** no data files downloaded in this batch.
- [ ] **T-02-02 / REQ-02-1:** Make a synthetic US listed equities and institutional beneficial owners fixture with revisions, missing files, cancelled events and inactive universe members; done when as-of joins discard future fields.
- [ ] **T-02-03 / REQ-02-2:** Implement Always recall for owner-designated agenda categories; done when deterministic replay yields unit-checked Material-vote coverage, foregone fee bp, late recall rate, mandate violations.
- [ ] **T-02-04 / REQ-02-2:** Implement Bayesian uncertainty bands with an abstain/escalate state and conservative abstention; done when limits enforce Owner mandate overrides; only the owner sets V; record-date and recall cutoffs are hard constraints.
- [ ] **T-02-05 / AC-02-1:** Hold out later events and compute cost/capacity-aware comparison; done only if Stop if coverage gain <5 pp or lost fees >10 bp in matched owner mandate segments.
- [ ] **T-02-06 / AC-02-2:** Inject: Withhold late-filed agendas in replay; synthetic record-date shift must remove apparent predictive power. Reviewer signs leakage, rights, false-positive and negative-result ledger.
- [ ] **T-02-07 / NFR-02-1:** Obtain entitlement and human decision on permissioned owner voting instructions, actual loan/recall histories; **BLOCKED** until explicitly authorized.

All tasks are unstarted proposals. Checkboxes represent no claimed implementation or testing.
