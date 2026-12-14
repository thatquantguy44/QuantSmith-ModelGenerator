# PLAN — Indonesia Nickel Intermediate-to-Class-1 Conversion Bottleneck
B — Domestic/global quant | Indonesia/global metals | ID 12
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed indonesia_nickel_conversion features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: annual USGS production vintage, project start/ramp announcements, grade inventory, spreads; after actual release only.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline total mined nickel growth; candidate physical flow balance with constrained conversion; advanced network flow with uncertain ramp and substitution elasticity. Compare same decision universe, costs and constraints. Q1≤min(K,ηQ_int); Q1=class-1 equivalent tonnes, K=qualified conversion capacity tonnes, η=recovery; mass balance by product; spread forecast conditional on Q1.
## Controls
Stress grade definitions and capacity ramp actuals unavailable; no immediate supply assumption. Fixture: zero conversion capacity despite abundant ore. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. high/medium.
