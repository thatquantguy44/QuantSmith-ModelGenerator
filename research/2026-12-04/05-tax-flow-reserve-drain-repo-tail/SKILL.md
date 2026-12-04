---
name: tax-flow-reserve-drain-repo-tail
description: "Design and evaluate Treasury Tax-Flow Reserve Drain and Repo Tail Alerts using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to adjust next-session funding contingency buffer after public cash-flow surprises.

1. Read SPEC/SOURCES and identify publication event × next eligible session; inventory approved Daily TGA receipts/outlays, H.4.1 reserve vintages, OFR repo rates, policy/calendar controls, bid/ask proxy.
2. Enforce DTS ordinarily next-business-day by 16:00 ET; H.4.1 Thursday afternoon; OFR cleared/tri-party lags; next available session only. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Shift release forward illegally and require rejection; holiday lag; placebo unrelated cash categories; verify economic and temporal invariants.
4. Build Calendar dummy plus lagged spread quantile; test against synthetic cost scenario and feasible decisions.
5. Fit Quantile regression with flow surprise relative to rolling seasonal expectation on train only; compare Mixed-frequency state-space quantile model with structural breaks only on preregistered validation.
6. Score Pinball loss, coverage, false alarms, economic contingency cost on untouched holdout; apply 10% lower held-out pinball loss and coverage within ±3 percentage points; risk alert only if tradability unverified. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
