# PLAN — Proxy Agenda Uncertainty and Vote-Value Loan Recall
**QMG-20261130-02 | A — Securities finance | US listed equities and institutional beneficial owners | priority 96/100 | proposed design**

## Architecture and data contract
`source/proxy-agenda-recall-uncertainty -> raw_event -> asof_snapshot -> baseline/proxy-agenda-recall-uncertainty -> candidate/proxy-agenda-recall-uncertainty -> economics/proxy-agenda-recall-uncertainty -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched US listed equities and institutional beneficial owners identifiers rather than silently dropping them.

**Temporal join:** Use record-date announcements and proxy documents only after EDGAR acceptance; decision precedes owner-specific recall cutoff. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Withhold late-filed agendas in replay; synthetic record-date shift must remove apparent predictive power.; implement Always recall for owner-designated agenda categories; implement Bayesian uncertainty bands with an abstain/escalate state; compare robust partially observed stopping problem only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed proxy calendar and loan-fee histories cannot be licensed at usable history. **Decision guardrail:** Owner mandate overrides; only the owner sets V; record-date and recall cutoffs are hard constraints.
