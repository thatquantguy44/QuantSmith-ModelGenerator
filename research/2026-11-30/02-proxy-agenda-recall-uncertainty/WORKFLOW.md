# WORKFLOW — Proxy Agenda Uncertainty and Vote-Value Loan Recall
**QMG-20261130-02 | A — Securities finance | US listed equities and institutional beneficial owners | priority 96/100 | proposed design**

1. **Data:** Check proxy provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Does an agenda-uncertainty rule raise the share of owner-designated material votes retained by at least 5 percentage points versus a calendar-only recall rule, at no more than 10 bp foregone fees? Outcome and decision are measured after Use record-date announcements and proxy documents only after EDGAR acceptance; decision precedes owner-specific recall cutoff.
3. **Baseline:** Replay Always recall for owner-designated agenda categories using only as-of fields and constraints: Owner mandate overrides; only the owner sets V; record-date and recall cutoffs are hard constraints.
4. **Candidate:** Try Bayesian uncertainty bands with an abstain/escalate state; use robust partially observed stopping problem only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if coverage gain <5 pp or lost fees >10 bp in matched owner mandate segments.) and negative test (Withhold late-filed agendas in replay; synthetic record-date shift must remove apparent predictive power.).
6. **Review:** Independent finance and data-rights review examines No inference of owner preference from public filings; monetary vote values are explicit hypothetical inputs. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.
