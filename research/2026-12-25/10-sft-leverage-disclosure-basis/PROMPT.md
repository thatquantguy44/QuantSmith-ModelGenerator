# 10 — SFT leverage disclosure measurement-basis normalization

Category: A — Securities finance | Geography: Global bank balance sheets

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research SFT leverage disclosure measurement-basis normalization in Global bank balance sheets. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify D_i=E_i/A_i where E SFT leverage exposure, A comparable total leverage exposure; compare changes only within identical reporting basis and scope, else use [L,U] if independently disclosed; never infer daily data from snapshots.. Build rank raw disclosed SFT exposure ratios before evidence-backed basis classification and matched panel; test quarter-end switches to averaging; unchanged economics with changed convention; treat mixing jurisdictions, retroactive reporting bases, missing banks as an explicit threat. Decision clock: quarterly after actual publication; no backfill of changed basis. Report 98% basis extraction precision; 20% fewer adjudicated false rank changes; no invented daily exposure, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use 700 avoided reviews × $100 net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
