# Handoff — Spin-Off Loan Multi-Asset Entitlement Ledger
**QMG-20261218-01 | A — Securities finance | US equities | draft design, not implemented**

**Status:** documentation only; no implementation, tests, training, dependency lock, actual data or ROI validation. Owner unassigned. First task: verify loan_id,event_id,asset,record date,ratio,settlement IDs; use accepted announcement versions known by decision, never final fractional price before release and construct a minimal synthetic fixture for parent-only quantity reconciliation.

**BLOCKED:** corporate-action and identifier history access unverified; approved agreement and delivery records requires permission. custodian distribution need not equal contractual borrower obligation. Novelty screen: Prior stock split adjusts one quantity; this creates multiple child obligations. Conceptual comparison only.

Preserve source versions, decision clock, holdout, seed, code/config hashes and solver tolerance. No private records in this public repo. Illustrative only, not measured: 24-month project expenditure $110k (engineering, data, maintenance); annual operating benefit $125k net of incremental execution costs, assumed after 4 months. Driver: 1,000 avoided exceptions × $125 net annually. ROI=(B*(24-d)/12−C)/C=+89.4%; 50% benefit=-5.3%; zero benefit=−100%; break-even annual benefit $66.0k. No double counting; actual capacity/adoption/costs unverified.
