# README — ETF Collateral Look-Through Issuer Concentration
A — Securities finance | US and European noncash collateral | ID 03
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**03 · ETF Collateral Look-Through Issuer Concentration** (A — Securities finance; US and European noncash collateral; priority 95/100)

Problem: Fund-level collateral labels may hide overlapping constituent issuer exposures. Decision/value: Evaluate collateral concentration subject to contractual look-through rules. H1: Look-through bounds detect all seeded concentration breaches and cut false flags 15%.

Formulation: X_j=Σ_i v_i w_ij; v=USD collateral value, w=issuer weight; enforce X_j≤L_j when agreement requires; uncertain weights in bounded simplex; report worst-case X_j.

Data/time: fund holding vintage and disclosure time, collateral lots, issuer mapping, approved limits; decide before acceptance; stale holdings remain intervals. Baseline: direct instrument issuer classification. Candidate: sparse exposure matrix with missing-weight bounds. Advanced: robust linear program across uncertain holdings. Gate: 100% seeded breach recall; ≥15% fewer false positives; reconcile weights. Risk: fund holdings lag, derivatives and cash complicate look-through. Difficulty/feasibility: medium/high for synthetic. Publication direction: Concentration partial identification for collateral. Novelty: Different from correlation-cluster haircuts and legal-parent loan concentration: constituent exposures.

Hypothetical 24-month total project expenditure $100k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 4 months. Driver: 500 manual cases × $180 net/year. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+50.0%; at half benefit -25.0%; at zero benefit −100%; annual break-even $60.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [SEC N-PORT data](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets); [ICMA collateral management FAQ](https://www.icmagroup.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/20-how-do-repo-parties-ensure-they-have-enough-collateral/rss). Licensed: timely constituent and entity master feeds. Permissioned: approved collateral eligibility and concentration agreements. Tools (proposed): scipy,cvxpy,polars.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
