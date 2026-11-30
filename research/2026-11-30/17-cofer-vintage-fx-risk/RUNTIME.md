# RUNTIME — COFER Methodology Break and Global Currency Allocation Risk
**QMG-20261130-17 | B — Domestic/global quant markets | Global reserve currencies USD, EUR, JPY, GBP | priority 90/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.cofer_vintage_fx_risk` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.cofer_vintage_fx_risk` for reconstructed first-release COFER valuation-adjusted flow with abstention; `qmg.eval.market` for Vintage-replay leakage rate, quarterly turnover, expected shortfall and post-cost allocation benefit; `qmg.review.gates` for abstention. Shared CLI contract would read `config/cofer-vintage-fx-risk.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 17 --config config/cofer-vintage-fx-risk.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible cofer history, `available_at` violation, Aggregate holdings only; country-specific transactions cannot be inferred; max allocation and turnover caps. and Train on post-2025 backcast and test pre-methodology period; reject false foresight by construction. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
