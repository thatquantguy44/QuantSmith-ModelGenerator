# RUNTIME — Japan Wage-Release Surprise and JGB Term Premium
**QMG-20261130-13 | B — Domestic/global quant markets | Japan wages, nominal JGBs and yen | priority 94/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.japan_wage_jgb_term_premium` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.japan_wage_jgb_term_premium` for local projections by wage surprise and inflation regime; `qmg.eval.market` for OOS yield forecast bp, DV01-adjusted net return, drawdown, regime stability; `qmg.review.gates` for abstention. Shared CLI contract would read `config/japan-wage-jgb-term-premium.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 13 --config config/japan-wage-jgb-term-premium.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible wages history, `available_at` violation, All control series use pre-release snapshots; hedge FX if comparing USD returns; no same-second fill assumed. and Use revisions as fake initial wages and verify inflated result is excluded; placebo on prior trading day. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
