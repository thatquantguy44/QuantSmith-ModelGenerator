# AGENT — Option Expiry Open Interest and Intraday Hedge-Liquidity Limits
**QMG-20261130-18 | B — Domestic/global quant markets | US listed index options and index futures | priority 89/100 | proposed design**

**Mandate:** Draft a falsifiable plan for throttle intraday volatility hedge sizing around expiry, evidence and source clock ledger; suggest, never execute, trading or production actions. Input schema: `as_of`, `decision_time`, `universe`, occ source manifest, license tier, synthetic fixture, baseline config and cost assumptions. Output schema: source claim ledger, model card, abstention reasons, baseline/candidate comparison *only if actually run*, and human-review checklist.

**Authority limits:** No employer data, private holdings, client/counterparty IDs, paid extracts, credentials or inferred real trading positions in public output. Do not change legal eligibility, transmit trades, create production jobs, accept economic estimates as measured, or grant entitlements.

**Evidence gate:** Source claims link to [SOURCES](SOURCES.md), any metric has sample/time/units, and `available_at <= decision_time` is asserted for every feature. If licensed intraday option/futures quotes and order-book depth or approved hedging book and realized execution cost is unavailable, mark empirics **BLOCKED**; use Invert assumed dealer gamma sign and replay expiries; robust sizing must remain feasible. as synthetic failure test. A researcher independent of the proposal signs off before shadow evaluation.
