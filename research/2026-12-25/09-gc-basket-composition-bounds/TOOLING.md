# 09 — General-collateral basket latent composition bounds

Category: A — Securities finance | Geography: European sovereign GC repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Proposed Python 3.11 environment: Polars for versioned basket eligibility, public sovereign terms, yields, verified concentration caps, aggregate basket volume normalization, DuckDB/Arrow for vintage materialization, NumPy/SciPy for numerical checks, CVXPY/HiGHS for constrained model; validate solver tolerances. pytest for all collateral on one eligible bond; no caps; missing basket rule. Adapter contract fetch(manifest, as_of) -> typed rows; fit(train, seed) -> versioned model; evaluate(holdout, model, baseline) -> metrics and hard violations. No external write APIs. Pin exact direct/transitive versions with uv lock and hashes after clean build/license review; none pinned or tested yet. BLOCKED until sample schema and approved access; only design interfaces.
