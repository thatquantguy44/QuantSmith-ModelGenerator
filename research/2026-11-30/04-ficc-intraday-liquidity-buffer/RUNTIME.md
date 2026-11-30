# RUNTIME — FICC Intraday Margin Cash Buffer under Settlement Shocks
**QMG-20261130-04 | A — Securities finance | US cleared Treasury and agency repo | priority 94/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.ficc_intraday_liquidity_buffer` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.ficc_intraday_liquidity_buffer` for scenario linear program using public methodology proxies; `qmg.eval.market` for Cost of carry, breach probability, missed deadlines, extreme shortfall USD; `qmg.review.gates` for abstention. Shared CLI contract would read `config/ficc-intraday-liquidity-buffer.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 04 --config config/ficc-intraday-liquidity-buffer.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible ficc history, `available_at` violation, Funding lead time, CCP notice rules, authorized credit lines and no negative available cash. and Replay missing/inverted notices and 3-sigma price gap; fails closed to larger buffer. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
