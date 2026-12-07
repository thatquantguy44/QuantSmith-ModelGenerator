# ROADMAP — A07 — Standing Settlement Instruction Version-Change Risk Gate
Weeks 1–2: source/rights audit and decision definition (US / Europe cross-border financing); Compare authenticated records at release time; no backdating verification; retain old and new versions.. Stop if unavailable data prevents a meaningful comparator.
Weeks 3–4: implement Latest SSI lookup plus manual comparison and synthetic fixture (stale authenticated instruction, duplicate change, missing second approval); sign off AC-01/02.
Weeks 5–8: candidate Bitemporal field diff and approval state machine, frozen holdout and stress Never expose account identifiers or assume anomaly score establishes fraud.; advance only if 100% seeded unapproved changes blocked in fixtures; ≥25% fewer benign escalations; no release action.
Weeks 9–12 or later: evaluate seeded recall, benign false escalations, review latency and capacity (Synthetic tokenized SSI fixtures only; read-only 10k checks/day target; human approves.); independent reviewer checks feasibility and cost.
Launch scenario 4 months, illustrative not delivery commitment. Shadow-only until approvals; no live deployment promised.
