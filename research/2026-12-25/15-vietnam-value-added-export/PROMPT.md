# 15 — Vietnam domestic value-added export exposure

Category: B — Domestic/global quant | Geography: Vietnam/Asian macro and equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research Vietnam domestic value-added export exposure in Vietnam/Asian macro and equities. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify DVA_t=sum_s e_st theta_s,v; e sector gross exports, theta latest then-known domestic value-added share in [0,1]; scenario intervals for stale theta; no firm-level inference from country shares.. Build gross export growth before fixed-vintage value-added weighted export panel; test gross exports rise with lower domestic share; missing sector mapping; treat using newest TiVA historically, sector mapping changes, reexports misclassified as an explicit threat. Decision clock: after monthly exports with latest published TiVA only; quarterly output forecast. Report 10% lower industrial value-added growth MAE; sensitivity to stale weights, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use $100m monitored regional exposure × 7 bp assumed net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
