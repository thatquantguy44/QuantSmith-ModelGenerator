# SPEC — Euro Sovereign Greenium Liquidity-Matched Twin Curve
B — Domestic/global quant | Germany/France euro rates | ID 14
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Decision and H1
Observed green bond spreads conflate green preference with coupon, duration and liquidity. Evaluate relative-value hedge only after matching conventional sovereign twins. Liquidity-adjusted twin model reduces heldout spread forecast RMSE 10% versus raw yield gap.
H0: no material improvement against nearest-maturity conventional bond yield difference at equal feasible cost/risk.
## Formulation
`g=y_green−Σw_j y_j; yields bp, w≥0,sum w=1, matched DV01/key-rate exposures within tolerance; hedge costs and bid/ask included.`
## Data contract
bond issuance terms, point-in-time quotes and sizes, liquidity, matched universe; decision after synchronized executable quotes. Required metadata: source_id, entity/instrument ID, effective_at, published_at, received_at, available_at=max(publication, authorized receipt), vintage_id, unit, license. Unknown time => quarantine.
## Requirements
- REQ-01 reconstruct decision-time states from specified input.
- REQ-02 implement nearest-maturity conventional bond yield difference with feasible costs.
- REQ-03 implement duration/key-rate constrained matching regression and compare state-space liquidity and clientele decomposition only after baseline.
- REQ-04 evaluate ≥10% lower holdout RMSE and positive after-cost paper value before execution.
- NFR-01 deterministic replay, versioned units, no future joins.
- NFR-02 no unauthorized data/actions; abstain on invalid permissions.
## Acceptance
AC-01 fixture missing twin, stale bid or mismatch duration rejected or handled as specified; AC-02 comparator independently reproduces economics; AC-03 heldout gate ≥10% lower holdout RMSE and positive after-cost paper value before execution; AC-04 complete evidence and no rights breach. Threat: selection and liquidity confounding; greenium not causal without identification. Hypothetical 24-month total project expenditure $140k (engineering, data, maintenance); annual incremental benefit $100k net of direct implementation/execution frictions; launch delay 6 months. Driver: $50m eligible hedged exposure × 20 bp annual net. Net ROI=(annual benefit×(24−delay)/12−cost)/cost=+7.1%; at half benefit -46.4%; at zero benefit −100%; annual break-even $93.3k. Assumptions not empirical; no guarantee of capacity, adoption, executable prices or benefit. Do not aggregate overlapping savings.
