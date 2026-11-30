# PLAN — FICC Intraday Margin Cash Buffer under Settlement Shocks
**QMG-20261130-04 | A — Securities finance | US cleared Treasury and agency repo | priority 94/100 | proposed design**

## Architecture and data contract
`source/ficc-intraday-liquidity-buffer -> raw_event -> asof_snapshot -> baseline/ficc-intraday-liquidity-buffer -> candidate/ficc-intraday-liquidity-buffer -> economics/ficc-intraday-liquidity-buffer -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched US cleared Treasury and agency repo identifiers rather than silently dropping them.

**Temporal join:** Only notices and price snapshots timestamped before funding decision; test 15-minute horizons by FICC calendar. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Replay missing/inverted notices and 3-sigma price gap; fails closed to larger buffer.; implement Fixed historical-peak buffer; implement scenario linear program using public methodology proxies; compare distributionally robust chance-constrained receding-horizon control only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed intraday rate/price and clearing methodology parameters cannot be licensed at usable history. **Decision guardrail:** Funding lead time, CCP notice rules, authorized credit lines and no negative available cash.
