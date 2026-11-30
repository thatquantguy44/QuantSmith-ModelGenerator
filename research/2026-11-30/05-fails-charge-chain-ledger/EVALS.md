# EVALS — Treasury Fail-Charge Pass-Through Chain Ledger
**QMG-20261130-05 | A — Securities finance | US Treasury delivery chains | priority 93/100 | proposed design**

**Baseline versus candidate:** Weekly net fails by issue and counterparty vs deterministic event-sourced leg matching with tolerance windows on a later untouched US Treasury delivery chains event window. Score Validated recovery USD net of cost, false charge rate, unmatched legs, reviewer hours; report units, bootstrap cluster, confidence interval and any null result. Apply TMPG recommendation is not a universal contract obligation; legal terms control. rather than using mid quotes as fills.

**Falsification / stop:** Stop if incremental valid recovery <10% or unsupported claim rate >1% in blind sample. Do not promote based on the illustrative ROI scenario. A minimum independent event sample and feasible action count are required; if either is too small, report unestimable, not success.

**Negative tests:** Introduce duplicate/cancelled legs, stale corrections and different day-count; assert no duplicate recoveries. Temporal sentinel: replace every feature by its later revision and confirm the as-of gate rejects it. Survivorship: preserve disappeared/inactive US Treasury delivery chains instruments/events. Missing and delayed source states must trigger abstention; duplicate/cancelled source records cannot multiply benefit.

**Shadow-only gate:** Before any live action, run approved future events without trade transmission, logging outputs and manual overrides. Gate requires no rights violation, no missing eligible source timestamps, zero hard-limit breaches, and performance better than cost-inclusive baseline on pre-registered horizon. None of these tests has been run.
