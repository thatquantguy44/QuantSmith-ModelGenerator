# EVALS — Treasury Buyback Acceptance and CUSIP Repo Specialness
**QMG-20261130-01 | A — Securities finance | US off-the-run Treasury notes and bonds | priority 97/100 | proposed design**

**Baseline versus candidate:** Maturity-matched prior-day GC-minus-special spread vs matched difference-in-differences with announcement-time controls on a later untouched US off-the-run Treasury notes and bonds event window. Score Out-of-event incremental bp after borrow/fail charges; 95% shortfall; matched event count; report units, bootstrap cluster, confidence interval and any null result. Apply Issue liquidity, repo quote depth, fail fees and concentration limits may overwhelm a few bp. rather than using mid quotes as fills.

**Falsification / stop:** Falsify if matched lower confidence bound for incremental spread is <=0 bp or cost-inclusive gain is <=0 on holdout. Do not promote based on the illustrative ROI scenario. A minimum independent event sample and feasible action count are required; if either is too small, report unestimable, not success.

**Negative tests:** Shift buyback acceptance dates +20 trading days and compare unaccepted CUSIPs; no positive placebo. Temporal sentinel: replace every feature by its later revision and confirm the as-of gate rejects it. Survivorship: preserve disappeared/inactive US off-the-run Treasury notes and bonds instruments/events. Missing and delayed source states must trigger abstention; duplicate/cancelled source records cannot multiply benefit.

**Shadow-only gate:** Before any live action, run approved future events without trade transmission, logging outputs and manual overrides. Gate requires no rights violation, no missing eligible source timestamps, zero hard-limit breaches, and performance better than cost-inclusive baseline on pre-registered horizon. None of these tests has been run.
