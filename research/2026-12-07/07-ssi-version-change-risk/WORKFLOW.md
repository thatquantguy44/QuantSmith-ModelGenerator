# WORKFLOW — A07 — Standing Settlement Instruction Version-Change Risk Gate
```mermaid
flowchart LR
 A[Rights and source] --> B[As-of validation]
 B --> C[Domain fixture]
 C --> D[Matched baseline]
 D --> E[Candidate]
 E --> F[Holdout and costs]
 F --> G{Gate met?}
 G -->|No| H[Negative or blocked]
 G -->|Yes| I[Human shadow review]
```
Domain inputs: synthetic SSI key, market, account token, version, effective/received time, approval proof, settlement release status; timestamp control: Compare authenticated records at release time; no backdating verification; retain old and new versions.. Hypothesis: Version comparison and verified-source gating catches 100% of seeded unauthorized instruction changes with 25% fewer benign escalations.. Baseline Latest SSI lookup plus manual comparison; candidate Bitemporal field diff and approval state machine. Stress Never expose account identifiers or assume anomaly score establishes fraud.; fixture stale authenticated instruction, duplicate change, missing second approval; metrics seeded recall, benign false escalations, review latency. Go only if 100% seeded unapproved changes blocked in fixtures; ≥25% fewer benign escalations; no release action. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
