# Standing Settlement Instruction Version-Change Risk Gate
**A07 · Securities finance · US / Europe cross-border financing · 91/100 · design only**
## Research question
Settlement instructions changed between trade capture and release can create mismatched or misdirected obligations. Decision hypothesis: Version comparison and verified-source gating catches 100% of seeded unauthorized instruction changes with 25% fewer benign escalations.
## Mathematical specification
risk(x)=Σ_j w_j 1[field_j differs]+w_s 1[signature/version invalid]; approve only if trusted source, effective version, four-eyes approval and independent confirmation; risk is triage only.
## Design
Data: synthetic SSI key, market, account token, version, effective/received time, approval proof, settlement release status. Availability: Compare authenticated records at release time; no backdating verification; retain old and new versions.
Baseline: Latest SSI lookup plus manual comparison. Candidate: Bitemporal field diff and approval state machine. Advanced: Graph consistency and calibrated anomaly triage.
Metrics: seeded recall, benign false escalations, review latency. Go/no-go: 100% seeded unapproved changes blocked in fixtures; ≥25% fewer benign escalations; no release action.
Risk: Never expose account identifiers or assume anomaly score establishes fraud.. Capacity: Synthetic tokenized SSI fixtures only; read-only 10k checks/day target; human approves.
Difficulty: Medium. Production feasibility: High synthetic, medium integration. Publication potential: Evidence-preserving master-data controls.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $95k (development, data and maintenance); launch after 4 months; annual operating benefit net of direct incremental execution costs $110k, assumed from 600 exception-review hours × $150 plus $20k annual rework. Gross 24-month benefit $183.3k; net ROI +93.0% = (benefit−cost)/cost. At 50% benefit realization ROI -3.5%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $57.0k.
## Sources and novelty
- [DTCC ALERT](https://www.dtcc.com/products-and-services/trade-processing-solutions/alert) — SSI management documentation; live SSI database not free research data. (page checked 2026-12-07; actual dataset coverage and rights not verified).
Licensed: Licensed SSI reference feed if authorized. Permissioned: Approved redacted instruction and approval audit trail (not in public repository).
Earlier identity reconciler and cancel/replace replay concern trades; this targets settlement master-data version change and approval.
## Status
No data downloaded, implementation, empirical tests or realized economics. See [SPEC](SPEC.md), [EVALS](EVALS.md), [SOURCES](SOURCES.md), [AGENT](AGENT.md), [SKILL](SKILL.md), [PROMPT](PROMPT.md), [TOOLING](TOOLING.md), [WORKFLOW](WORKFLOW.md), [RUNTIME](RUNTIME.md), [PLAN](PLAN.md), [TASKS](TASKS.md), [ROADMAP](ROADMAP.md), [HANDOFF](HANDOFF.md).
