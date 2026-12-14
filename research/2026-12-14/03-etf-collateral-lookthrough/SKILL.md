---
name: etf-collateral-lookthrough
description: "Research procedure for ETF Collateral Look-Through Issuer Concentration"
---
# SKILL — ETF Collateral Look-Through Issuer Concentration
A — Securities finance | US and European noncash collateral | ID 03
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Evaluate collateral concentration subject to contractual look-through rules.
1. Confirm hypothesis and authorized clock/fields: fund holding vintage and disclosure time, collateral lots, issuer mapping, approved limits; decide before acceptance; stale holdings remain intervals..
2. Register sources and units; build fixture two ETFs share issuer; unknown residual all in capped issuer.
3. Calculate X_j=Σ_i v_i w_ij; v=USD collateral value, w=issuer weight; enforce X_j≤L_j when agreement requires; uncertain weights in bounded simplex; report worst-case X_j.
4. Reproduce direct instrument issuer classification; implement sparse exposure matrix with missing-weight bounds; ablate robust linear program across uncertain holdings.
5. Evaluate 100% seeded breach recall; ≥15% fewer false positives; reconcile weights; stress fund holdings lag, derivatives and cash complicate look-through; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.
