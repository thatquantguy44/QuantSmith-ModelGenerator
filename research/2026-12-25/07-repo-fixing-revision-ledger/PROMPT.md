# 07 — Repo benchmark same-day revision reconciliation

Category: A — Securities finance | Geography: US floating repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research Repo benchmark same-day revision reconciliation in US floating repo. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify Delta A=sum_d N_d alpha_d (r_final,d-r_used,d) 1{contract permits revision}; N principal, alpha year fraction, r versioned rate; final selection follows contract and timestamp, not always latest.. Build overwrite fixing with latest observation before bitemporal decimal rate revision ledger; test revision after cutoff; contract first-fixing-only; duplicate revision event; treat final-vintage overwrite, missing original snapshots, revisions after invoice lock as an explicit threat. Decision clock: first publication then authorized revision window; replay as-of invoice cutoff. Report 100% seeded prohibited revisions detected; 20% lower verified adjustment costs, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use 600 avoided adjustments × $125 net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
