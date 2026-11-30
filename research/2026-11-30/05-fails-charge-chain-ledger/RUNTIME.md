# RUNTIME — Treasury Fail-Charge Pass-Through Chain Ledger
**QMG-20261130-05 | A — Securities finance | US Treasury delivery chains | priority 93/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.fails_charge_chain_ledger` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.fails_charge_chain_ledger` for deterministic event-sourced leg matching with tolerance windows; `qmg.eval.market` for Validated recovery USD net of cost, false charge rate, unmatched legs, reviewer hours; `qmg.review.gates` for abstention. Shared CLI contract would read `config/fails-charge-chain-ledger.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 05 --config config/fails-charge-chain-ledger.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible tmpg history, `available_at` violation, No double-counting of charges; contract/legal reviewer determines charge applicability and waiver. and Introduce duplicate/cancelled legs, stale corrections and different day-count; assert no duplicate recoveries. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
