# RUNTIME — Malaysian Palm-Oil Stock Surprise and Soy-Oil Substitution Spread
**QMG-20261130-14 | B — Domestic/global quant markets | Malaysia palm oil, global soybean oil and edible-oil markets | priority 93/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.malaysia_palm_soy_spread` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.malaysia_palm_soy_spread` for inventory surprise with season and India-import controls; `qmg.eval.market` for 10-day spread MAE, net hedge P&L, sensitivity to import-policy events; `qmg.review.gates` for abstention. Shared CLI contract would read `config/malaysia-palm-soy-spread.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 14 --config config/malaysia-palm-soy-spread.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible palm history, `available_at` violation, Tradable contracts, currency and unit conversions, price-limit and margin constraints. and Backfill revised stock into earlier months and assert sentinel failure; exclude policy announcement overlap. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
