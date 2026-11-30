# Research skill — Sponsored Repo Trade Submission and Settlement Queue Control
**QMG-20261130-08 | A — Securities finance | US FICC sponsored Treasury repo | priority 90/100 | proposed design**

1. State the market decision (queue eligible matched trades before clearing and funds settlement cutoffs) and freeze hypothesis: Does deadline-aware submission sequencing reduce late novation by >=20% versus FIFO without increasing reject/rework rate?
2. Check [SOURCES](SOURCES.md) at file/schema level, legal use, time zones, revisions and publication; build a bitemporal manifest. No license, no ingestion.
3. Build synthetic US FICC sponsored Treasury repo cases including Simulate day-end outage and duplicate trade submission; ensure idempotent deduplication. Validate constraints: Trade eligibility, sponsor/member workflow, authorization and cutoff/time-zone calendar hard-coded.
4. Fit FIFO submission with fixed buffer on training vintages. Hold out later events and compare deadline-aware earliest-due-date with rejection priority; consider stochastic queue control calibrated to actual replay only on demonstrable need.
5. Deduct Live FICC-specific times must be checked against current legal/operating documentation. Apply falsification: Stop if relative late novation drop <20% or rejects/rework increase.
6. Produce model/economic cards with honest uncertainty; research and legal reviewers decide whether to shadow; never autonomously trade or deploy.

**Reusable output:** time-safe evidence ledger, negative result, economic break-even and explicit BLOCKED flags, suitable for other US FICC sponsored Treasury repo events only after revalidation of clocks and rights.
