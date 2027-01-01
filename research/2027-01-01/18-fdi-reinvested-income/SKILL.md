# SKILL — FDI reinvested earnings versus cash-transfer proxy
B — Domestic/global quant | Global EM FX and sovereign credit | 18 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: fdi-bridge-research
description: Research FDI reinvested earnings versus cash-transfer proxy with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: IMF BOP dataset contains financial and primary-income accounts; component coverage must be checked.
2. Freeze country, BOP_component, directional_basis, sign, observed_period, release_ts, reserves, FX; After national or IMF publication, whichever source actually used; record revision vintages.
3. Manually solve one synthetic example using F^{adj}=F^{DI}−RE^{DI} on identical sign, direction, period and scope; RE reinvestment component. Adjusted series still includes noncash items, not actual settlement. Fit Qτ(FX stress)=α+β Fadj/reserves+γX.; include zero/missing and boundary cases.
4. Fit/replay Headline FDI and lagged FX risk, then Vintage component bridge and quantile panel; compare at identical capacity and friction.
5. Attack Mixing asset/liability and directional basis; revisions; survivor countries; cash-flow overclaim; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 10% lower next-quarter tail pinball loss across country holdouts; exact component reconciliation.
