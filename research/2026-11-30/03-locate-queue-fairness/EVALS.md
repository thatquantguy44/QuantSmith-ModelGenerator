# EVALS — Concurrent Locate Queue Fairness and Capacity Allocation
**QMG-20261130-03 | A — Securities finance | US equity stock-loan locates | priority 95/100 | proposed design**

**Baseline versus candidate:** Timestamp FIFO with hard capacity check vs min-cost flow with calibrated conversion probabilities on a later untouched US equity stock-loan locates event window. Score Expired reserved shares, realized fill, fairness gaps, revoked-locate rate, processing latency; report units, bootstrap cluster, confidence interval and any null result. Apply No private lending quotes or client identities in public; all worked examples synthetic. rather than using mid quotes as fills.

**Falsification / stop:** Stop if expired capacity reduction <15%, a protected group loses >2 pp fill, or duplicate commitment >0. Do not promote based on the illustrative ROI scenario. A minimum independent event sample and feasible action count are required; if either is too small, report unestimable, not success.

**Negative tests:** Duplicate-inventory synthetic race and request-order randomization; assert zero over-allocation. Temporal sentinel: replace every feature by its later revision and confirm the as-of gate rejects it. Survivorship: preserve disappeared/inactive US equity stock-loan locates instruments/events. Missing and delayed source states must trigger abstention; duplicate/cancelled source records cannot multiply benefit.

**Shadow-only gate:** Before any live action, run approved future events without trade transmission, logging outputs and manual overrides. Gate requires no rights violation, no missing eligible source timestamps, zero hard-limit breaches, and performance better than cost-inclusive baseline on pre-registered horizon. None of these tests has been run.
