# 05 — Dual-class equity relative borrow scarcity

Category: A — Securities finance | Geography: US equity lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research Dual-class equity relative borrow scarcity in US equity lending. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify g_it=log(P_A/P_B)-v_it; g_{t+5}=alpha+beta(f_A-f_B)_t+gamma X_t+e; v is predetermined rights/ratio adjustment, f annual fees, X liquidity and voting-event controls; no cross-class delivery unless authorized.. Build lagged rights-adjusted price gap and liquidity before paired fixed-effects regression; test nonfungible classes; issuer conversion announced after decision; treat merger class conversion, current-only share class universe, short interest as borrow volume as an explicit threat. Decision clock: after recorded fee/price availability before next session. Report 10% lower five-day gap MAE; sign stability in issuer holdout; no causal claim without exogenous supply, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use $100m eligible relative-value risk × 8 bp assumed net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
