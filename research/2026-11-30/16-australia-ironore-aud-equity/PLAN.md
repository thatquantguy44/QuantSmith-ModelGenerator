# PLAN — Australia Iron-Ore Export Revisions and AUD/Mining Equity Exposure
**QMG-20261130-16 | B — Domestic/global quant markets | Australia iron ore, AUD/USD and Australian listed miners | priority 91/100 | proposed design**

## Architecture and data contract
`source/australia-ironore-aud-equity -> raw_event -> asof_snapshot -> baseline/australia-ironore-aud-equity -> candidate/australia-ironore-aud-equity -> economics/australia-ironore-aud-equity -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched Australia iron ore, AUD/USD and Australian listed miners identifiers rather than silently dropping them.

**Temporal join:** ABS observation month is not release day; react after ABS release and open quotes; freeze first-published trade table. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Replace first-published ABS quantities with revisions: performance lift must not survive production vintage audit.; implement Iron-ore price-only hedge; implement price/quantity decomposition in matched release windows; compare Bayesian multi-output cross-asset exposure model only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed ASX, AUD and iron-ore price/consensus forecasts cannot be licensed at usable history. **Decision guardrail:** Unit and export-revision controls, FX and equity trading hours, market/sector neutrality for equity leg.
