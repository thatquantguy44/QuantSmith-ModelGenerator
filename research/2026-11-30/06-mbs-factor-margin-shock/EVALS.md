# EVALS — Agency MBS Factor-Release Repo Coverage Shock
**QMG-20261130-06 | A — Securities finance | US Fannie Mae agency MBS pools | priority 92/100 | proposed design**

**Baseline versus candidate:** Prior-month factor with fixed prepayment rate vs pool-level factor surprise model plus deterministic coverage calculator on a later untouched US Fannie Mae agency MBS pools event window. Score Top-up forecast MAE USD, simulated shortfalls and excess cash, false alarms; report units, bootstrap cluster, confidence interval and any null result. Apply Published factor is public; repo balances and eligible pool agreements are private. rather than using mid quotes as fills.

**Falsification / stop:** Stop if fewer than 10% simulated shortfalls prevented or buffer rises relative to baseline. Do not promote based on the illustrative ROI scenario. A minimum independent event sample and feasible action count are required; if either is too small, report unestimable, not success.

**Negative tests:** Replace first-release factors with revisions and ensure later corrections cannot improve historical decisions. Temporal sentinel: replace every feature by its later revision and confirm the as-of gate rejects it. Survivorship: preserve disappeared/inactive US Fannie Mae agency MBS pools instruments/events. Missing and delayed source states must trigger abstention; duplicate/cancelled source records cannot multiply benefit.

**Shadow-only gate:** Before any live action, run approved future events without trade transmission, logging outputs and manual overrides. Gate requires no rights violation, no missing eligible source timestamps, zero hard-limit breaches, and performance better than cost-inclusive baseline on pre-registered horizon. None of these tests has been run.
