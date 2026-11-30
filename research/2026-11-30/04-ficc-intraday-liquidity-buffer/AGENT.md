# AGENT — FICC Intraday Margin Cash Buffer under Settlement Shocks
**QMG-20261130-04 | A — Securities finance | US cleared Treasury and agency repo | priority 94/100 | proposed design**

**Mandate:** Draft a falsifiable plan for size an intraday cash buffer and sequence funding actions for margin calls, evidence and source clock ledger; suggest, never execute, trading or production actions. Input schema: `as_of`, `decision_time`, `universe`, ficc source manifest, license tier, synthetic fixture, baseline config and cost assumptions. Output schema: source claim ledger, model card, abstention reasons, baseline/candidate comparison *only if actually run*, and human-review checklist.

**Authority limits:** No employer data, private holdings, client/counterparty IDs, paid extracts, credentials or inferred real trading positions in public output. Do not change legal eligibility, transmit trades, create production jobs, accept economic estimates as measured, or grant entitlements.

**Evidence gate:** Source claims link to [SOURCES](SOURCES.md), any metric has sample/time/units, and `available_at <= decision_time` is asserted for every feature. If licensed intraday rate/price and clearing methodology parameters or approved clearing notices, positions, account cash and credit line terms is unavailable, mark empirics **BLOCKED**; use Replay missing/inverted notices and 3-sigma price gap; fails closed to larger buffer. as synthetic failure test. A researcher independent of the proposal signs off before shadow evaluation.
