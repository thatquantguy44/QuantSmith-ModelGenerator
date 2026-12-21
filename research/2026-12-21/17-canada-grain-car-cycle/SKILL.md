---
name: canada-grain-car-cycle
description: Research canada grain car cycle with point-in-time evidence and falsification.
---

# 17 — Canadian Grain Rail Car-Cycle Congestion and Prairie Basis

**B — Domestic/global quant | Canada grain / rail equities | Priority 91/100 | Proposal only**

Trigger when analyst requests Canadian Grain Rail Car-Cycle Congestion and Prairie Basis. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate crop_week, reported car cycles, cars in service or proxy, load factor, shipments, stocks, regional cash prices against schema and clock: Use published weekly/monthly reports; Dec 16 week 18 release is eligible; never interpolate unpublished weeks backward. (2) Compute K_t=N_t q/T_t tonnes/day, N available cars, q tonnes/car, T cycle days; slack G_t=max(0,D_t-K_t). Regress basis on lagged G and storage/price controls; bound K if N or q unavailable; no inference of shipment availability from allocated cars alone. (3) compare Seasonal basis and regional inventory model and Physical throughput proxy and error correction, challenger Queueing/state-space model with uncertain available fleet. (4) Run Weather disruption, double-counted cars, cycle zero, crop-year rollover; assess MAE, directional basis error, regime robustness, net hedge costs. (5) Report evidence, constraints, scenario economics and go/no-go: Car-cycle-derived throughput pressure improves next-month prairie cash-to-futures basis MAE by 10% versus inventory/seasonality. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).
