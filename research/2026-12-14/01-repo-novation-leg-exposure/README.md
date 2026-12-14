# README — Repo Novation Leg-Level Exposure Transition
A — Securities finance | US Treasury repo | ID 01
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

**01 · Repo Novation Leg-Level Exposure Transition** (A — Securities finance; US Treasury repo; priority 97/100)

Problem: A transaction-level cleared flag hides differences between start and end leg guarantee timing. Decision/value: Recognize exposure only after the applicable leg-level guarantee event. H1: Leg-aware recognition eliminates seeded premature offsets and reduces adjudicated false exposure alerts 20%.

Formulation: E(t)=Σ_l max(V_l(t)-C_l(t),0)·1{g_l(t)=0}; l=leg, V/C=USD replacement value/collateral, g=approved guarantee effective flag. Cleared exposure reported separately; no double counting.

Data/time: leg_id, original counterparty, CCP acceptance, effective guarantee, collateral and rejection events; action before exposure report using received and effective clocks. Baseline: trade-level cleared flag. Candidate: event-sourced leg guarantee state machine. Advanced: SMT verification of permissible transitions. Gate: zero seeded premature offsets; ≥20% fewer false alerts at unchanged recall. Risk: novation terms differ by product; unmatched acceptance cannot imply guarantee. Difficulty/feasibility: medium/high synthetic; live blocked. Publication direction: Formal verification of financial exposure states. Novelty: Distinct from netting opinion expiry and duplicate-margin access: guarantee transition per leg.

Hypothetical 24-month total project expenditure $110k (engineering, data, maintenance); annual incremental benefit $120k net of direct implementation/execution frictions; launch delay 4 months. Driver: 600 avoidable investigations × $200 net each/year. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+81.8%; at half benefit -9.1%; at zero benefit −100%; annual break-even $66.0k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.

Sources: [DTCC Sponsored Service](https://www.dtcc.com/products-and-services/clearing-settlement-services/fixed-income-clearing-corporation-ficc/government-securities-division-gsd/sponsored-service). Licensed: clearing message specifications and event history. Permissioned: approved clearing acknowledgments and legal scope. Tools (proposed): duckdb,polars,z3-solver,hypothesis.

Navigate: [SPEC](SPEC.md) · [PLAN](PLAN.md) · [TASKS](TASKS.md) · [ROADMAP](ROADMAP.md) · [HANDOFF](HANDOFF.md) · [SOURCES](SOURCES.md) · [AGENT](AGENT.md) · [SKILL](SKILL.md) · [PROMPT](PROMPT.md) · [TOOLING](TOOLING.md) · [WORKFLOW](WORKFLOW.md) · [RUNTIME](RUNTIME.md) · [EVALS](EVALS.md).
