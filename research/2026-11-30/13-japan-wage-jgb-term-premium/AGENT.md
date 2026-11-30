# AGENT — Japan Wage-Release Surprise and JGB Term Premium
**QMG-20261130-13 | B — Domestic/global quant markets | Japan wages, nominal JGBs and yen | priority 94/100 | proposed design**

**Mandate:** Draft a falsifiable plan for adjust Japanese duration risk on dated wage releases, evidence and source clock ledger; suggest, never execute, trading or production actions. Input schema: `as_of`, `decision_time`, `universe`, wages source manifest, license tier, synthetic fixture, baseline config and cost assumptions. Output schema: source claim ledger, model card, abstention reasons, baseline/candidate comparison *only if actually run*, and human-review checklist.

**Authority limits:** No employer data, private holdings, client/counterparty IDs, paid extracts, credentials or inferred real trading positions in public output. Do not change legal eligibility, transmit trades, create production jobs, accept economic estimates as measured, or grant entitlements.

**Evidence gate:** Source claims link to [SOURCES](SOURCES.md), any metric has sample/time/units, and `available_at <= decision_time` is asserted for every feature. If licensed JGB futures/yield ticks and pre-release economist forecasts or approved duration limits and execution history if implemented is unavailable, mark empirics **BLOCKED**; use Use revisions as fake initial wages and verify inflated result is excluded; placebo on prior trading day. as synthetic failure test. A researcher independent of the proposal signs off before shadow evaluation.
