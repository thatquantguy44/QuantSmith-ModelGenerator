# WORKFLOW — Sponsored Repo Trade Submission and Settlement Queue Control
**QMG-20261130-08 | A — Securities finance | US FICC sponsored Treasury repo | priority 90/100 | proposed design**

1. **Data:** Check sponsor provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Does deadline-aware submission sequencing reduce late novation by >=20% versus FIFO without increasing reject/rework rate? Outcome and decision are measured after Timestamp eligible trade and queue status; schedule before applicable operating cutoff; no retrospectively inferred completion times.
3. **Baseline:** Replay FIFO submission with fixed buffer using only as-of fields and constraints: Trade eligibility, sponsor/member workflow, authorization and cutoff/time-zone calendar hard-coded.
4. **Candidate:** Try deadline-aware earliest-due-date with rejection priority; use stochastic queue control calibrated to actual replay only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if relative late novation drop <20% or rejects/rework increase.) and negative test (Simulate day-end outage and duplicate trade submission; ensure idempotent deduplication.).
6. **Review:** Independent finance and data-rights review examines Live FICC-specific times must be checked against current legal/operating documentation. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.
