# Wave: entry 3321 (2026-12-26)

## 3321. the dirty_ratio percentage base excludes anonymous memory: thresholds shrink exactly when processes use memory — identical sysctls produce 3x different ceilings across machines — measurement — https://maxdoubin.com/writeback

- Grade: B+ (rigorous measurement with kernel citation)
- Bucket: linux-memory. The dirty-tuning misconception documented: the ratio base is free pages plus file-backed lru not installed ram — a machine with 48gb anonymous memory has a 57 mib ceiling where a calculation from ram predicts gigabytes. Percentage-based writeback tuning is state-dependent by construction. Byte-based limits behave predictably across workload states — ratio limits do not.
