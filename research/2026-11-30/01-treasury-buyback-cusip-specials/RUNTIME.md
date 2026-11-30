# RUNTIME — Treasury Buyback Acceptance and CUSIP Repo Specialness
**QMG-20261130-01 | A — Securities finance | US off-the-run Treasury notes and bonds | priority 97/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.treasury_buyback_cusip_specials` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.treasury_buyback_cusip_specials` for matched difference-in-differences with announcement-time controls; `qmg.eval.market` for Out-of-event incremental bp after borrow/fail charges; 95% shortfall; matched event count; `qmg.review.gates` for abstention. Shared CLI contract would read `config/treasury-buyback-cusip-specials.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 01 --config config/treasury-buyback-cusip-specials.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible buybacks history, `available_at` violation, Cash, authorized CUSIP and concentration ceilings; no inventory commitment without live quote and settlement confirmation. and Shift buyback acceptance dates +20 trading days and compare unaccepted CUSIPs; no positive placebo. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
