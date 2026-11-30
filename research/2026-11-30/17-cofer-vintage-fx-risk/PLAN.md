# PLAN — COFER Methodology Break and Global Currency Allocation Risk
**QMG-20261130-17 | B — Domestic/global quant markets | Global reserve currencies USD, EUR, JPY, GBP | priority 90/100 | proposed design**

## Architecture and data contract
`source/cofer-vintage-fx-risk -> raw_event -> asof_snapshot -> baseline/cofer-vintage-fx-risk -> candidate/cofer-vintage-fx-risk -> economics/cofer-vintage-fx-risk -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched Global reserve currencies USD, EUR, JPY, GBP identifiers rather than silently dropping them.

**Temporal join:** Decision after IMF quarter release, not quarter end; store pre/post-methodology series separately and explicit available_at. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Train on post-2025 backcast and test pre-methodology period; reject false foresight by construction.; implement Static allocation and latest-vintage trend (tested only as intentionally unsafe comparator); implement reconstructed first-release COFER valuation-adjusted flow with abstention; compare hierarchical macro regime model, monitored for methodological break only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed FX returns and forward points for implementable hedges cannot be licensed at usable history. **Decision guardrail:** Aggregate holdings only; country-specific transactions cannot be inferred; max allocation and turnover caps.
