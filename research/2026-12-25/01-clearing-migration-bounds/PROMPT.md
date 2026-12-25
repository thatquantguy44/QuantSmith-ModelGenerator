# 01 — Cleared repo adoption versus genuine migration

Category: A — Securities finance | Geography: US Treasury repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research Cleared repo adoption versus genuine migration in US Treasury repo. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify M in [max(0,C1-C0-G), min(C1,U0)] under no cleared exits, where C is comparable cleared turnover, U0 initial uncleared turnover, G upper bound on new cleared flow; relax no-exit assumption in sensitivity.. Build trailing cleared share before interval accounting + constrained panel; test No migration with identical observed turnover increase; incompatible gross/net definitions; treat double-counted matched legs; inconsistent ADV denominators; unknown entry as an explicit threat. Decision clock: monthly after actual report publication; predict next-month cleared share. Report 10% lower next-month share MAE; 90% synthetic migration-bound coverage; do not identify participants, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use 1000 annual capacity reviews × $100 net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
