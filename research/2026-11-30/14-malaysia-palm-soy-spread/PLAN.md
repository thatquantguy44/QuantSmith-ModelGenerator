# PLAN — Malaysian Palm-Oil Stock Surprise and Soy-Oil Substitution Spread
**QMG-20261130-14 | B — Domestic/global quant markets | Malaysia palm oil, global soybean oil and edible-oil markets | priority 93/100 | proposed design**

## Architecture and data contract
`source/malaysia-palm-soy-spread -> raw_event -> asof_snapshot -> baseline/malaysia-palm-soy-spread -> candidate/malaysia-palm-soy-spread -> economics/malaysia-palm-soy-spread -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched Malaysia palm oil, global soybean oil and edible-oil markets identifiers rather than silently dropping them.

**Temporal join:** MPOB month-end observation released later; capture actual posting time; trade after both markets reopen. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Backfill revised stock into earlier months and assert sentinel failure; exclude policy announcement overlap.; implement Production-only release surprise; implement inventory surprise with season and India-import controls; compare sparse regime-switching substitution elasticity and constrained hedge only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed Bursa Malaysia and CBOT settlement history plus consensus cannot be licensed at usable history. **Decision guardrail:** Tradable contracts, currency and unit conversions, price-limit and margin constraints.
