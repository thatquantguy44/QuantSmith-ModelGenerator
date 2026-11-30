# RUNTIME — ADR Conversion Latency and Lending Inventory Mobility
**QMG-20261130-10 | A — Securities finance | US ADRs and home-market underlying shares (Japan, UK examples) | priority 88/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.adr_conversion_lending_inventory` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.adr_conversion_lending_inventory` for cost-and-time threshold with hard calendar filter; `qmg.eval.market` for Incremental executable fill pp, net fee USD, conversion miss, settlement fail rate; `qmg.review.gates` for abstention. Shared CLI contract would read `config/adr-conversion-lending-inventory.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 10 --config config/adr-conversion-lending-inventory.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible adr history, `available_at` violation, Depositary agreement, local holidays, FX settlement and custody ownership must all permit conversion. and Inject reverse split ratio change and holiday mismatch; must reject stale ratio conversion. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
