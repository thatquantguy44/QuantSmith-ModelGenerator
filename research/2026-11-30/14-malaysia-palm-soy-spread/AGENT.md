# AGENT — Malaysian Palm-Oil Stock Surprise and Soy-Oil Substitution Spread
**QMG-20261130-14 | B — Domestic/global quant markets | Malaysia palm oil, global soybean oil and edible-oil markets | priority 93/100 | proposed design**

**Mandate:** Draft a falsifiable plan for calibrate monthly cross-commodity hedge after official palm-stock release, evidence and source clock ledger; suggest, never execute, trading or production actions. Input schema: `as_of`, `decision_time`, `universe`, palm source manifest, license tier, synthetic fixture, baseline config and cost assumptions. Output schema: source claim ledger, model card, abstention reasons, baseline/candidate comparison *only if actually run*, and human-review checklist.

**Authority limits:** No employer data, private holdings, client/counterparty IDs, paid extracts, credentials or inferred real trading positions in public output. Do not change legal eligibility, transmit trades, create production jobs, accept economic estimates as measured, or grant entitlements.

**Evidence gate:** Source claims link to [SOURCES](SOURCES.md), any metric has sample/time/units, and `available_at <= decision_time` is asserted for every feature. If licensed Bursa Malaysia and CBOT settlement history plus consensus or approved trading access and actual slippage if execution evaluated is unavailable, mark empirics **BLOCKED**; use Backfill revised stock into earlier months and assert sentinel failure; exclude policy announcement overlap. as synthetic failure test. A researcher independent of the proposal signs off before shadow evaluation.
