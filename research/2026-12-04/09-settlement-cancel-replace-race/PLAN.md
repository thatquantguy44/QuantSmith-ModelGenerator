# PLAN — Settlement Cancel/Replace Race Replay
Design only. Market: US securities financing settlement.

**Pipeline:** Capture Intent ID, version, submitted/acknowledged/cancelled/settled messages, amount, timestamps, terminal flags; normalize to settlement intent × instruction version × event arrival order; apply clock policy: Validate at message receipt; use ingestion time for knowledge and authoritative sequence for state; late events replayed without retrospective decisions. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Latest message status plus manual retry before Deterministic finite-state event replay and idempotency keys. Keep feature construction and available opportunity sets identical; advanced alternative Property-based state-machine tests with bounded concurrency model checking only after baseline comparison. Decision output: Quarantine unsafe state transitions before retrying instructions.

**Implementation interfaces:** `adapters/settlement_cancel_replace_race.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Venue-specific cancellation semantics; lost acknowledgments; terminal state ambiguity. Require negative fixtures: Cancel-after-fill, duplicate ack, reordered replacement, split settlement, disconnected endpoint. Holdout metric Duplicate economic instructions, false blocks, retry precision, p99 latency; gate Zero duplicated economic obligations across seeded races; >=25% fewer false retries in adjudicated replay; p99 <=100ms prototype. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** 4,000 review cases/year × 0.3h × $100/hour = $120k annual ceiling; assume 75% savings = $90k/year. Independent economic signoff required. Very high for offline fixtures.
