# RUNTIME — Sponsored Repo Trade Submission and Settlement Queue Control
**QMG-20261130-08 | A — Securities finance | US FICC sponsored Treasury repo | priority 90/100 | proposed design**

**Proposed modules, absent:** `qmg.sources.sponsored_repo_submission_queues` for provider schema; `qmg.time.asof` for vintage join; `qmg.models.sponsored_repo_submission_queues` for deadline-aware earliest-due-date with rejection priority; `qmg.eval.market` for On-time novation rate, rework, throughput, processing cost and aged exceptions; `qmg.review.gates` for abstention. Shared CLI contract would read `config/sponsored-repo-submission-queues.yaml` with `as_of`, `decision_time`, `source_manifest`, `rights`, `universe`, `costs`, `limits`, `holdout_end`. Credentials and private data must be injected only in a secure environment.

**Future example, not runnable today:** `python -m qmg.research --idea 08 --config config/sponsored-repo-submission-queues.yaml --mode synthetic-shadow`

The actual repository contains no corresponding module or config. Required failure states include inaccessible sponsor history, `available_at` violation, Trade eligibility, sponsor/member workflow, authorization and cutoff/time-zone calendar hard-coded. and Simulate day-end outage and duplicate trade submission; ensure idempotent deduplication. Run outputs, APIs, dependency pins, CI and shadow telemetry are **BLOCKED** pending implementation.
