# RUNTIME — Concurrent Locate Queue Fairness and Capacity Allocation
**QMG-20261130-03 | A — Securities finance | US equity stock-loan locates | priority 95/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.locate_queue_fairness` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.locate_queue_fairness` for min-cost flow with calibrated conversion probabilities; `qmg.eval.market` for Expired reserved shares, realized fill, fairness gaps, revoked-locate rate, processing latency; `qmg.review.gates` for abstention. Shared CLI contract would read `config/locate-queue-fairness.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 03 --config config/locate-queue-fairness.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible regsho history, `available_at` violation, One share cannot satisfy two locates; legal priority, borrower caps, expiration, and audit order override objective. and Duplicate-inventory synthetic race and request-order randomization; assert zero over-allocation. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
