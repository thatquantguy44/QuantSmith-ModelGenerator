# 06 — Callable bond collateral early-redemption risk

Category: A — Securities finance | Geography: US/Asian corporate repo collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Proposed Python 3.11 environment: Polars for call schedules, notice timestamps, bond prices, eligible inventory, scenario issuer call probability normalization, DuckDB/Arrow for vintage materialization, NumPy/SciPy for numerical checks, statsmodels/scikit-learn for baseline and candidate; Hypothesis for negative fixtures. pytest for callable but not called; notice cancelled; ineligible cash. Adapter contract fetch(manifest, as_of) -> typed rows; fit(train, seed) -> versioned model; evaluate(holdout, model, baseline) -> metrics and hard violations. No external write APIs. Pin exact direct/transitive versions with uv lock and hashes after clean build/license review; none pinned or tested yet. BLOCKED until sample schema and approved access; only design interfaces.
