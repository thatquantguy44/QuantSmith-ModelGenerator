---
name: disaster-insurer-earnings-jump
description: "Design and evaluate Declared Disaster Exposure and Property Insurer Earnings Jump Risk using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to set research alerts and earnings-event risk budgets for insurers with disclosed geographic exposures.

1. Read SPEC/SOURCES and identify insurer × state × declaration vintage × reporting period; inventory approved FEMA declarations/assistance, insurer disclosed geographic premiums, reported catastrophe loss and announcement times, options prices if licensed.
2. Enforce Use first publication snapshot, not incident date; hold exposure weights from pre-event filing; label outcomes only after insurer report. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Zero exposure state, amendment lag, duplicate declaration, severity absent, delisted insurer; verify economic and temporal invariants.
4. Build Nationwide event count plus trailing loss ratio; test against synthetic cost scenario and feasible decisions.
5. Fit Exposure-weighted hierarchical event classifier on train only; compare Partial identification of unknown regional exposure plus severity covariates when approved only on preregistered validation.
6. Score Brier, calibration, tail earnings error, option hedge economics on untouched holdout; apply 10% Brier improvement; no declaration-to-insured-loss causal assumption; no trading claim without quotes. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
