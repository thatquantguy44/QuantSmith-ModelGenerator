# PLAN — Convertible Delta-Hedge Rebalance Borrow Demand
**QMG-20261130-07 | A — Securities finance | US convertible issuers and listed common equity | priority 91/100 | proposed design**

## Architecture and data contract
`source/convertible-hedge-stockloan -> raw_event -> asof_snapshot -> baseline/convertible-hedge-stockloan -> candidate/convertible-hedge-stockloan -> economics/convertible-hedge-stockloan -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched US convertible issuers and listed common equity identifiers rather than silently dropping them.

**Temporal join:** Read dated indenture and as-of option inputs; decide after filing and before daily stock-loan pricing cutoff. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Remove convertible term updates published after test decision; hold out issuers and restructurings.; implement Short interest plus new issue notional rank; implement convertible terms parser + transparent delta approximation; compare joint latent demand state-space model with issuance and unwind hazard only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed convert terms, option surfaces, lendable inventory/fees cannot be licensed at usable history. **Decision guardrail:** Issuance date and conversion adjustment effective dates; hedge sizing bounded by public issue outstanding.
