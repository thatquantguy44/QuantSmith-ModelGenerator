# 20 — Panama Canal advance-slot option and freight exposure

Category: B — Domestic/global quant | Geography: Global shipping and commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research Panama Canal advance-slot option and freight exposure in Global shipping and commodities. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify min_a E[p_a + k T_a + fuel_a + penalty_a] subject a in eligible booking/wait/reroute choices; p reservation fee, k daily vessel cost, T elapsed days, fuel/penalty USD; respect draft and arrival windows.. Build always regular booking or wait before scenario discrete-choice cost model; test unavailable slot, drought restriction, missed arrival window; treat hindsight auction award, selection of completed voyages, route eligibility as an explicit threat. Decision clock: at booking decision; only published slot availability, not future realized waits. Report 10% lower simulated voyage cost at equal deadline performance; validate wait quantiles, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use 400 eligible voyages × $175 modeled net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
