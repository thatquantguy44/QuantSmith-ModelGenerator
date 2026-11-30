# SPEC — Sponsored Repo Trade Submission and Settlement Queue Control
**QMG-20261130-08 | A — Securities finance | US FICC sponsored Treasury repo | priority 90/100 | proposed design**

## Hypothesis and outcome
Does deadline-aware submission sequencing reduce late novation by >=20% versus FIFO without increasing reject/rework rate? The unit of study and decision is US FICC sponsored Treasury repo; the proposed action is to queue eligible matched trades before clearing and funds settlement cutoffs. The null is no improvement over FIFO submission with fixed buffer.

## Mathematics (proposed, units must be checked)
$\min_{\pi}\sum_j w_j\max(0,C_j(\pi)-d_j)+\eta\sum_j r_j;\quad \#\{j:C_j\in[t,t+1)\}\le K_t$

Variables: π=trade order; C=completion time; d=valid cutoff; w=penalty; r=reject count; K=approved processing capacity per interval. Hard constraints: Trade eligibility, sponsor/member workflow, authorization and cutoff/time-zone calendar hard-coded. The equation is a research design, not a verified pricing identity or executable solver.

## Requirements and acceptance
- **REQ-08-1:** Freeze first-public snapshots of DTCC FICC Sponsored Service, DTCC FICC risk management with `observed_at`, `published_at`, `available_at`, source version and rights tag.
- **REQ-08-2:** Evaluate the decision using FIFO submission with fixed buffer and then deadline-aware earliest-due-date with rejection priority, with Live FICC-specific times must be checked against current legal/operating documentation.
- **NFR-08-1:** Abort or abstain if an unavailable input, forbidden entitlement, stale mapping or breach of: Trade eligibility, sponsor/member workflow, authorization and cutoff/time-zone calendar hard-coded.
- **AC-08-1:** Stop if relative late novation drop <20% or rejects/rework increase.
- **AC-08-2:** Pre-register negative test: Simulate day-end outage and duplicate trade submission; ensure idempotent deduplication.

**Required data / decision clock:** Timestamp eligible trade and queue status; schedule before applicable operating cutoff; no retrospectively inferred completion times. Commercial gap: licensed market execution and clearing times. Permissioned gap: approved sponsor RTTM submission, reject and settlement logs. **Main risk:** Live FICC-specific times must be checked against current legal/operating documentation.
