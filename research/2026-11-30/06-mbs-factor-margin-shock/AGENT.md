# AGENT — Agency MBS Factor-Release Repo Coverage Shock
**QMG-20261130-06 | A — Securities finance | US Fannie Mae agency MBS pools | priority 92/100 | proposed design**

**Mandate:** Draft a falsifiable plan for precompute expected margin and principal-cash needs when factor files publish, evidence and source clock ledger; suggest, never execute, trading or production actions. Input schema: `as_of`, `decision_time`, `universe`, fannie source manifest, license tier, synthetic fixture, baseline config and cost assumptions. Output schema: source claim ledger, model card, abstention reasons, baseline/candidate comparison *only if actually run*, and human-review checklist.

**Authority limits:** No employer data, private holdings, client/counterparty IDs, paid extracts, credentials or inferred real trading positions in public output. Do not change legal eligibility, transmit trades, create production jobs, accept economic estimates as measured, or grant entitlements.

**Evidence gate:** Source claims link to [SOURCES](SOURCES.md), any metric has sample/time/units, and `available_at <= decision_time` is asserted for every feature. If licensed pool price/quotes and prepayment factors or approved repo outstanding balances, margins and top-up procedures is unavailable, mark empirics **BLOCKED**; use Replace first-release factors with revisions and ensure later corrections cannot improve historical decisions. as synthetic failure test. A researcher independent of the proposal signs off before shadow evaluation.
