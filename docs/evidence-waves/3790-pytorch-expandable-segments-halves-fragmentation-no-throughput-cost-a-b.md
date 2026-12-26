# Wave: entry 3790 (2026-12-26)

## 3790. pytorch expandable segments configuration halves gpu memory fragmentation reducing peak reserved memory 10.8 percent with no throughput regression: allocator configuration is a free memory lever — measurement — https://github.com/meta-pytorch/torchrec/commit/6d0e0b6bdf1e547d76d7c8647f3432d5455d23ab

- Grade: B+ (controlled a-b measurement)
- Bucket: inference-physics. The allocator-fragmentation evidence: 23 percent of gpu memory is fragmentation overhead never actually used and the fix is a runtime configuration not a system change — memory waste at inference scale is substantially allocator-shaped. Engine-owned memory configuration dominates os-level tuning for gpu memory. Validates advisory-only posture on allocator variables.
