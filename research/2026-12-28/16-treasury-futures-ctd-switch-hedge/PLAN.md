# Treasury futures cheapest-to-deliver switch-aware DV01 hedge

Q27-16 | B — Domestic & Global Markets | US rates futures and bond portfolios

## Architecture and contract
Adapter treasury_futures_ctd_switch_hedge.ingest maps CME publishes conversion factors, Treasury security metadata; synchronized cash/futures execution quotes required. into timestamped records; separate licensed adapter for Executable bond/futures quotes, carry/financing curve and margin assumptions; permissioned Approved bond risk exposure and hedge limits stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: min_x sum_s p_s (DV01_port,s - x*DV01_ctd(s)/CF_ctd(s))^2 + lambda*c*abs(x-x0); x integer futures contracts with consistent par scaling; c cost, CF conversion factor, p scenario weights; CTD chosen by minimum delivery cost including carry; margin and position caps.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: At rebalance using then-published delivery basket and quotes; no ex-post delivered security.
Implement baseline Current CTD DV01 hedge first, then Scenario CTD selection and integer hedge sizing. Challenger Robust multi-key-rate hedge across delivery option regimes only after simple model survives holdout; otherwise stop. Domain-specific failure: Scenario shifts CTD to different duration; single-bond assumption must fail fixture.
Data acquisition, schema validation and real runtime remain BLOCKED.
