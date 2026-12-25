# Wave: entry 2222 (2026-12-25)

## 2222. mglru exhibits high performance variation across identical executions: relative performance versus clock lru unstable across configurations — parameter adjustments not a panacea — characterization — https://doi.org/10.1109/iiswc63097.2024.00033
- Grade: A (peer-reviewed characterization)
- Bucket: memory-management. The kernel memory-management nondeterminism replicated: identical runs vary significantly — mglru's behavior is configuration-sensitive in ways simple tuning doesn't fix. Reclaim subsystem behavior is a moving target across kernel versions and configurations. Memory-management tuning advice ages as fast as kernels do — another reason the ledger favors detection and measurement over static recommendations.
