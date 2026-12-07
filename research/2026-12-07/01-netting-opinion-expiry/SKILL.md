---
name: netting-opinion-expiry
description: "Research SFT Netting-Opinion Expiry and Exposure Bounds with point-in-time evidence and falsifiable evaluation."
---
# Skill — A01 — SFT Netting-Opinion Expiry and Exposure Bounds
Trigger: Net exposure can be understated when a legal opinion expires or entity scope changes while positions remain open.
Prerequisites: source rights, decision clock, approved constraints and schema (agreement_version, jurisdiction, entity, opinion_effective/expiry, product_scope, signed_exposure_usd, approval_id).
1. Verify Before every limit check, only signed opinions received by t; never backfill a subsequently approved opinion. and archive source/vintage.
2. Generate expired opinion with future-dated renewal; two affiliates under separate agreements; record expected negative outcome.
3. Build Static counterparty netting flag with matched costs; implement Bitemporal scope evaluator with conservative scenario partitions only after baseline gate.
4. Evaluate unsupported-offset recall, false escalation rate, exposure bound width; stress Legal opinions are not interchangeable across jurisdictions; labels require counsel.; compare SMT-backed satisfiability and robust exposure bounds only if justified.
5. Stop if 100% seeded invalid offsets caught; ≥20% fewer false escalations on adjudicated holdout; zero unauthorized netting is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.
