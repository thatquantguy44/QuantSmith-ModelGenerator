# Workflow — Pre-Match Settlement Exception Intervention Value
**QMG-20261218-08 | A — Securities finance | US/EU settlements | draft design, not implemented**

```mermaid
flowchart TD
 A[Authorized sources] --> B[As-of schema and fixtures]
 B --> C[Costed baseline]
 C --> D[Candidate and ablation]
 D --> E[Paired holdout]
 E --> F{Pass constraints and gate?}
 F -->|No| G[Negative or blocked result]
 F -->|Yes| H[Independent review and shadow]
```

Inputs: instruction,status,reason,arrival,cutoff,action,duration,outcome; freeze at triage; randomize eligible review or log propensities. Comparator: oldest unmatched first. Candidate: randomized cost-weighted intervention study. Evaluate timely resolutions/hour, net cost; randomized holdout; mandatory and fairness fixtures. Gate: Improve timely resolutions per analyst hour 10% without missing mandatory cases.. Stress selection bias; CTM source does not establish SFT coverage. On unavailable rights or required fields return BLOCKED. Only reviewed synthetic/public claims may leave environment.
