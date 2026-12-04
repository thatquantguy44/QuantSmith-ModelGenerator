# Settlement Cancel/Replace Race Replay
**QMG-20261204-09 · A — Securities finance · US securities financing settlement · 89/100 · DESIGN ONLY**

## Problem and decision
Late cancellation and replacement messages may arrive out of order, producing conflicting obligations or unnecessary exception handling. Quarantine unsafe state transitions before retrying instructions.

## Falsifiable H1
Versioned replay catches every seeded duplicate economic instruction and reduces erroneous retries by at least 25% versus latest-status logic.
H0: no incremental out-of-sample decision value versus feasible baseline.

## Mathematics
```text
s_(t+1)=delta(s_t,e_t,v_t); require v_t=current_version and unique event_id; terminal finality states cannot regress; retry only after acknowledged cancellation or independently confirmed status; one active economic instruction per intent.
``

## Data and clock
Grain: settlement intent × instruction version × event arrival order. Required: Intent ID, version, submitted/acknowledged/cancelled/settled messages, amount, timestamps, terminal flags. Validate at message receipt; use ingestion time for knowledge and authoritative sequence for state; late events replayed without retrospective decisions. Persist observed_at, published_at, available_at, ingest_at, immutable vintage, source, license, units and timezone; available_at <= decision_at. Missing timestamps block affected evaluation.

## Baseline / model / advanced
- Baseline: Latest message status plus manual retry.
- Candidate: Deterministic finite-state event replay and idempotency keys.
- Advanced: Property-based state-machine tests with bounded concurrency model checking.
- Evaluation: Duplicate economic instructions, false blocks, retry precision, p99 latency.
- Go/no-go: Zero duplicated economic obligations across seeded races; >=25% fewer false retries in adjudicated replay; p99 <=100ms prototype.
- Main risk: Venue-specific cancellation semantics; lost acknowledgments; terminal state ambiguity.
- Negative tests: Cancel-after-fill, duplicate ack, reordered replacement, split settlement, disconnected endpoint.

## Capacity, economics and publication
Illustrative scenario only (USD, not verified or expected return): 24-month total build/data/maintenance cost $95k; annual operating benefit after direct incremental execution costs $90k; launch delay 3 months; benefit accrued uniformly for 21 months = $157.5k. Net project ROI=(benefit−cost)/cost=+65.8%; half-benefit sensitivity -17.1%; zero benefit −100%. Lever: retry review labor avoided. 4,000 review cases/year × 0.3h × $100/hour = $120k annual ceiling; assume 75% savings = $90k/year. Do not sum overlapping benefits; risk-benefit estimates require independent causal/economic validation.
Difficulty: Medium. Production feasibility: Very high for offline fixtures. Publication potential: Distributed systems reliability in post-trade finance; novelty against papers unproven. Archive comparison: Prior settlement graph and partial delivery optimized financial scheduling; this validates cancel/replace message races and idempotency at individual instruction state.

## Source ladder
- [DTCC rules and procedures](https://www.dtcc.com/legal/rules-and-procedures) — Public reference for custody, settlement and clearing rule documents; not an authorization or participant-level event feed. (page checked 2026-12-04).
Licensed: Licensed messaging schemas and sandbox venue simulator. Permissioned: Approved historical settlement messages and reconciled final statuses. No raw data downloaded or redistribution rights established; official reference links do not imply sufficient granular data.

## Package navigation
[SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md)
