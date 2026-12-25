# 12 — UK RPI reform liability hedge basis

Category: B — Domestic/global quant | Geography: UK rates and inflation derivatives

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Proposed Python 3.11 environment: Polars for DMO index-linked cash flows, ONS RPI/CPIH releases, liability index definition, reform announcement history, hedge quotes normalization, DuckDB/Arrow for vintage materialization, NumPy/SciPy for numerical checks, CVXPY/HiGHS for constrained model; validate solver tolerances. pytest for 8-month vs 3-month lag; CPI-linked liability; reform scenario shift. Adapter contract fetch(manifest, as_of) -> typed rows; fit(train, seed) -> versioned model; evaluate(holdout, model, baseline) -> metrics and hard violations. No external write APIs. Pin exact direct/transitive versions with uv lock and hashes after clean build/license review; none pinned or tested yet. BLOCKED until sample schema and approved access; only design interfaces.
