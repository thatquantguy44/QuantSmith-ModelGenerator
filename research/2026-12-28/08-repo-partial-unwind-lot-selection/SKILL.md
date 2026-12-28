---
name: repo-partial-unwind-lot-selection
description: Evaluate repo partial unwind lot selection and remaining economics with point-in-time inputs and explicit falsification.
---

# Repo partial unwind lot selection and remaining economics

Q27-08 | A — Securities Finance | US and European bilateral repo

1. Resolve decision and units: min sum_j x_j (k_j + PV_j); sum x_j=Q; 0<=x_j<=q_j; x_j lot quantity closed, q_j open quantity, k_j authorized unwind fee, PV_j signed difference in remaining financing cost versus replacement on common horizon. Fixed allocation if agreement requires it; no unauthorized netting.
2. Load public references; document Public repo and security metadata only; no partial-close confirmations. and never substitute aggregates for missing granular labels.
3. Freeze cutoff: Before authorized unwind acceptance with then-open balances; confirm actual closure after execution.
4. Build FIFO within approved eligible lots, then Lot-level linear or integer cost allocation; optional Rolling stochastic lot selection with replacement rates and inventory restrictions.
5. Replay Two same-CUSIP lots have different rate/maturity; mandatory FIFO overrides apparent cheaper close. and check Latest balance overwrite, comparing unequal maturities, or treating booked closure as settled.
6. Apply gate 5% lower modeled unwind economic cost; zero lot over-closure or unauthorized matching. Return evidence manifest, metrics, costs, failed tests and abstentions. Do not declare deployment or benefits. BLOCKED: implementation and rights.
