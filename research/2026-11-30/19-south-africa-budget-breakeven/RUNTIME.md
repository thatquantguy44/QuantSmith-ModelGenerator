# RUNTIME — South African Fiscal Surprise and Inflation-Linked Bond Breakevens
**QMG-20261130-19 | B — Domestic/global quant markets | South Africa nominal and inflation-linked sovereign bonds and ZAR | priority 88/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.south_africa_budget_breakeven` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.south_africa_budget_breakeven` for matched-duration budget event study with liquidity controls; `qmg.eval.market` for Matched-duration breakeven bp error, liquidity-adjusted net hedge, drawdown; `qmg.review.gates` for abstention. Shared CLI contract would read `config/south-africa-budget-breakeven.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 19 --config config/south-africa-budget-breakeven.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible sabudget history, `available_at` violation, Match duration and tax treatment; nominal/linker price quotes must both be executable; FX hedge if foreign investor. and Swap budget final annex for initial release; exclude late appendix fields from as-of features. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
