# PLAN — European LNG Terminal Bottlenecks and TTF Calendar Spreads
**QMG-20261130-12 | B — Domestic/global quant markets | EU LNG import terminals and European natural gas | priority 95/100 | proposed design**

## Architecture and data contract
`source/eu-lng-terminal-flow-spreads -> raw_event -> asof_snapshot -> baseline/eu-lng-terminal-flow-spreads -> candidate/eu-lng-terminal-flow-spreads -> economics/eu-lng-terminal-flow-spreads -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched EU LNG import terminals and European natural gas identifiers rather than silently dropping them.

**Temporal join:** Capture ENTSOG/IEA feed update and corrections; decision after publication, not flow observation timestamp. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Move flow release times one day earlier; leakage sentinel should raise estimated performance then fail audit.; implement Storage-only calendar spread regression; implement regional pipeline/LNG flow residual with storage controls; compare graph state-space supply routing plus robust hedge sizing only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed TTF futures, vessel AIS and weather ensemble cannot be licensed at usable history. **Decision guardrail:** No physical shipment inferred from delayed aggregate dashboard; trade only exchange-open tradable lots with margin limits.
