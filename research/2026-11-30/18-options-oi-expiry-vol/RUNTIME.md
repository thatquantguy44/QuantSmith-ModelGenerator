# RUNTIME — Option Expiry Open Interest and Intraday Hedge-Liquidity Limits
**QMG-20261130-18 | B — Domestic/global quant markets | US listed index options and index futures | priority 89/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.options_oi_expiry_vol` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.options_oi_expiry_vol` for robust gamma-exposure envelope and risk cap; `qmg.eval.market` for Hedge slippage bp, 99% shortfall, direction errors, opportunity cost; `qmg.review.gates` for abstention. Shared CLI contract would read `config/options-oi-expiry-vol.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 18 --config config/options-oi-expiry-vol.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible occ history, `available_at` violation, Respect previous-day OI timing, strike/expiry mapping, option multiplier, exchange halt and margin. and Invert assumed dealer gamma sign and replay expiries; robust sizing must remain feasible. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
