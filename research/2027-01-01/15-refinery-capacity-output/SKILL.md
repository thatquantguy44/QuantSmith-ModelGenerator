# SKILL — US refinery capacity denominator and product-yield risk
B — Domestic/global quant | US energy commodities and equities | 15 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: refinery-yield-research
description: Research US refinery capacity denominator and product-yield risk with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: EIA Oct 22 analysis notes high 2026 utilization despite lower capacity; WPSR inputs and production.
2. Freeze PADD, capacity_vintage, utilization, input_bpd, product_output, publication_ts; At EIA weekly release; capacity vintage frozen; no future maintenance reports.
3. Manually solve one synthetic example using Q_{p,t}=K_t u_t y_{p,t}; K operable capacity barrels/day, u comparable utilization, y product yield; account for processing gains, product aggregation and unit conversions, no forced sum-to-one; forecast product supply.; include zero/missing and boundary cases.
4. Fit/replay Utilization-only seasonal regression, then Capacity × utilization × yield bridge; compare at identical capacity and friction.
5. Attack Latest capacity denominator, future output, processing gain mishandling; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 10% lower four-week distillate output MAE; secondary crack hedge only after cost test.
