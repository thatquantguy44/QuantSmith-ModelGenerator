# WORKFLOW — A06 — Treasury Cash–Futures Cross-Margin Offset Decay
```mermaid
flowchart LR
 A[Rights and source] --> B[As-of validation]
 B --> C[Domain fixture]
 C --> D[Matched baseline]
 D --> E[Candidate]
 E --> F[Holdout and costs]
 F --> G{Gate met?}
 G -->|No| H[Negative or blocked]
 G -->|Yes| I[Human shadow review]
```
Domain inputs: positions, DV01, contract expiry, margin estimates by scenario, eligible account/version, liquidity buffers; timestamp control: Only published method and authorized calculator snapshots available at decision; stress before roll, not hindsight parameters.. Hypothesis: Stress-aware offset monitoring reduces projected peak collateral shortfall by 10% versus fixed offset percentages at equal hedge exposure.. Baseline Static offset haircut and DV01 hedge; candidate Scenario offset decay surface and constrained hedge. Stress Actual CCP algorithms/account approvals are not public; estimates cannot certify margin.; fixture roll into new contract with different duration and offset revoked; metrics peak shortfall ES, margin prediction error, residual DV01. Go only if ≥10% lower peak shortfall ES with same DV01 tolerance and no eligibility violation. Retain failed runs. Human authorization is mandatory; no automatic downstream action.
