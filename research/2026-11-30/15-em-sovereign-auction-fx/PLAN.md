# PLAN — Emerging-Market Sovereign Auction Tail and Currency Forward Stress
**QMG-20261130-15 | B — Domestic/global quant markets | South Africa and Indonesia local sovereign bonds and FX forwards | priority 92/100 | proposed design**

## Architecture and data contract
`source/em-sovereign-auction-fx -> raw_event -> asof_snapshot -> baseline/em-sovereign-auction-fx -> candidate/em-sovereign-auction-fx -> economics/em-sovereign-auction-fx -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched South Africa and Indonesia local sovereign bonds and FX forwards identifiers rather than silently dropping them.

**Temporal join:** Use official auction result published at local time; decision at next executable forward quote; Indonesian export controls published before release only. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Substitute final auction tail before official release; reject any benefit from pre-publication leakage.; implement Global USD plus local-rate beta; implement country-hierarchical auction-tail local projection; compare cross-country causal shock decomposition and risk-limited FX hedge only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed local auction histories, pre-auction yields, FX forwards and issuance calendar cannot be licensed at usable history. **Decision guardrail:** Pre-auction yield must exist and be timestamped; country capital controls and deliverable/NDF distinctions override trade plan.
