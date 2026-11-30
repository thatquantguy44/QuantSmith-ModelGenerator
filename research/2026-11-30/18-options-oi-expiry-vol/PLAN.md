# PLAN — Option Expiry Open Interest and Intraday Hedge-Liquidity Limits
**QMG-20261130-18 | B — Domestic/global quant markets | US listed index options and index futures | priority 89/100 | proposed design**

## Architecture and data contract
`source/options-oi-expiry-vol -> raw_event -> asof_snapshot -> baseline/options-oi-expiry-vol -> candidate/options-oi-expiry-vol -> economics/options-oi-expiry-vol -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched US listed index options and index futures identifiers rather than silently dropping them.

**Temporal join:** Do not use same-day final OI before its publication; decide after open with as-of option surface. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Invert assumed dealer gamma sign and replay expiries; robust sizing must remain feasible.; implement Volume and realized-volatility fixed sizing; implement robust gamma-exposure envelope and risk cap; compare partially observed inventory filter with independent direction evidence only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed intraday option/futures quotes and order-book depth cannot be licensed at usable history. **Decision guardrail:** Respect previous-day OI timing, strike/expiry mapping, option multiplier, exchange halt and margin.
