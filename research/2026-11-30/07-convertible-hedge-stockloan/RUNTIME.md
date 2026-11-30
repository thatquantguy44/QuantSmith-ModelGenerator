# RUNTIME — Convertible Delta-Hedge Rebalance Borrow Demand
**QMG-20261130-07 | A — Securities finance | US convertible issuers and listed common equity | priority 91/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.convertible_hedge_stockloan` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.convertible_hedge_stockloan` for convertible terms parser + transparent delta approximation; `qmg.eval.market` for Borrow demand rank NDCG@20, top-decile recall-adjusted margin, calibration; `qmg.review.gates` for abstention. Shared CLI contract would read `config/convertible-hedge-stockloan.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 07 --config config/convertible-hedge-stockloan.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible trace history, `available_at` violation, Issuance date and conversion adjustment effective dates; hedge sizing bounded by public issue outstanding. and Remove convertible term updates published after test decision; hold out issuers and restructurings. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
