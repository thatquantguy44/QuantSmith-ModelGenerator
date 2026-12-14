# TOOLING — Thai Tourism Forward Bookings and Baht Receipt Risk
B — Domestic/global quant | Thailand EM FX | ID 17
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Suggested packages: statsmodels,polars,pymc; exact versions, transitive dependencies and hashes to be pinned in implementation after tests. No packages installed here.
Proposed shared adapters: qmg_core.sources.register(source_id,license), qmg_core.pit.snapshot(as_of), qmg_core.units.validate(record), qmg_core.evals.compare(paired). Domain package qmg.research.thai_tourism_booking_fx: contracts.py for BOT booking/occupancy release, arrivals, receipts, FX and tourism season; first release timestamp, quarter ahead target.; baseline.py for seasonal arrivals and FX history; model.py for mixed-frequency distributed lag; eval.py for ≥10% receipts RMSE reduction; FX Brier noninferior; fixtures.py for booking spike with cancellations and unavailable receipt vintage. Separate licensed/private connectors; no credentials or vendor payloads in repo. Log numerical tolerances and memory. Reuse opportunity: Leading services export and EM FX risk.
