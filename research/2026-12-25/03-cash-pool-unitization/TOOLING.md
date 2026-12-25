# 03 — Cash collateral reinvestment pool unitization dilution

Category: A — Securities finance | Geography: US securities lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Proposed Python 3.11 environment: Polars for pool holdings, approved NAV marks, participant subscriptions/redemptions, cash accrual and fees normalization, DuckDB/Arrow for vintage materialization, NumPy/SciPy for numerical checks, CVXPY/HiGHS for constrained model; validate solver tolerances. pytest for same-day contribution at stale NAV; negative redemption exceeding units. Adapter contract fetch(manifest, as_of) -> typed rows; fit(train, seed) -> versioned model; evaluate(holdout, model, baseline) -> metrics and hard violations. No external write APIs. Pin exact direct/transitive versions with uv lock and hashes after clean build/license review; none pinned or tested yet. BLOCKED until sample schema and approved access; only design interfaces.
