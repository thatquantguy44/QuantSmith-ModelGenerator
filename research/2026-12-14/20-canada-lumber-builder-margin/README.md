# README — Canadian Lumber Producer Price Pass-Through to US Builders
B — Domestic/global quant | Canada/US equities and lumber | ID 20
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**20 · Canadian Lumber Producer Price Pass-Through to US Builders** (B — Domestic/global quant; Canada/US equities and lumber; priority 88/100)

Problem: Producer prices, US construction demand and builders' actual contracted input costs can diverge. Decision/value: Estimate lagged input price pass-through and hedge budget for builders. H1: Lagged price and exposure model improves quarterly gross margin MAE 10% over spot lumber-only benchmark.

Formulation: ΔGM_i=α_i+Σ_l β_l e_i Δlog(P_{t-l}·FX_{t-l})+γX; P=CAD index proxy, FX=USD/CAD, e=predetermined input exposure; fixed index units, β calibrated; no presumed hedge access.

Data/time: StatCan monthly IPPI vintages, US builder filings/contract inputs, FX and lumber quotes; decision after release and before earnings. Baseline: spot lumber price change and prior margin. Candidate: distributed lag with firm exposure. Advanced: partial identification of contract pass-through and regime change. Gate: ≥10% margin MAE improvement with holdout issuer coverage≥70%. Risk: index broad product mix, tariffs and contract timing confound causality. Difficulty/feasibility: medium/high monitoring. Publication direction: Cross-border input price pass-through and margins. Novelty: Not nearshoring or fertilizer input economics: bilateral lumber price/contract lags.

Hypothetical 24-month total project expenditure $120k (engineering, data, maintenance); annual incremental benefit $60k net of direct implementation/execution frictions; launch delay 6 months. Driver: $40m scenario exposure × 15 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-25.0%; at half benefit -62.5%; at zero benefit −100%; annual break-even $80.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [Statistics Canada IPPI table](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1810026601); [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces). Licensed: licensed lumber futures, builder estimates and historical prices. Permissioned: approved portfolio exposure weights and hedge costs. Tools (proposed): polars,statsmodels,pymc.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
