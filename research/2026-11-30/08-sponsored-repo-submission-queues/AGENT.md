# AGENT — Sponsored Repo Trade Submission and Settlement Queue Control
**QMG-20261130-08 | A — Securities finance | US FICC sponsored Treasury repo | priority 90/100 | proposed design**

**Mandate:** Draft a falsifiable plan for queue eligible matched trades before clearing and funds settlement cutoffs, evidence and source clock ledger; suggest, never execute, trading or production actions. Input schema: `as_of`, `decision_time`, `universe`, sponsor source manifest, license tier, synthetic fixture, baseline config and cost assumptions. Output schema: source claim ledger, model card, abstention reasons, baseline/candidate comparison *only if actually run*, and human-review checklist.

**Authority limits:** No employer data, private holdings, client/counterparty IDs, paid extracts, credentials or inferred real trading positions in public output. Do not change legal eligibility, transmit trades, create production jobs, accept economic estimates as measured, or grant entitlements.

**Evidence gate:** Source claims link to [SOURCES](SOURCES.md), any metric has sample/time/units, and `available_at <= decision_time` is asserted for every feature. If licensed market execution and clearing times or approved sponsor RTTM submission, reject and settlement logs is unavailable, mark empirics **BLOCKED**; use Simulate day-end outage and duplicate trade submission; ensure idempotent deduplication. as synthetic failure test. A researcher independent of the proposal signs off before shadow evaluation.
