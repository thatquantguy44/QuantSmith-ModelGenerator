# README — Custody Account Inventory Fragmentation Shadow Price
A — Securities finance | US and EU custody | ID 02
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**02 · Custody Account Inventory Fragmentation Shadow Price** (A — Securities finance; US and EU custody; priority 96/100)

Problem: Aggregate inventory may be in the wrong settlement account despite sufficient total stock. Decision/value: Decide whether to preposition holdings across authorized same-market accounts. H1: Account-aware allocation cuts transfer and missed-delivery costs 10% against aggregate availability.

Formulation: min Σ_ab k_ab x_ab + Σ_b p_b u_b; x=shares moved, u=unmet shares, k/p=USD per share; balances plus inflows−outflows≥0, transfers only approved and settled by cutoff.

Data/time: account/security balance, permitted transfer path, cutoff, settlement confirmation and obligation; as-of before daily transfer window. Baseline: aggregate security FIFO with reactive transfer. Candidate: time-expanded min-cost flow. Advanced: robust multi-period flow with uncertain settlement duration. Gate: ≥10% net cost reduction; no unauthorized transfers or new misses. Risk: account segregation and collateral rights cannot be inferred. Difficulty/feasibility: medium-high/high synthetic. Publication direction: Inventory fragmentation and constrained network flows. Novelty: Not ADR conversion or calendar bridging: account-level fungibility within a market.

Hypothetical 24-month total project expenditure $125k (engineering, data, maintenance); annual incremental benefit $120k net of direct implementation/execution frictions; launch delay 5 months. Driver: $600m eligible annual transfer notional × 2 bp avoidable cost. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+52.0%; at half benefit -24.0%; at zero benefit −100%; annual break-even $78.9k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Federal Reserve Fedwire Securities assessment](https://www.federalreserve.gov/paymentsystems/fedsecs_compliance.htm); [ICMA collateral management FAQ](https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/20-how-do-repo-parties-ensure-they-have-enough-collateral/rss). Licensed: custodian tariffs, transfer latency history. Permissioned: authorized account balances and permissions. Tools (proposed): ortools,networkx,simpy,polars.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
