# EVALS — Cyber Incident 8-K Amendments and Equity/Credit Liquidity
**QMG-20261130-11 | B — Domestic/global quant markets | US listed equities and corporate credit | priority 96/100 | proposed design**

**Baseline versus candidate:** Sector-matched average five-day reaction from original 8-K vs structured filing-delta event study with issuer clustering on a later untouched US listed equities and corporate credit event window. Score Incremental OOS event explanatory power, cost-adjusted spread, turnover, false incident extraction; report units, bootstrap cluster, confidence interval and any null result. Apply Use post-filing executable bond/equity quotes and include bid/ask, gap risk, borrow and event-halt costs. rather than using mid quotes as fills.

**Falsification / stop:** No-go if incremental information coefficient <=0 or cost-adjusted risk reduction <=0 versus sector event baseline. Do not promote based on the illustrative ROI scenario. A minimum independent event sample and feasible action count are required; if either is too small, report unestimable, not success.

**Negative tests:** Pretend amendments are known at initial filing: any improvement flags leakage; exclude issuer from train when testing issuer. Temporal sentinel: replace every feature by its later revision and confirm the as-of gate rejects it. Survivorship: preserve disappeared/inactive US listed equities and corporate credit instruments/events. Missing and delayed source states must trigger abstention; duplicate/cancelled source records cannot multiply benefit.

**Shadow-only gate:** Before any live action, run approved future events without trade transmission, logging outputs and manual overrides. Gate requires no rights violation, no missing eligible source timestamps, zero hard-limit breaches, and performance better than cost-inclusive baseline on pre-registered horizon. None of these tests has been run.
