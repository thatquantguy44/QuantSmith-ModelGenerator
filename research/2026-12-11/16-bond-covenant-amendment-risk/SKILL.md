---
name: bond-covenant-amendment-risk
description: "Research workflow for US Corporate Bond Covenant Amendment Risk; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Bond indenture amendments can change creditor protections without changes in headline leverage ratios.
1. Read SPEC and SOURCES; verify issuer × issue × indenture version: executed/amended documents, filing timestamps, approved clause taxonomy, credit events. 2. Apply clock: At filed amendment timestamp and independently approved mapping; future agreement or outcome excluded. 3. Build deterministic fixture and Rating/leverage logistic. 4. Run proposed Clause-difference extraction + hierarchical hazard only after baseline parity. 5. Challenge Amendments endogenous to distress; missing exhibits and applicability, legal uncertainty; avoid causal claim. 6. Evaluate Brier, calibration, ≥98% clause evidence precision; ≥10% Brier gain and no unsupported clause classification. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Competing-risk survival with partial identification of ambiguous clauses. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
