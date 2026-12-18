# Handoff — Margin Minimum Transfer Amount Residual Risk
**QMG-20261218-06 | A — Securities finance | US/EU bilateral SFT | draft design, not implemented**

**Status:** documentation only; no implementation, tests, training, dependency lock, actual data or ROI validation. Owner unassigned. First task: verify agreement,threshold,MTA,rounding,marks,call and settlement timestamps; approved version only, pending call not settled and construct a minimal synthetic fixture for call whenever eligible threshold reached.

**BLOCKED:** marks and margin services access unverified; approved agreement/call events requires permission. contract rules differ; no discretionary delay of required calls. Novelty screen: Not haircut hysteresis or quotation semantics: exposure residual discretization. Conceptual comparison only.

Preserve source versions, decision clock, holdout, seed, code/config hashes and solver tolerance. No private records in this public repo. Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 5 months. Driver: 950 net avoided discretionary manual actions × $100 annually. ROI=(B*(24-d)/12−C)/C=+25.3%; 50% benefit=-37.3%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.
