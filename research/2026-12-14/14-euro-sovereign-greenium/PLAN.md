# PLAN — Euro Sovereign Greenium Liquidity-Matched Twin Curve
B — Domestic/global quant | Germany/France euro rates | ID 14
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed euro_sovereign_greenium features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: bond issuance terms, point-in-time quotes and sizes, liquidity, matched universe; decision after synchronized executable quotes.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline nearest-maturity conventional bond yield difference; candidate duration/key-rate constrained matching regression; advanced state-space liquidity and clientele decomposition. Compare same decision universe, costs and constraints. g=y_green−Σw_j y_j; yields bp, w≥0,sum w=1, matched DV01/key-rate exposures within tolerance; hedge costs and bid/ask included.
## Controls
Stress selection and liquidity confounding; greenium not causal without identification. Fixture: missing twin, stale bid or mismatch duration. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. medium-high/medium.
