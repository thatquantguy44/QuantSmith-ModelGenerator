# SKILL — Korea contract-asset conversion and cash realization
B — Domestic/global quant | Korean industrial equities | 12 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: contract-assets-research
description: Research Korea contract-asset conversion and cash realization with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: OpenDART original XML and financial statements; detailed rollforwards may be unavailable.
2. Freeze corp_code, disclosure_receipt, contract_asset, transfers, impairment, cashflow, consolidated_scope; After original DART disclosure; use original receipt, not regenerated bulk snapshot.
3. Manually solve one synthetic example using CA_t=CA_{t−1}+U_t−B_t−I_t+u_t; CA contract assets, U unbilled earned revenue, B transfers to receivables, I impairment, u other changes; cash target separate; B≥0 when observable.; include zero/missing and boundary cases.
4. Fit/replay Lagged revenue and receivables growth, then Evidence-backed contract-asset bridge and panel model; compare at identical capacity and friction.
5. Attack Revisions; confusing billing with cash; survivorship of contractors; KRW units; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 10% lower next-four-quarter cash conversion MAE; 98% evidence precision.
