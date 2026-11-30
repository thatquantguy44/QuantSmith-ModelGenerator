# RUNTIME — Airline Jet-Fuel Exposure and Refinery-Supply Margin Risk
**QMG-20261130-20 | B — Domestic/global quant markets | US airlines, Gulf Coast jet fuel and energy equities | priority 87/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.airline_jetfuel_margin_risk` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.airline_jetfuel_margin_risk` for hand-audited disclosure plus jet-crude margin sensitivity; `qmg.eval.market` for Quarterly earnings-revision MAE, post-cost sector-neutral return, abstain share; `qmg.review.gates` for abstention. Shared CLI contract would read `config/airline-jetfuel-margin-risk.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 20 --config config/airline-jetfuel-margin-risk.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible eiajet history, `available_at` violation, Avoid invented current hedge book; if disclosure lacks numeric hedge ratio, abstain from security-specific signal. and Use updated 10-Q hedge schedule before its filing as sentinel; candidate must abstain when ratio absent. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
