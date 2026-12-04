---
name: 13f-ownership-exit-sensitivity
description: "Design and evaluate 13F Reported Ownership Crowding and Liquidity Exit Sensitivity using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to size liquidity-risk budgets for crowded long holdings after disclosures become public.

1. Read SPEC/SOURCES and identify manager × security × accession × public time; inventory approved 13F original/amended holdings, CUSIP/issuer, corporate actions, manager reporting relationships, market spreads/ADV and delistings.
2. Enforce Actual accession dissemination; quarter-end holdings not immediately public; no inferred current shorts; freeze latest available report. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Same gross ownership different overlap, confidential omission, stale amendment, delisted issue; verify economic and temporal invariants.
4. Build Institutional ownership share and ADV; test against synthetic cost scenario and feasible decisions.
5. Fit Sparse overlap graph with stale-vintage confidence weights on train only; compare Dynamic low-rank ownership overlap and stress propagation bounds only on preregistered validation.
6. Score Tail loss pinball, market impact prediction, calibration, capacity on untouched holdout; apply 10% lower tail pinball loss after lag controls; no causal forced-sale claim; net risk utility nonnegative. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
