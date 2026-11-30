# EVALS — Malaysian Palm-Oil Stock Surprise and Soy-Oil Substitution Spread
**QMG-20261130-14 | B — Domestic/global quant markets | Malaysia palm oil, global soybean oil and edible-oil markets | priority 93/100 | proposed design**

**Baseline versus candidate:** Production-only release surprise vs inventory surprise with season and India-import controls on a later untouched Malaysia palm oil, global soybean oil and edible-oil markets event window. Score 10-day spread MAE, net hedge P&L, sensitivity to import-policy events; report units, bootstrap cluster, confidence interval and any null result. Apply Normalize palm and soy contracts, then subtract cross-exchange spread, FX, margin and limit moves. rather than using mid quotes as fills.

**Falsification / stop:** Stop if incremental OOS spread R2 <=0 or realized benefit after spread/FX cost <=0. Do not promote based on the illustrative ROI scenario. A minimum independent event sample and feasible action count are required; if either is too small, report unestimable, not success.

**Negative tests:** Backfill revised stock into earlier months and assert sentinel failure; exclude policy announcement overlap. Temporal sentinel: replace every feature by its later revision and confirm the as-of gate rejects it. Survivorship: preserve disappeared/inactive Malaysia palm oil, global soybean oil and edible-oil markets instruments/events. Missing and delayed source states must trigger abstention; duplicate/cancelled source records cannot multiply benefit.

**Shadow-only gate:** Before any live action, run approved future events without trade transmission, logging outputs and manual overrides. Gate requires no rights violation, no missing eligible source timestamps, zero hard-limit breaches, and performance better than cost-inclusive baseline on pre-registered horizon. None of these tests has been run.
