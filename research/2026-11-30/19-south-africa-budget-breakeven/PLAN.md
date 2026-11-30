# PLAN — South African Fiscal Surprise and Inflation-Linked Bond Breakevens
**QMG-20261130-19 | B — Domestic/global quant markets | South Africa nominal and inflation-linked sovereign bonds and ZAR | priority 88/100 | proposed design**

## Architecture and data contract
`source/south-africa-budget-breakeven -> raw_event -> asof_snapshot -> baseline/south-africa-budget-breakeven -> candidate/south-africa-budget-breakeven -> economics/south-africa-budget-breakeven -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched South Africa nominal and inflation-linked sovereign bonds and ZAR identifiers rather than silently dropping them.

**Temporal join:** Budget document posting time is event; do not use Excel revisions uploaded after initial speech as contemporaneous. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Swap budget final annex for initial release; exclude late appendix fields from as-of features.; implement Global-rate beta and prior inflation breakeven; implement matched-duration budget event study with liquidity controls; compare joint curve and ZAR latent fiscal/inflation decomposition only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed nominal/linker bid-ask and FX hedge rates cannot be licensed at usable history. **Decision guardrail:** Match duration and tax treatment; nominal/linker price quotes must both be executable; FX hedge if foreign investor.
