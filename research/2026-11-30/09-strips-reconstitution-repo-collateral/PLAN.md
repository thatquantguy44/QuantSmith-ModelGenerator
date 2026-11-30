# PLAN — STRIPS Reconstitution and Coupon-Collateral Scarcity
**QMG-20261130-09 | A — Securities finance | US Treasury stripped principal/coupon securities | priority 89/100 | proposed design**

## Architecture and data contract
`source/strips-reconstitution-repo-collateral -> raw_event -> asof_snapshot -> baseline/strips-reconstitution-repo-collateral -> candidate/strips-reconstitution-repo-collateral -> economics/strips-reconstitution-repo-collateral -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched US Treasury stripped principal/coupon securities identifiers rather than silently dropping them.

**Temporal join:** Monthly Treasury activity is aggregate and lagged; live decision uses current dated eligible lot and executable quoted prices. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Remove one coupon leg; candidate must abstain rather than invent a reconstitution.; implement Do nothing; finance each strip independently; implement deterministic conversion cost and eligibility screen; compare integer matching with time-window and stressed execution constraints only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed bid/ask quotes and collateral eligibility feeds cannot be licensed at usable history. **Decision guardrail:** All required legs and legal eligibility present; transformation and financing both settle before liability deadline.
