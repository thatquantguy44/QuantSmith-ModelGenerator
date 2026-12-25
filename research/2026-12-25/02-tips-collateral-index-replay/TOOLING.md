# 02 — TIPS collateral index-ratio convention replay

Category: A — Securities finance | Geography: US Treasury collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Proposed Python 3.11 environment: Polars for CUSIP, ratio schedule/vintage, clean price, accrual convention, haircut, independent reference mark normalization, DuckDB/Arrow for vintage materialization, NumPy/SciPy for numerical checks, stdlib decimal for exact financial arithmetic; Hypothesis for property testing. pytest for I=1.25 and adjusted price input; deflation ratio below 1. Adapter contract fetch(manifest, as_of) -> typed rows; fit(train, seed) -> versioned model; evaluate(holdout, model, baseline) -> metrics and hard violations. No external write APIs. Pin exact direct/transitive versions with uv lock and hashes after clean build/license review; none pinned or tested yet. BLOCKED until sample schema and approved access; only design interfaces.
