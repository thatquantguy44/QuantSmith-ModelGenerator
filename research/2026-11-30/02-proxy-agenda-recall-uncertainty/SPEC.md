# SPEC — Proxy Agenda Uncertainty and Vote-Value Loan Recall
**QMG-20261130-02 | A — Securities finance | US listed equities and institutional beneficial owners | priority 96/100 | proposed design**

## Hypothesis and outcome
Does an agenda-uncertainty rule raise the share of owner-designated material votes retained by at least 5 percentage points versus a calendar-only recall rule, at no more than 10 bp foregone fees? The unit of study and decision is US listed equities and institutional beneficial owners; the proposed action is to escalate potential recall before proxy record date when agenda arrives late. The null is no improvement over Always recall for owner-designated agenda categories.

## Mathematics (proposed, units must be checked)
$\max_{r_{ik}\in\{0,1\}}\sum_{ik}r_{ik}(p_{ik}V_{ik}-f_{ik}d_{ik}-c_{ik});\quad\sum_k r_{ik}N_{ik}\le H_i$

Variables: r=recall flag; p=agenda-materiality probability from information available before record date; V=owner-supplied vote value; f=loan-fee bp/day; d=days; c=recall cost; N=shares; H=recallable shares. Hard constraints: Owner mandate overrides; only the owner sets V; record-date and recall cutoffs are hard constraints. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-02-1:** Freeze first-public snapshots of SEC EDGAR filing search and proxy statements, SEC enhanced proxy voting disclosure final rule, NYSE corporate actions and record dates with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-02-2:** Evaluate the decision using Always recall for owner-designated agenda categories and then Bayesian uncertainty bands with an abstain/escalate state, with No inference of owner preference from public filings; monetary vote values are explicit hypothetical inputs.
- **NFR-02-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Owner mandate overrides; only the owner sets V; record-date and recall cutoffs are hard constraints.
- **AC-02-1:** Stop if coverage gain <5 pp or lost fees >10 bp in matched owner mandate segments.
- **AC-02-2:** Pre-register negative test: Withhold late-filed agendas in replay; synthetic record-date shift must remove apparent predictive power.

**Required data / decision clock:** Use record-date announcements and proxy documents only after EDGAR acceptance; decision precedes owner-specific recall cutoff. Commercial gap: licensed proxy calendar and loan-fee histories. Permissioned gap: permissioned owner voting instructions, actual loan/recall histories. **Main risk:** No inference of owner preference from public filings; monetary vote values are explicit hypothetical inputs.
