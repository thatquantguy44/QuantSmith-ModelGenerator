---
name: owner-mandate-effective-drift
description: "Research Beneficial-Owner Lending Mandate Effective-Date Drift with point-in-time evidence and falsifiable evaluation."
---
# Skill — A05 — Beneficial-Owner Lending Mandate Effective-Date Drift
Trigger: Signed mandate amendments may change whether already-open or new loans remain permitted, and operations may apply the wrong version.
Prerequisites: source rights, decision clock, approved constraints and schema (mandate version, signed/received/effective timestamps, rule scope, grandfather flag, loan origination and status).
1. Verify Evaluate at origination and every effective rule transition using only received signed versions; future effective amendments are not retroactive. and archive source/vintage.
2. Generate future-dated restriction with grandfathered legacy loan; ambiguous exception; record expected negative outcome.
3. Build Latest mandate snapshot applied to all loans with matched costs; implement Bitemporal rules and transition replay only after baseline gate.
4. Evaluate seeded violation recall, false flags, rule provenance completeness; stress Text is not legal approval; missing grandfather clause means escalation.; compare SMT counterexample generation and differential policy testing only if justified.
5. Stop if 100% seeded unauthorized cases detected; ≥25% fewer false flags; every decision cites rule version is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.
