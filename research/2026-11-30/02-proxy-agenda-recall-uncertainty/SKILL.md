# Research skill — Proxy Agenda Uncertainty and Vote-Value Loan Recall
**QMG-20261130-02 | A — Securities finance | US listed equities and institutional beneficial owners | priority 96/100 | proposed design**

1. State the market decision (escalate potential recall before proxy record date when agenda arrives late) and freeze hypothesis: Does an agenda-uncertainty rule raise the share of owner-designated material votes retained by at least 5 percentage points versus a calendar-only recall rule, at no more than 10 bp foregone fees?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic US listed equities and institutional beneficial owners cases including Withhold late-filed agendas in replay; synthetic record-date shift must remove apparent predictive power. Validate constraints: Owner mandate overrides; only the owner sets V; record-date and recall cutoffs are hard constraints.
4. Fit Always recall for owner-designated agenda categories on training vintages. Hold out later events and compare Bayesian uncertainty bands with an abstain/escalate state; consider robust partially observed stopping problem only on demonstrable need.
5. Deduct No inference of owner preference from public filings; monetary vote values are explicit hypothetical inputs. Apply falsification: Stop if coverage gain <5 pp or lost fees >10 bp in matched owner mandate segments.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other US listed equities and institutional beneficial owners events only after revalidation of clocks and rights.
