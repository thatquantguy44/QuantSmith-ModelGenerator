# RUNTIME — European LNG Terminal Bottlenecks and TTF Calendar Spreads
**QMG-20261130-12 | B — Domestic/global quant markets | EU LNG import terminals and European natural gas | priority 95/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.eu_lng_terminal_flow_spreads` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.eu_lng_terminal_flow_spreads` for regional pipeline/LNG flow residual with storage controls; `qmg.eval.market` for Hedge CVaR, spread forecast MAE, post-fee hedge benefit, outage abstain rate; `qmg.review.gates` for abstention. Shared CLI contract would read `config/eu-lng-terminal-flow-spreads.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 12 --config config/eu-lng-terminal-flow-spreads.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible gas history, `available_at` violation, No physical shipment inferred from delayed aggregate dashboard; trade only exchange-open tradable lots with margin limits. and Move flow release times one day earlier; leakage sentinel should raise estimated performance then fail audit. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
