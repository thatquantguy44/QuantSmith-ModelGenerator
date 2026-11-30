# EVALS — Japan Wage-Release Surprise and JGB Term Premium
**QMG-20261130-13 | B — Domestic/global quant markets | Japan wages, nominal JGBs and yen | priority 94/100 | proposed design**

**Baseline versus candidate:** Tankan-only JGB duration neutral vs local projections by wage surprise and inflation regime on a later untouched Japan wages, nominal JGBs and yen event window. Score OOS yield forecast bp, DV01-adjusted net return, drawdown, regime stability; report units, bootstrap cluster, confidence interval and any null result. Apply Subtract JGB futures spread, DV01 slippage, FX hedge carry and release-time fill latency. rather than using mid quotes as fills.

**Falsification / stop:** Stop if out-of-sample beta intervals include zero across most maturities or post-fee gain <=0. Do not promote based on the illustrative ROI scenario. A minimum independent event sample and feasible action count are required; if either is too small, report unestimable, not success.

**Negative tests:** Use revisions as fake initial wages and verify inflated result is excluded; placebo on prior trading day. Temporal sentinel: replace every feature by its later revision and confirm the as-of gate rejects it. Survivorship: preserve disappeared/inactive Japan wages, nominal JGBs and yen instruments/events. Missing and delayed source states must trigger abstention; duplicate/cancelled source records cannot multiply benefit.

**Shadow-only gate:** Before any live action, run approved future events without trade transmission, logging outputs and manual overrides. Gate requires no rights violation, no missing eligible source timestamps, zero hard-limit breaches, and performance better than cost-inclusive baseline on pre-registered horizon. None of these tests has been run.
