# AGENT — European LNG Terminal Bottlenecks and TTF Calendar Spreads
**QMG-20261130-12 | B — Domestic/global quant markets | EU LNG import terminals and European natural gas | priority 95/100 | proposed design**

**Mandate:** Draft a falsifiable plan for hedge TTF front/next-month spread exposure to observable terminal flow congestion, evidence and source clock ledger; suggest, never execute, trading or production actions. Input schema: `as_of`, `decision_time`, `universe`, gas source manifest, license tier, synthetic fixture, baseline config and cost assumptions. Output schema: source claim ledger, model card, abstention reasons, baseline/candidate comparison *only if actually run*, and human-review checklist.

**Authority limits:** No employer data, private holdings, client/counterparty IDs, paid extracts, credentials or inferred real trading positions in public output. Do not change legal eligibility, transmit trades, create production jobs, accept economic estimates as measured, or grant entitlements.

**Evidence gate:** Source claims link to [SOURCES](SOURCES.md), any metric has sample/time/units, and `available_at <= decision_time` is asserted for every feature. If licensed TTF futures, vessel AIS and weather ensemble or approved portfolio exposure and execution costs if used for hedging is unavailable, mark empirics **BLOCKED**; use Move flow release times one day earlier; leakage sentinel should raise estimated performance then fail audit. as synthetic failure test. A researcher independent of the proposal signs off before shadow evaluation.
