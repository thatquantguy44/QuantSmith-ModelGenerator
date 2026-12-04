---
name: hedge-fund-funding-concentration-bounds
description: "Design and evaluate Hedge-Fund Financing Concentration Partial-Identification Monitor using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to flag periods when aggregate funding vulnerability bounds widen enough to warrant scenario review.

1. Read SPEC/SOURCES and identify public release vintage × aggregate segment × quarter/month; inventory approved OFR Form PF aggregate leverage/counterparty metrics, SCOOS credit terms, sponsored repo aggregates, stress target.
2. Enforce Only monthly/quarterly public release vintage; no bilateral reconstruction or current-position claims. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Two latent allocations with same marginals; wide-bound negative control; missing segment; verify economic and temporal invariants.
4. Build Trailing aggregate gross leverage percentile; test against synthetic cost scenario and feasible decisions.
5. Fit Linear/conic partial-identification bounds and stress flag on train only; compare Distributionally robust correlated funding scenarios with break detection only on preregistered validation.
6. Score Stress recall at fixed false alarm rate, bound width, calibration, lead time on untouched holdout; apply 10pp better stress recall at same alert rate over independent holdout episodes or classify inconclusive; no point exposures. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
