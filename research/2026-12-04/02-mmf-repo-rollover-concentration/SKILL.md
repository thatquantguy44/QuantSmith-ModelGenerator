---
name: mmf-repo-rollover-concentration
description: "Design and evaluate Money-Fund Repo Counterparty Rollover Concentration using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to diversify funding sources and prearrange replacement capacity before concentrated external maturities.

1. Read SPEC/SOURCES and identify fund series × repo counterparty × disclosed maturity bucket × filing vintage; inventory approved N-MFP repo holdings, fund family, reported counterparty, maturity, collateral category, fund assets and release timestamp.
2. Enforce Use first public accession or later bulk download timestamp; monthly planning only, no real-time rollover prediction. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Treat missing family as unknown; simulate same gross maturity with two different concentrations; remove overlapping funds; verify economic and temporal invariants.
4. Build Total maturing reported repo dollars by bucket; test against synthetic cost scenario and feasible decisions.
5. Fit Family-clustered rollover regression plus concentration stress on train only; compare Hierarchical correlated withdrawal simulator with robust bounds for unidentified affiliations only on preregistered validation.
6. Score Contraction forecast MAE, concentration, replacement liquidity cost, coverage on untouched holdout; apply 10% MAE improvement; 90% nominal stress interval coverage checked; no unsupported fund-level renewal prediction. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
