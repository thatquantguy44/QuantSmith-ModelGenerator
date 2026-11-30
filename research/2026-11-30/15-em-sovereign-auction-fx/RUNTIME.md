# RUNTIME — Emerging-Market Sovereign Auction Tail and Currency Forward Stress
**QMG-20261130-15 | B — Domestic/global quant markets | South Africa and Indonesia local sovereign bonds and FX forwards | priority 92/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.em_sovereign_auction_fx` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.em_sovereign_auction_fx` for country-hierarchical auction-tail local projection; `qmg.eval.market` for Forward basis forecast, net hedge P&L, drawdown and country heterogeneity; `qmg.review.gates` for abstention. Shared CLI contract would read `config/em-sovereign-auction-fx.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 15 --config config/em-sovereign-auction-fx.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible satreas history, `available_at` violation, Pre-auction yield must exist and be timestamped; country capital controls and deliverable/NDF distinctions override trade plan. and Substitute final auction tail before official release; reject any benefit from pre-publication leakage. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
