# RUNTIME — Australia Iron-Ore Export Revisions and AUD/Mining Equity Exposure
**QMG-20261130-16 | B — Domestic/global quant markets | Australia iron ore, AUD/USD and Australian listed miners | priority 91/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.australia_ironore_aud_equity` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.australia_ironore_aud_equity` for price/quantity decomposition in matched release windows; `qmg.eval.market` for Incremental OOS R2, hedged drawdown, cost-adjusted relative return; `qmg.review.gates` for abstention. Shared CLI contract would read `config/australia-ironore-aud-equity.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 16 --config config/australia-ironore-aud-equity.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible abs history, `available_at` violation, Unit and export-revision controls, FX and equity trading hours, market/sector neutrality for equity leg. and Replace first-published ABS quantities with revisions: performance lift must not survive production vintage audit. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
