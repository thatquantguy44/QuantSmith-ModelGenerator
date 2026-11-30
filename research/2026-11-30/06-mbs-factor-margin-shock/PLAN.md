# PLAN — Agency MBS Factor-Release Repo Coverage Shock
**QMG-20261130-06 | A — Securities finance | US Fannie Mae agency MBS pools | priority 92/100 | proposed design**

## Architecture and data contract
`source/mbs-factor-margin-shock -> raw_event -> asof_snapshot -> baseline/mbs-factor-margin-shock -> candidate/mbs-factor-margin-shock -> economics/mbs-factor-margin-shock -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched US Fannie Mae agency MBS pools identifiers rather than silently dropping them.

**Temporal join:** Receive MBS factor file, record file-level time; decide only after release and before repo margin call cutoff. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Replace first-release factors with revisions and ensure later corrections cannot improve historical decisions.; implement Prior-month factor with fixed prepayment rate; implement pool-level factor surprise model plus deterministic coverage calculator; compare hierarchical prepayment state model and robust liquidity buffer only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed pool price/quotes and prepayment factors cannot be licensed at usable history. **Decision guardrail:** Factor revision vintage and publication time; no price or agreement term after next-day decision.
