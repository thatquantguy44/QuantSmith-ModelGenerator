# AGENT — Australia Iron-Ore Export Revisions and AUD/Mining Equity Exposure
**QMG-20261130-16 | B — Domestic/global quant markets | Australia iron ore, AUD/USD and Australian listed miners | priority 91/100 | proposed design**

**Mandate:** Draft a falsifiable plan for shift cross-asset hedge when physical exports revise, evidence and source clock ledger; suggest, never execute, trading or production actions. Input schema: `as_of`, `decision_time`, `universe`, abs source manifest, license tier, synthetic fixture, baseline config and cost assumptions. Output schema: source claim ledger, model card, abstention reasons, baseline/candidate comparison *only if actually run*, and human-review checklist.

**Authority limits:** No employer data, private holdings, client/counterparty IDs, paid extracts, credentials or inferred real trading positions in public output. Do not change legal eligibility, transmit trades, create production jobs, accept economic estimates as measured, or grant entitlements.

**Evidence gate:** Source claims link to [SOURCES](SOURCES.md), any metric has sample/time/units, and `available_at <= decision_time` is asserted for every feature. If licensed ASX, AUD and iron-ore price/consensus forecasts or approved benchmark exposures and trading costs is unavailable, mark empirics **BLOCKED**; use Replace first-published ABS quantities with revisions: performance lift must not survive production vintage audit. as synthetic failure test. A researcher independent of the proposal signs off before shadow evaluation.
