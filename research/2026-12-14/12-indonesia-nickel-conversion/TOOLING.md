# TOOLING — Indonesia Nickel Intermediate-to-Class-1 Conversion Bottleneck
B — Domestic/global quant | Indonesia/global metals | ID 12
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Suggested packages: scipy,cvxpy,pymc; exact versions, transitive dependencies and hashes to be pinned in implementation after tests. No packages installed here.
Proposed shared adapters: qmg_core.sources.register(source_id,license), qmg_core.pit.snapshot(as_of), qmg_core.units.validate(record), qmg_core.evals.compare(paired). Domain package qmg.research.indonesia_nickel_conversion: contracts.py for annual USGS production vintage, project start/ramp announcements, grade inventory, spreads; after actual release only.; baseline.py for total mined nickel growth; model.py for physical flow balance with constrained conversion; eval.py for ≥10% lower holdout spread or margin MAE; mass-balance error≤1%; fixtures.py for zero conversion capacity despite abundant ore. Separate licensed/private connectors; no credentials or vendor payloads in repo. Log numerical tolerances and memory. Reuse opportunity: Physical grade constraints in commodity pricing.
