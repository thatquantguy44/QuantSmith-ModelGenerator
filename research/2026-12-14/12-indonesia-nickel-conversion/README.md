# README — Indonesia Nickel Intermediate-to-Class-1 Conversion Bottleneck
B — Domestic/global quant | Indonesia/global metals | ID 12
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**12 · Indonesia Nickel Intermediate-to-Class-1 Conversion Bottleneck** (B — Domestic/global quant; Indonesia/global metals; priority 96/100)

Problem: Total nickel tonnage masks product-grade conversion constraints and deliverable supply. Decision/value: Estimate grade-specific scarcity and producer margin sensitivity. H1: Conversion-capacity-adjusted supply improves quarterly nickel spread or margin MAE 10%.

Formulation: Q1≤min(K,ηQ_int); Q1=class-1 equivalent tonnes, K=qualified conversion capacity tonnes, η=recovery; mass balance by product; spread forecast conditional on Q1.

Data/time: annual USGS production vintage, project start/ramp announcements, grade inventory, spreads; after actual release only. Baseline: total mined nickel growth. Candidate: physical flow balance with constrained conversion. Advanced: network flow with uncertain ramp and substitution elasticity. Gate: ≥10% lower holdout spread or margin MAE; mass-balance error≤1%. Risk: grade definitions and capacity ramp actuals unavailable; no immediate supply assumption. Difficulty/feasibility: high/medium. Publication direction: Physical grade constraints in commodity pricing. Novelty: Not off-warrant metals inventory or PGM demand: nickel conversion supply.

Hypothetical 24-month total project expenditure $150k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 7 months. Driver: $40m eligible scenario exposure × 25 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=-5.6%; at half benefit -52.8%; at zero benefit −100%; annual break-even $105.9k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [USGS Indonesia mineral information](https://www.usgs.gov/centers/national-minerals-information-center/indonesia). Licensed: grade-specific prices, exchange inventory and project dataset. Permissioned: approved producer exposure weights. Tools (proposed): scipy,cvxpy,pymc.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
