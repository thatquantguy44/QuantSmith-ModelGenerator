# SKILL — Brazil earmarked credit and bank monetary pass-through
B — Domestic/global quant | Brazil bank equities and rates | 20 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: earmarked-beta-research
description: Research Brazil earmarked credit and bank monetary pass-through with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: BCB earmarked new-credit rate series is value-weighted; bank book breakdown separately needed.
2. Freeze bank_id, credit_type, outstanding_balance, origination_rate, liability_mix, release_ts, NII; At actual BCB data and issuer disclosure release; never use future Selic decisions.
3. Manually solve one synthetic example using ΔNII_i≈Σ_k A_ik β_k ΔSelic Δ−Σ_l L_il γ_l ΔSelic Δ; A/L comparable asset/liability balances, β/γ pass-through estimated only on past releases, Δ horizon year fraction; isolate origination mix from outstanding book repricing.; include zero/missing and boundary cases.
4. Fit/replay Single bank-wide policy-rate beta, then Segmented distributed lag with fixed exposure weights; compare at identical capacity and friction.
5. Attack Origination rate not portfolio yield; composition effects; missing exited banks; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 10% lower next-quarter bank NII MAE; stable out-of-bank and policy-regime holdouts.
