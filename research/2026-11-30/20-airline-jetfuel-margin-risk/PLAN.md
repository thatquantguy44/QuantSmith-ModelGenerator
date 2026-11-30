# PLAN — Airline Jet-Fuel Exposure and Refinery-Supply Margin Risk
**QMG-20261130-20 | B — Domestic/global quant markets | US airlines, Gulf Coast jet fuel and energy equities | priority 87/100 | proposed design**

## Architecture and data contract
`source/airline-jetfuel-margin-risk -> raw_event -> asof_snapshot -> baseline/airline-jetfuel-margin-risk -> candidate/airline-jetfuel-margin-risk -> economics/airline-jetfuel-margin-risk -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched US airlines, Gulf Coast jet fuel and energy equities identifiers rather than silently dropping them.

**Temporal join:** EIA market observation ≠ EIA publication; latest airline 10-K/10-Q acceptance before decision only. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Use updated 10-Q hedge schedule before its filing as sentinel; candidate must abstain when ratio absent.; implement Crude oil beta only; implement hand-audited disclosure plus jet-crude margin sensitivity; compare hierarchical earnings bridge and scenario-constrained pairs risk budget only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed airline pricing/earnings forecasts and energy-equity quotes cannot be licensed at usable history. **Decision guardrail:** Avoid invented current hedge book; if disclosure lacks numeric hedge ratio, abstain from security-specific signal.
