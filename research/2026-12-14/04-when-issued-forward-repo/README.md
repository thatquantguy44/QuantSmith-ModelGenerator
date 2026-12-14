# README — When-Issued Treasury Forward-Start Repo Allocation Risk
A — Securities finance | US Treasury primary market | ID 04
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**04 · When-Issued Treasury Forward-Start Repo Allocation Risk** (A — Securities finance; US Treasury primary market; priority 94/100)

Problem: Pre-auction financing commitments may exceed the security quantity ultimately obtained. Decision/value: Set feasible forward-start repo quantity before auction allocation is known. H1: Chance-constrained forward commitments reduce expected replacement loss 10% without reducing filled volume more than 2%.

Formulation: min_q E[c_s(q-A)^+ + c_o(A-q)^+]; q/A=committed and awarded USD face; c=USD cost per face dollar; q≤approved limit; P(q>A+available substitute)≤ε.

Data/time: auction announcement and result release, own bid/allocation, forward repo quote, issue-day inventory; decision strictly before result. Baseline: fixed fraction of requested auction size. Candidate: empirical quantile allocation with asymmetric losses. Advanced: distributionally robust stochastic programming. Gate: ≥10% cost reduction; fill rate noninferiority within 2pp. Risk: public auction results do not reveal own awards; endogenous bids. Difficulty/feasibility: high/medium conditional. Publication direction: Primary-market award uncertainty and secured commitments. Novelty: Not dealer capacity or futures delivery reservation: uncertain own auction award.

Hypothetical 24-month total project expenditure $140k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 7 months. Driver: $500m annual eligible commitments × 2 bp net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+1.2%; at half benefit -49.4%; at zero benefit −100%; annual break-even $98.8k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Treasury auction data](https://fiscaldata.treasury.gov/datasets/treasury-securities-auctions-data/treasury-securities-auctions-data). Licensed: when-issued executable repo and Treasury quote history. Permissioned: approved bid, allocation and inventory logs. Tools (proposed): numpy,scipy,cvxpy.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
