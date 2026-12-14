# WORKFLOW — Indonesia Nickel Intermediate-to-Class-1 Conversion Bottleneck
B — Domestic/global quant | Indonesia/global metals | ID 12
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

1. Hypothesis Conversion-capacity-adjusted supply improves quarterly nickel spread or margin MAE 10%.
2. Source gate: annual USGS production vintage, project start/ramp announcements, grade inventory, spreads; after actual release only.; block unknown rights and missing time.
3. Freeze as-of input and run fixture zero conversion capacity despite abundant ore.
4. Independent baseline total mined nickel growth; candidate physical flow balance with constrained conversion and optional network flow with uncertain ramp and substitution elasticity.
5. Paired holdout and full net costs; evaluate ≥10% lower holdout spread or margin MAE; mass-balance error≤1%; challenge grade definitions and capacity ramp actuals unavailable; no immediate supply assumption.
6. Publish evidence and review, not trade. Failure path: BLOCKED if missing, reject if gate fails; archive all runs with version hashes.
```mermaid
flowchart LR
 S[Source gate]-->T[As-of snapshot]-->B[Baseline]-->C[Candidate]-->E{Gate}
 E--Pass-->R[Human review]
 E--Fail-->N[Negative result]
```
