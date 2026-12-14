---
name: custody-fragmentation-shadow-price
description: "Research procedure for Custody Account Inventory Fragmentation Shadow Price"
---
# SKILL — Custody Account Inventory Fragmentation Shadow Price
A — Securities finance | US and EU custody | ID 02
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Decide whether to preposition holdings across authorized same-market accounts.
1. Confirm hypothesis and authorized clock/fields: account/security balance, permitted transfer path, cutoff, settlement confirmation and obligation; as-of before daily transfer window..
2. Register sources and units; build fixture same CUSIP in segregated account; late transfer.
3. Calculate min Σ_ab k_ab x_ab + Σ_b p_b u_b; x=shares moved, u=unmet shares, k/p=USD per share; balances plus inflows−outflows≥0, transfers only approved and settled by cutoff.
4. Reproduce aggregate security FIFO with reactive transfer; implement time-expanded min-cost flow; ablate robust multi-period flow with uncertain settlement duration.
5. Evaluate ≥10% net cost reduction; no unauthorized transfers or new misses; stress account segregation and collateral rights cannot be inferred; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.
