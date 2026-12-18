# Handoff — Stock Compensation Net Dilution versus Buyback Offset
**QMG-20261218-11 | B — Domestic/global quantitative research | US equities | draft design, not implemented**

**Status:** documentation only; no implementation, tests, training, dependency lock, actual data or ROI validation. Owner unassigned. First task: verify issuer,accession,period,end shares,repurchased shares,award settlement,split factor; accepted filing before next-session decision, preserve restatements and construct a minimal synthetic fixture for buyback yield and lagged share growth.

**BLOCKED:** point-in-time shares, delisted returns, corporate actions access unverified; optional authorized portfolio exposure requires permission. SBC expense not shares; weighted-average versus endpoint distinction. Novelty screen: ATM dilution targets external issuance, not employee compensation offset. Conceptual comparison only.

Preserve source versions, decision clock, holdout, seed, code/config hashes and solver tolerance. No private records in this public repo. Illustrative only, not measured: 24-month project expenditure $115k (engineering, data, maintenance); annual operating benefit $125k net of incremental execution costs, assumed after 4 months. Driver: $250m monitored equity × 5bp assumed annual net decision value. ROI=(B*(24-d)/12−C)/C=+81.2%; 50% benefit=-9.4%; zero benefit=−100%; break-even annual benefit $69.0k. No double counting; actual capacity/adoption/costs unverified.
