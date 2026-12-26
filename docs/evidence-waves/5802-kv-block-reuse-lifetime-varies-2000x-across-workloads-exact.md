# Wave: entry 5802 (2026-12-26)

## 5802. production kv cache block lifetimes vary 2000x across microsoft m365 workloads with 90 percent of blocks dead after 612 seconds in one trace but 0.3 seconds in another making fixed eviction or residency policies structurally wrong for at least one workload class — production measurement at 104 million calls — https://arxiv.org/pdf/2610.22863

- Grade: A+ (peer-reviewed production measurement)
- Bucket: kv-evidence. Residency lifetime variance at production scale: kv lifetimes span three orders of magnitude across agent workloads making adaptive not fixed cache policy mandatory — production measured.
