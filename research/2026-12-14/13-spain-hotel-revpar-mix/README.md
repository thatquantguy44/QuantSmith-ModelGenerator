# README — Spain Hotel Occupancy–Room-Rate Mix Earnings Nowcast
B — Domestic/global quant | Spain and European hotel equities | ID 13
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**13 · Spain Hotel Occupancy–Room-Rate Mix Earnings Nowcast** (B — Domestic/global quant; Spain and European hotel equities; priority 95/100)

Problem: Aggregate tourism growth confounds occupancy, room price and changing hotel category mix. Decision/value: Estimate local operating revenue and earnings sensitivity from fixed-mix hotel data. H1: Fixed-mix occupancy and ADR components improve quarterly revenue forecast MAE 10% over tourist-night growth.

Formulation: RevPAR=ADR×O; fixed weights w_r,c sum to 1; R*=Σw ADR·O; ADR=EUR/occupied room, O=room occupancy fraction (not bed occupancy); reconcile compatible series.

Data/time: INE regional/category ADR, room occupancy/RevPAR, issuer location mix, financials; use vintage published monthly after release. Baseline: national overnight stay growth. Candidate: fixed-weight decomposition and distributed lag panel. Advanced: hierarchical region/category state-space with capacity changes. Gate: ≥10% lower revenue MAE; reconcile reported RevPAR where comparable. Risk: bed occupancy not room occupancy; changing portfolio mix. Difficulty/feasibility: medium/high for public monitoring. Publication direction: Tourism price/quantity aggregation and earnings. Novelty: Distinct from airline rail substitution or shipping: hotel room economics.

Hypothetical 24-month total project expenditure $105k (engineering, data, maintenance); annual incremental benefit $90k net of direct implementation/execution frictions; launch delay 4 months. Driver: 500 research hours × $180 net annually. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+42.9%; at half benefit -28.6%; at zero benefit −100%; annual break-even $63.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [INE hotel survey](https://www.ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736177015&idp=1254735576863&menu=ultiDatos); [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces). Licensed: historical listed hotel prices and geographic portfolio data. Permissioned: approved exposure/earnings labels. Tools (proposed): polars,statsmodels,pymc.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
