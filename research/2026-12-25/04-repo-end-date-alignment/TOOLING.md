# 04 — Repo end-date alignment netting value

Category: A — Securities finance | Geography: US cleared Treasury repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Proposed Python 3.11 environment: Polars for eligible quotes, signed settlement legs, clearing acceptance, maturity alternatives, cash needs and movement fees normalization, DuckDB/Arrow for vintage materialization, NumPy/SciPy for numerical checks, statsmodels/scikit-learn for baseline and candidate; Hypothesis for negative fixtures. pytest for opposite legs on different dates cannot net; no feasible alternative. Adapter contract fetch(manifest, as_of) -> typed rows; fit(train, seed) -> versioned model; evaluate(holdout, model, baseline) -> metrics and hard violations. No external write APIs. Pin exact direct/transitive versions with uv lock and hashes after clean build/license review; none pinned or tested yet. BLOCKED until sample schema and approved access; only design interfaces.
