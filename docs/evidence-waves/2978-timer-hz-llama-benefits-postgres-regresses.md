# Wave: entry 2978 (2026-12-26)

## 2978. kernel timer frequency direction is workload-dependent: llama.cpp benefits a lot from 1000hz, nginx improves, but postgresql and darktable are faster at 250hz — measured comparison — https://www.phoronix.com/news/Linux-250Hz-1000Hz-Kernel-2025

- Grade: B+ (controlled measurement)
- Bucket: kernel. Even the kernel timer frequency has no universal answer: inference workloads prefer high-frequency scheduling responsiveness while databases prefer low-frequency throughput — the same machine serving both cannot satisfy both. Another replication at the kernel-compile level: configurability exists because optima genuinely conflict. Distribution defaults are one workload-class's choice imposed on all others.
