# EVALS — ADR Conversion Latency and Lending Inventory Mobility
**QMG-20261130-10 | A — Securities finance | US ADRs and home-market underlying shares (Japan, UK examples) | priority 88/100 | proposed design**

**Baseline versus candidate:** Zero conversion; serve ADR borrows from existing ADR inventory vs cost-and-time threshold with hard calendar filter on a later untouched US ADRs and home-market underlying shares (Japan, UK examples) event window. Score Incremental executable fill pp, net fee USD, conversion miss, settlement fail rate; report units, bootstrap cluster, confidence interval and any null result. Apply Filed ADR agreements show possible terms, not currently executable conversion capacity. rather than using mid quotes as fills.

**Falsification / stop:** Stop if fill improvement <4 pp or fails exceed existing ADR lending baseline. Do not promote based on the illustrative ROI scenario. A minimum independent event sample and feasible action count are required; if either is too small, report unestimable, not success.

**Negative tests:** Inject reverse split ratio change and holiday mismatch; must reject stale ratio conversion. Temporal sentinel: replace every feature by its later revision and confirm the as-of gate rejects it. Survivorship: preserve disappeared/inactive US ADRs and home-market underlying shares (Japan, UK examples) instruments/events. Missing and delayed source states must trigger abstention; duplicate/cancelled source records cannot multiply benefit.

**Shadow-only gate:** Before any live action, run approved future events without trade transmission, logging outputs and manual overrides. Gate requires no rights violation, no missing eligible source timestamps, zero hard-limit breaches, and performance better than cost-inclusive baseline on pre-registered horizon. None of these tests has been run.
