---
name: when-issued-forward-repo
description: "Research procedure for When-Issued Treasury Forward-Start Repo Allocation Risk"
---
# SKILL — When-Issued Treasury Forward-Start Repo Allocation Risk
A — Securities finance | US Treasury primary market | ID 04
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Set feasible forward-start repo quantity before auction allocation is known.
1. Confirm hypothesis and authorized clock/fields: auction announcement and result release, own bid/allocation, forward repo quote, issue-day inventory; decision strictly before result..
2. Register sources and units; build fixture zero award and failed replacement quote.
3. Calculate min_q E[c_s(q-A)^+ + c_o(A-q)^+]; q/A=committed and awarded USD face; c=USD cost per face dollar; q≤approved limit; P(q>A+available substitute)≤ε.
4. Reproduce fixed fraction of requested auction size; implement empirical quantile allocation with asymmetric losses; ablate distributionally robust stochastic programming.
5. Evaluate ≥10% cost reduction; fill rate noninferiority within 2pp; stress public auction results do not reveal own awards; endogenous bids; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.
