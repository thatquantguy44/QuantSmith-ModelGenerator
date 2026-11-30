# AGENT — Convertible Delta-Hedge Rebalance Borrow Demand
**QMG-20261130-07 | A — Securities finance | US convertible issuers and listed common equity | priority 91/100 | proposed design**

**Mandate:** Draft a falsifiable plan for forecast borrow demand after conversion-price and corporate-action changes, evidence and source clock ledger; suggest, never execute, trading or production actions. Input schema: `as_of`, `decision_time`, `universe`, trace source manifest, license tier, synthetic fixture, baseline config and cost assumptions. Output schema: source claim ledger, model card, abstention reasons, baseline/candidate comparison *only if actually run*, and human-review checklist.

**Authority limits:** No employer data, private holdings, client/counterparty IDs, paid extracts, credentials or inferred real trading positions in public output. Do not change legal eligibility, transmit trades, create production jobs, accept economic estimates as measured, or grant entitlements.

**Evidence gate:** Source claims link to [SOURCES](SOURCES.md), any metric has sample/time/units, and `available_at <= decision_time` is asserted for every feature. If licensed convert terms, option surfaces, lendable inventory/fees or approved borrow locates, observed hedge flow and inventory is unavailable, mark empirics **BLOCKED**; use Remove convertible term updates published after test decision; hold out issuers and restructurings. as synthetic failure test. A researcher independent of the proposal signs off before shadow evaluation.
