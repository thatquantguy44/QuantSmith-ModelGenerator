# README — Coffee Crop-Year Revision and Calendar Carry
B — Domestic/global quant | Brazil/Vietnam/global coffee | ID 18
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**18 · Coffee Crop-Year Revision and Calendar Carry** (B — Domestic/global quant; Brazil/Vietnam/global coffee; priority 90/100)

Problem: Crop estimates are revised at irregular intervals and marketed supply may differ from calendar-year totals. Decision/value: Test whether first-release crop revisions improve spread risk forecasts. H1: Vintage crop balance innovations reduce next-month calendar-spread forecast MAE 10%.

Formulation: Z=(Q_rev−Q_prev)/Use_prev; Q=tonnes crop-year production, Use=tonnes prior known usage; S=F_near−F_far USD/unit; constrain contract grade/currency and no roll leakage.

Data/time: USDA report prior and current released vintages, crop year, export and inventory, futures quotes; December 16 release unavailable today; use actual release clock. Baseline: seasonal spread and lagged inventories. Candidate: release-event local projections. Advanced: state-space marketed supply with crop-year scenarios. Gate: ≥10% lower holdout MAE; positive after-cost paper economics required for trading. Risk: Brazil/Vietnam grades differ, two reports/year limits effective n. Difficulty/feasibility: medium-high/medium; sample size gate. Publication direction: Vintage commodity balance and calendar spreads. Novelty: Not wheat inspections or weather-energy: crop-year coffee forecast revisions.

Hypothetical 24-month total project expenditure $135k (engineering, data, maintenance); annual incremental benefit $75k net of direct implementation/execution frictions; launch delay 7 months. Driver: $25m hypothetical hedge × 30 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-21.3%; at half benefit -60.6%; at zero benefit −100%; annual break-even $95.3k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [USDA FAS coffee report announcement](https://fas-prod.azureedge.us/report-release-announcement/coffee-world-markets-and-trade-11). Licensed: licensed grade-specific futures curves and physical data. Permissioned: approved cost and risk scenarios. Tools (proposed): statsmodels,numpy,polars.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
