# AGENT — ADR Conversion Latency and Lending Inventory Mobility
**QMG-20261130-10 | A — Securities finance | US ADRs and home-market underlying shares (Japan, UK examples) | priority 88/100 | proposed design**

**Mandate:** Draft a falsifiable plan for decide whether ADR cancellation/deposit can release useful borrow inventory, evidence and source clock ledger; suggest, never execute, trading or production actions. Input schema: `as_of`, `decision_time`, `universe`, adr source manifest, license tier, synthetic fixture, baseline config and cost assumptions. Output schema: source claim ledger, model card, abstention reasons, baseline/candidate comparison *only if actually run*, and human-review checklist.

**Authority limits:** No employer data, private holdings, client/counterparty IDs, paid extracts, credentials or inferred real trading positions in public output. Do not change legal eligibility, transmit trades, create production jobs, accept economic estimates as measured, or grant entitlements.

**Evidence gate:** Source claims link to [SOURCES](SOURCES.md), any metric has sample/time/units, and `available_at <= decision_time` is asserted for every feature. If licensed ADR/local prices, conversion quote and availability or approved inventory, depositary instruction, local custodian settlement evidence is unavailable, mark empirics **BLOCKED**; use Inject reverse split ratio change and holiday mismatch; must reject stale ratio conversion. as synthetic failure test. A researcher independent of the proposal signs off before shadow evaluation.
