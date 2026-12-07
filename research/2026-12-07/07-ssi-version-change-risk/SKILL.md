---
name: ssi-version-change-risk
description: "Research Standing Settlement Instruction Version-Change Risk Gate with point-in-time evidence and falsifiable evaluation."
---
# Skill — A07 — Standing Settlement Instruction Version-Change Risk Gate
Trigger: Settlement instructions changed between trade capture and release can create mismatched or misdirected obligations.
Prerequisites: source rights, decision clock, approved constraints and schema (synthetic SSI key, market, account token, version, effective/received time, approval proof, settlement release status).
1. Verify Compare authenticated records at release time; no backdating verification; retain old and new versions. and archive source/vintage.
2. Generate stale authenticated instruction, duplicate change, missing second approval; record expected negative outcome.
3. Build Latest SSI lookup plus manual comparison with matched costs; implement Bitemporal field diff and approval state machine only after baseline gate.
4. Evaluate seeded recall, benign false escalations, review latency; stress Never expose account identifiers or assume anomaly score establishes fraud.; compare Graph consistency and calibrated anomaly triage only if justified.
5. Stop if 100% seeded unapproved changes blocked in fixtures; ≥25% fewer benign escalations; no release action is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.
