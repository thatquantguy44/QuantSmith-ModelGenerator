# PLAN — When-Issued Treasury Forward-Start Repo Allocation Risk
A — Securities finance | US Treasury primary market | ID 04
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed when_issued_forward_repo features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: auction announcement and result release, own bid/allocation, forward repo quote, issue-day inventory; decision strictly before result.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline fixed fraction of requested auction size; candidate empirical quantile allocation with asymmetric losses; advanced distributionally robust stochastic programming. Compare same decision universe, costs and constraints. min_q E[c_s(q-A)^+ + c_o(A-q)^+]; q/A=committed and awarded USD face; c=USD cost per face dollar; q≤approved limit; P(q>A+available substitute)≤ε.
## Controls
Stress public auction results do not reveal own awards; endogenous bids. Fixture: zero award and failed replacement quote. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. high/medium conditional.
