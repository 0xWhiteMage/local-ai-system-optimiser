# Wave: entry 1359 (2026-12-24)

## 1359. kernel thp-alignment commit caused up to 3200 percent throughput regression in production ai inference — fixed by pmd-alignment limit — upstream validation report — https://lists.openwall.net/linux-kernel/2025/06/27/758
- Grade: A- (production-validated kernel regression report, upstreamed fix)
- Bucket: kernel-version. A single kernel memory-management commit caused a 3200% throughput regression in transformer inference — and its fix validated at production scale. Kernel version is not a marginal variable: mm-policy details translate directly into order-of-magnitude inference differences. The strict THP-alignment logic interacted catastrophically with inference allocation patterns — evidence that kernel-level memory policy is a first-order inference-performance surface.
