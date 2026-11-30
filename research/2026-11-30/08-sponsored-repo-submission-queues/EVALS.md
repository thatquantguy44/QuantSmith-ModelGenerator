# EVALS — Sponsored Repo Trade Submission and Settlement Queue Control
**QMG-20261130-08 | A — Securities finance | US FICC sponsored Treasury repo | priority 90/100 | proposed design**

**Baseline versus candidate:** FIFO submission with fixed buffer vs deadline-aware earliest-due-date with rejection priority on a later untouched US FICC sponsored Treasury repo event window. Score On-time novation rate, rework, throughput, processing cost and aged exceptions; report units, bootstrap cluster, confidence interval and any null result. Apply Live FICC-specific times must be checked against current legal/operating documentation. rather than using mid quotes as fills.

**Falsification / stop:** Stop if relative late novation drop <20% or rejects/rework increase. Do not promote based on the illustrative ROI scenario. A minimum independent event sample and feasible action count are required; if either is too small, report unestimable, not success.

**Negative tests:** Simulate day-end outage and duplicate trade submission; ensure idempotent deduplication. Temporal sentinel: replace every feature by its later revision and confirm the as-of gate rejects it. Survivorship: preserve disappeared/inactive US FICC sponsored Treasury repo instruments/events. Missing and delayed source states must trigger abstention; duplicate/cancelled source records cannot multiply benefit.

**Shadow-only gate:** Before any live action, run approved future events without trade transmission, logging outputs and manual overrides. Gate requires no rights violation, no missing eligible source timestamps, zero hard-limit breaches, and performance better than cost-inclusive baseline on pre-registered horizon. None of these tests has been run.
