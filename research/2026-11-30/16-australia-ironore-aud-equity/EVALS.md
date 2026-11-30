# EVALS — Australia Iron-Ore Export Revisions and AUD/Mining Equity Exposure
**QMG-20261130-16 | B — Domestic/global quant markets | Australia iron ore, AUD/USD and Australian listed miners | priority 91/100 | proposed design**

**Baseline versus candidate:** Iron-ore price-only hedge vs price/quantity decomposition in matched release windows on a later untouched Australia iron ore, AUD/USD and Australian listed miners event window. Score Incremental OOS R2, hedged drawdown, cost-adjusted relative return; report units, bootstrap cluster, confidence interval and any null result. Apply Use post-release ASX/AUD quotes; subtract broker spread, FX hedge and stock turnover. rather than using mid quotes as fills.

**Falsification / stop:** Stop if quantity coefficient CI spans zero or no hedging improvement across three release-year splits. Do not promote based on the illustrative ROI scenario. A minimum independent event sample and feasible action count are required; if either is too small, report unestimable, not success.

**Negative tests:** Replace first-published ABS quantities with revisions: performance lift must not survive production vintage audit. Temporal sentinel: replace every feature by its later revision and confirm the as-of gate rejects it. Survivorship: preserve disappeared/inactive Australia iron ore, AUD/USD and Australian listed miners instruments/events. Missing and delayed source states must trigger abstention; duplicate/cancelled source records cannot multiply benefit.

**Shadow-only gate:** Before any live action, run approved future events without trade transmission, logging outputs and manual overrides. Gate requires no rights violation, no missing eligible source timestamps, zero hard-limit breaches, and performance better than cost-inclusive baseline on pre-registered horizon. None of these tests has been run.
