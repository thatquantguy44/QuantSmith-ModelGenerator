# PLAN — ADR Conversion Latency and Lending Inventory Mobility
**QMG-20261130-10 | A — Securities finance | US ADRs and home-market underlying shares (Japan, UK examples) | priority 88/100 | proposed design**

## Architecture and data contract
`source/adr-conversion-lending-inventory -> raw_event -> asof_snapshot -> baseline/adr-conversion-lending-inventory -> candidate/adr-conversion-lending-inventory -> economics/adr-conversion-lending-inventory -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched US ADRs and home-market underlying shares (Japan, UK examples) identifiers rather than silently dropping them.

**Temporal join:** Read effective dated ADR ratio and agreement before order; decision before local-market/depositary cutoff. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Inject reverse split ratio change and holiday mismatch; must reject stale ratio conversion.; implement Zero conversion; serve ADR borrows from existing ADR inventory; implement cost-and-time threshold with hard calendar filter; compare stochastic network flow with FX and custody failure scenarios only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed ADR/local prices, conversion quote and availability cannot be licensed at usable history. **Decision guardrail:** Depositary agreement, local holidays, FX settlement and custody ownership must all permit conversion.
