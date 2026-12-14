---
name: canada-lumber-builder-margin
description: "Research procedure for Canadian Lumber Producer Price Pass-Through to US Builders"
---
# SKILL — Canadian Lumber Producer Price Pass-Through to US Builders
B — Domestic/global quant | Canada/US equities and lumber | ID 20
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Estimate lagged input price pass-through and hedge budget for builders.
1. Confirm hypothesis and authorized clock/fields: StatCan monthly IPPI vintages, US builder filings/contract inputs, FX and lumber quotes; decision after release and before earnings..
2. Register sources and units; build fixture index base change and CAD conversion orientation.
3. Calculate ΔGM_i=α_i+Σ_l β_l e_i Δlog(P_{t-l}·FX_{t-l})+γX; P=CAD index proxy, FX=USD/CAD, e=predetermined input exposure; fixed index units, β calibrated; no presumed hedge access.
4. Reproduce spot lumber price change and prior margin; implement distributed lag with firm exposure; ablate partial identification of contract pass-through and regime change.
5. Evaluate ≥10% margin MAE improvement with holdout issuer coverage≥70%; stress index broad product mix, tariffs and contract timing confound causality; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.
