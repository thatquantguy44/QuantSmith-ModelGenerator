# PLAN — Treasury Fail-Charge Pass-Through Chain Ledger
**QMG-20261130-05 | A — Securities finance | US Treasury delivery chains | priority 93/100 | proposed design**

## Architecture and data contract
`source/fails-charge-chain-ledger -> raw_event -> asof_snapshot -> baseline/fails-charge-chain-ledger -> candidate/fails-charge-chain-ledger -> economics/fails-charge-chain-ledger -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched US Treasury delivery chains identifiers rather than silently dropping them.

**Temporal join:** Capture fail identification, correction and charge statement timestamps separately; decisions after both ledger evidence and eligibility. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Introduce duplicate/cancelled legs, stale corrections and different day-count; assert no duplicate recoveries.; implement Weekly net fails by issue and counterparty; implement deterministic event-sourced leg matching with tolerance windows; compare graph-based chain diagnosis and calibrated claim-review queue only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed settlement status confirmations cannot be licensed at usable history. **Decision guardrail:** No double-counting of charges; contract/legal reviewer determines charge applicability and waiver.
