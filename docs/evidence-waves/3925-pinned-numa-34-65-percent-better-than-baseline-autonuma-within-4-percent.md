# Wave: entry 3925 (2026-12-26)

## 3925. manual numa pinning outperforms unconfigured baseline by 34-65 percent while automatic numa balancing lands within 4 percent of pinning: autonuma captures most but not all of the benefit — measurement — https://www.linux-kvm.org/images/7/75/01x07b-NumaAutobalancing.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The numa benefit decomposition: placement matters enormously but automatic machinery approximates manual placement closely — the remaining gap is workload-dependent. Numa configuration value is real but mostly captured by defaults. Manual pinning is marginal-over-automatic not categorical.
