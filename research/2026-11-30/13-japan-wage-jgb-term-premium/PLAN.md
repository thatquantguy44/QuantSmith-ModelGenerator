# PLAN — Japan Wage-Release Surprise and JGB Term Premium
**QMG-20261130-13 | B — Domestic/global quant markets | Japan wages, nominal JGBs and yen | priority 94/100 | proposed design**

## Architecture and data contract
`source/japan-wage-jgb-term-premium -> raw_event -> asof_snapshot -> baseline/japan-wage-jgb-term-premium -> candidate/japan-wage-jgb-term-premium -> economics/japan-wage-jgb-term-premium -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched Japan wages, nominal JGBs and yen identifiers rather than silently dropping them.

**Temporal join:** Japan release timestamp (JST) followed by first available JGB quote; first reported wage vintage only. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Use revisions as fake initial wages and verify inflated result is excluded; placebo on prior trading day.; implement Tankan-only JGB duration neutral; implement local projections by wage surprise and inflation regime; compare Bayesian yield-curve decomposition with cross-asset controls only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed JGB futures/yield ticks and pre-release economist forecasts cannot be licensed at usable history. **Decision guardrail:** All control series use pre-release snapshots; hedge FX if comparing USD returns; no same-second fill assumed.
