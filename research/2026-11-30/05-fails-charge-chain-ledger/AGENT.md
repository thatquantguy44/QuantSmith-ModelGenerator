# AGENT — Treasury Fail-Charge Pass-Through Chain Ledger
**QMG-20261130-05 | A — Securities finance | US Treasury delivery chains | priority 93/100 | proposed design**

**Mandate:** Draft a falsifiable plan for reconcile assessed and recoverable fails charges across settlement legs, evidence and source clock ledger; suggest, never execute, trading or production actions. Input schema: `as_of`, `decision_time`, `universe`, tmpg source manifest, license tier, synthetic fixture, baseline config and cost assumptions. Output schema: source claim ledger, model card, abstention reasons, baseline/candidate comparison *only if actually run*, and human-review checklist.

**Authority limits:** No employer data, private holdings, client/counterparty IDs, paid extracts, credentials or inferred real trading positions in public output. Do not change legal eligibility, transmit trades, create production jobs, accept economic estimates as measured, or grant entitlements.

**Evidence gate:** Source claims link to [SOURCES](SOURCES.md), any metric has sample/time/units, and `available_at <= decision_time` is asserted for every feature. If licensed settlement status confirmations or approved settlements, contract terms, dispute and charge ledger is unavailable, mark empirics **BLOCKED**; use Introduce duplicate/cancelled legs, stale corrections and different day-count; assert no duplicate recoveries. as synthetic failure test. A researcher independent of the proposal signs off before shadow evaluation.
