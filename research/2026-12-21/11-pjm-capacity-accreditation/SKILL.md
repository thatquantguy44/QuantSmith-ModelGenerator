---
name: pjm-capacity-accreditation
description: Research pjm capacity accreditation with point-in-time evidence and falsification.
---

# 11 — PJM Capacity Accreditation and Generator Earnings Exposure

**B — Domestic/global quant | US power equities and credit | Priority 97/100 | Proposal only**

Trigger when analyst requests PJM Capacity Accreditation and Generator Earnings Exposure. Require {decision_at, universe, approved_sources, rights, horizon, cost_config}. (1) Validate plant_id, zone, accreditation, delivery_year, auction price, commitment evidence, filing acceptance time against schema and clock: Freeze public preauction inputs Dec 21; Dec 22 after 4pm ET scheduled result excluded. Only apply to future delivery year, never current revenue. (2) Compute R_i=sum_z MW_i,z^accredited × price_z(USD/MW-day) × eligible days × committed_fraction minus penalties; constrain committed MW<=accredited MW; unknown commitments produce bounds. Compare changes to reported segment revenue, not aggregate equity returns. (3) compare Nameplate MW × zonal clearing price and Accreditation-adjusted revenue bridge, challenger Scenario optimization of performance penalties, hedges and resource retirements. (4) Run Auction result leak, missing award, nameplate/accredited mix, double count contracts; assess Revenue MAE, interval coverage, mapping precision>=98%. (5) Report evidence, constraints, scenario economics and go/no-go: Accredited-capacity scenarios improve next-year contracted capacity revenue MAE by 10% over nameplate MW × zonal price. Missing fields/permissions => BLOCKED; never guess or execute. Outputs: manifest.json, hypothesis.md, evaluation.md, evidence.jsonl (proposed, not created).
