# ROADMAP — Proxy Agenda Uncertainty and Vote-Value Loan Recall
**QMG-20261130-02 | A — Securities finance | US listed equities and institutional beneficial owners | priority 96/100 | proposed design**

1. **Gate 0, evidence:** Validate official proxy page to file-level provenance, rights and release clocks. Stop if history cannot be reconstructed.
2. **Gate 1, synthetic design:** Test mathematical units, Owner mandate overrides; only the owner sets V; record-date and recall cutoffs are hard constraints. and Withhold late-filed agendas in replay; synthetic record-date shift must remove apparent predictive power. with fabricated events only. No empirical claim.
3. **Gate 2, retrospective:** Freeze US listed equities and institutional beneficial owners event windows; compare Always recall for owner-designated agenda categories with Bayesian uncertainty bands with an abstain/escalate state. Stop: Stop if coverage gain <5 pp or lost fees >10 bp in matched owner mandate segments.
4. **Gate 3, paper/shadow:** Human review of execution and legal scope; monitor Material-vote coverage, foregone fee bp, late recall rate, mandate violations in shadow mode over a pre-registered holdout horizon.
5. **Gate 4, possible production:** Require separate change approval, entitlements, operational owner, monitoring and rollback plan; no automatic trading or deployment.

**Dependencies/blockers:** licensed proxy calendar and loan-fee histories; permissioned owner voting instructions, actual loan/recall histories; actual executable liquidity and distinct event sample sizes.
