# PLAN — Sponsored Repo Trade Submission and Settlement Queue Control
**QMG-20261130-08 | A — Securities finance | US FICC sponsored Treasury repo | priority 90/100 | proposed design**

## Architecture and data contract
`source/sponsored-repo-submission-queues -> raw_event -> asof_snapshot -> baseline/sponsored-repo-submission-queues -> candidate/sponsored-repo-submission-queues -> economics/sponsored-repo-submission-queues -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched US FICC sponsored Treasury repo identifiers rather than silently dropping them.

**Temporal join:** Timestamp eligible trade and queue status; schedule before applicable operating cutoff; no retrospectively inferred completion times. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Simulate day-end outage and duplicate trade submission; ensure idempotent deduplication.; implement FIFO submission with fixed buffer; implement deadline-aware earliest-due-date with rejection priority; compare stochastic queue control calibrated to actual replay only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed market execution and clearing times cannot be licensed at usable history. **Decision guardrail:** Trade eligibility, sponsor/member workflow, authorization and cutoff/time-zone calendar hard-coded.
