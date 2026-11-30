# EVALS — Option Expiry Open Interest and Intraday Hedge-Liquidity Limits
**QMG-20261130-18 | B — Domestic/global quant markets | US listed index options and index futures | priority 89/100 | proposed design**

**Baseline versus candidate:** Volume and realized-volatility fixed sizing vs robust gamma-exposure envelope and risk cap on a later untouched US listed index options and index futures event window. Score Hedge slippage bp, 99% shortfall, direction errors, opportunity cost; report units, bootstrap cluster, confidence interval and any null result. Apply Use executable index future bid/ask and options surface with conservative inventory direction. rather than using mid quotes as fills.

**Falsification / stop:** Stop if post-cost slippage improvement <5% or tail shortfall exceeds volume-only rule. Do not promote based on the illustrative ROI scenario. A minimum independent event sample and feasible action count are required; if either is too small, report unestimable, not success.

**Negative tests:** Invert assumed dealer gamma sign and replay expiries; robust sizing must remain feasible. Temporal sentinel: replace every feature by its later revision and confirm the as-of gate rejects it. Survivorship: preserve disappeared/inactive US listed index options and index futures instruments/events. Missing and delayed source states must trigger abstention; duplicate/cancelled source records cannot multiply benefit.

**Shadow-only gate:** Before any live action, run approved future events without trade transmission, logging outputs and manual overrides. Gate requires no rights violation, no missing eligible source timestamps, zero hard-limit breaches, and performance better than cost-inclusive baseline on pre-registered horizon. None of these tests has been run.
