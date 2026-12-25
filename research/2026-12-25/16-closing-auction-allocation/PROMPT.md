# 16 — US closing auction imbalance-aware execution allocation

Category: B — Domestic/global quant | Geography: US equities microstructure

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research US closing auction imbalance-aware execution allocation in US equities microstructure. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify min_x E[C_pre(Q-x)+C_cross(x)+k unfilled] + lambda ES(loss); Q signed order size, x auction allocation same sign with |x|<=|Q|, participation and deadlines enforced; model impact and fill separately.. Build fixed percentage auction allocation before constrained quantile impact model; test late message, halt, no auction fill; treat future imbalance updates, assuming own order has no impact, selection of filled orders as an explicit threat. Decision clock: only messages known before venue-specific submission cutoff; no final cross price as feature. Report 5% lower all-in implementation shortfall; fill noninferiority within 2pp, no cutoff breaches, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use $500m annual eligible executed notional × 2 bp net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
