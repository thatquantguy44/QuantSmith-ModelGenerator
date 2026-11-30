# EVALS — Convertible Delta-Hedge Rebalance Borrow Demand
**QMG-20261130-07 | A — Securities finance | US convertible issuers and listed common equity | priority 91/100 | proposed design**

**Baseline versus candidate:** Short interest plus new issue notional rank vs convertible terms parser + transparent delta approximation on a later untouched US convertible issuers and listed common equity event window. Score Borrow demand rank NDCG@20, top-decile recall-adjusted margin, calibration; report units, bootstrap cluster, confidence interval and any null result. Apply No inference that all hedgers borrow; synthetic exposure is an upper bound, not actual client behavior. rather than using mid quotes as fills.

**Falsification / stop:** Stop if NDCG lift <5% or realized net financing benefit <=0 in untouched issuers. Do not promote based on the illustrative ROI scenario. A minimum independent event sample and feasible action count are required; if either is too small, report unestimable, not success.

**Negative tests:** Remove convertible term updates published after test decision; hold out issuers and restructurings. Temporal sentinel: replace every feature by its later revision and confirm the as-of gate rejects it. Survivorship: preserve disappeared/inactive US convertible issuers and listed common equity instruments/events. Missing and delayed source states must trigger abstention; duplicate/cancelled source records cannot multiply benefit.

**Shadow-only gate:** Before any live action, run approved future events without trade transmission, logging outputs and manual overrides. Gate requires no rights violation, no missing eligible source timestamps, zero hard-limit breaches, and performance better than cost-inclusive baseline on pre-registered horizon. None of these tests has been run.
