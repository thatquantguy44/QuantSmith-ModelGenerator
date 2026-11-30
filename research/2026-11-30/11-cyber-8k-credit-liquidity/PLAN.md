# PLAN — Cyber Incident 8-K Amendments and Equity/Credit Liquidity
**QMG-20261130-11 | B — Domestic/global quant markets | US listed equities and corporate credit | priority 96/100 | proposed design**

## Architecture and data contract
`source/cyber-8k-credit-liquidity -> raw_event -> asof_snapshot -> baseline/cyber-8k-credit-liquidity -> candidate/cyber-8k-credit-liquidity -> economics/cyber-8k-credit-liquidity -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched US listed equities and corporate credit identifiers rather than silently dropping them.

**Temporal join:** SEC acceptance timestamp sets earliest available_at; decide next executable market window. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Pretend amendments are known at initial filing: any improvement flags leakage; exclude issuer from train when testing issuer.; implement Sector-matched average five-day reaction from original 8-K; implement structured filing-delta event study with issuer clustering; compare hierarchical text measurement plus constrained credit/equity allocation only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed bond and equity quotes, TRACE historical package cannot be licensed at usable history. **Decision guardrail:** Fit credit OAS and equity liquidity in separate unit-consistent models; only post-acceptance filings, risk/issuer and borrow limits.
