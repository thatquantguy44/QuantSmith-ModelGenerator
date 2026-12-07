# WORKFLOW — A01 — SFT Netting-Opinion Expiry and Exposure Bounds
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
Domain inputs: agreement_version, jurisdiction, entity, opinion_effective/expiry, product_scope, signed_exposure_usd, approval_id; timestamp control: Before every limit check, only signed opinions received by t; never backfill a subsequently approved opinion.. Hypothesis: A versioned legal-scope engine detects all seeded unsupported offsets and cuts adjudicated false escalations by 20% versus static netting flags.. Baseline Static counterparty netting flag; candidate Bitemporal scope evaluator with conservative scenario partitions. Stress Legal opinions are not interchangeable across jurisdictions; labels require counsel.; fixture expired opinion with future-dated renewal; two affiliates under separate agreements; metrics unsupported-offset recall, false escalation rate, exposure bound width. Go only if 100% seeded invalid offsets caught; ≥20% fewer false escalations on adjudicated holdout; zero unauthorized netting. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
