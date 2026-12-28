---
name: india-rbi-forward-maturity-wall
description: Evaluate india rbi forward fx maturity-wall and hedge risk with point-in-time inputs and explicit falsification.
---

# India RBI forward FX maturity-wall and hedge risk

Q27-12 | B — Domestic & Global Markets | India INR and local rates

1. Resolve decision and units: z_t=(S_short,<=1m - S_long,<=1m)/max(reserves_t,epsilon); Q_tau(|r_INR,t+h|)=a+b*z_t+c*X_t; S USD forward sale/purchase stocks (positive magnitudes), reserves in USD, r INR return; do not equate net forward stock with imminent cash settlement.
2. Load public references; document RBI describes monthly outstanding forward maturity buckets; actual execution/roll dates unavailable. and never substitute aggregates for missing granular labels.
3. Freeze cutoff: At monthly bulletin publication, not reference month-end; daily hold-last-vintage features.
4. Build Lagged INR volatility, spot intervention and rates, then Release-aligned quantile panel/time-series model; optional State-space maturity roll-down with unknown new trades bounded.
5. Replay A large long forward position must reverse the signed pressure measure, not be treated as sale. and check Intervention endogeneity, revised data and sign/maturity mismatches.
6. Apply gate 10% lower one-month tail pinball loss; cost-adjusted hedge RMSE improvement without higher gross exposure. Return evidence manifest, metrics, costs, failed tests and abstentions. Do not declare deployment or benefits. BLOCKED: implementation and rights.
