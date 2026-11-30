# PLAN — Treasury Buyback Acceptance and CUSIP Repo Specialness
**QMG-20261130-01 | A — Securities finance | US off-the-run Treasury notes and bonds | priority 97/100 | proposed design**

## Architecture and data contract
`source/treasury-buyback-cusip-specials -> raw_event -> asof_snapshot -> baseline/treasury-buyback-cusip-specials -> candidate/treasury-buyback-cusip-specials -> economics/treasury-buyback-cusip-specials -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched US off-the-run Treasury notes and bonds identifiers rather than silently dropping them.

**Temporal join:** Buyback acceptance publication timestamp; decide only after that release and before next executable repo quote. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Shift buyback acceptance dates +20 trading days and compare unaccepted CUSIPs; no positive placebo.; implement Maturity-matched prior-day GC-minus-special spread; implement matched difference-in-differences with announcement-time controls; compare hierarchical event response plus constrained CVaR reservation only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed issue-level repo quotes and issue float cannot be licensed at usable history. **Decision guardrail:** Cash, authorized CUSIP and concentration ceilings; no inventory commitment without live quote and settlement confirmation.
