---
name: euro-sovereign-greenium
description: "Research procedure for Euro Sovereign Greenium Liquidity-Matched Twin Curve"
---
# SKILL — Euro Sovereign Greenium Liquidity-Matched Twin Curve
B — Domestic/global quant | Germany/France euro rates | ID 14
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Evaluate relative-value hedge only after matching conventional sovereign twins.
1. Confirm hypothesis and authorized clock/fields: bond issuance terms, point-in-time quotes and sizes, liquidity, matched universe; decision after synchronized executable quotes..
2. Register sources and units; build fixture missing twin, stale bid or mismatch duration.
3. Calculate g=y_green−Σw_j y_j; yields bp, w≥0,sum w=1, matched DV01/key-rate exposures within tolerance; hedge costs and bid/ask included.
4. Reproduce nearest-maturity conventional bond yield difference; implement duration/key-rate constrained matching regression; ablate state-space liquidity and clientele decomposition.
5. Evaluate ≥10% lower holdout RMSE and positive after-cost paper value before execution; stress selection and liquidity confounding; greenium not causal without identification; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.
