# SKILL — Collateral FX payment-versus-payment principal window
A — Securities finance | Global cross-currency SFT | 02 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: principal-window-research
description: Research Collateral FX payment-versus-payment principal window with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: BIS article explains principal settlement risk; not SFT-level logs.
2. Freeze conversion_id, currency_pair, route, irrevocable_pay_at, final_receipt_at, amount, fee; Decision before instruction cutoff; final receipts are labels, not features.
3. Manually solve one synthetic example using min_x sum_j x_j(c_j+λ E[∫ P_j(t)dt]); x binary, one route per eligible conversion, P unsettled paid principal after irrevocable outflow before receipt, c execution fee; deadlines, currencies and liquidity constraints.; include zero/missing and boundary cases.
4. Fit/replay Cheapest eligible FX route, then Timestamped principal-exposure ledger and route comparison; compare at identical capacity and friction.
5. Attack Using instruction time as finality; assuming all pairs PvP eligible; matched sample selection; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 15% lower exposure dollar-hours at ≤2% execution-cost increase; zero unauthorized routes.
