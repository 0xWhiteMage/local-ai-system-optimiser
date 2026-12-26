# Wave: entry 5737 (2026-12-26)

## 5737. nvidia driver 610.62 regresses prompt processing significantly while decode stays stable confirming driver updates degrade compute bound prefill specifically not memory bound decode — the regression shape is phase specific — reproducible user measurement — https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2071

- Grade: B (reproducible user measurement)
- Bucket: driver-evidence. Driver regression replication with phase specificity: prefill compute suffers where decode survives making driver updates a compute path risk — second independent instance.
