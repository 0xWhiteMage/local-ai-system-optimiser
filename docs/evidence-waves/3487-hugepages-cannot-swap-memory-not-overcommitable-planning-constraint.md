# Wave: entry 3487 (2026-12-26)

## 3487. hugepage-backed memory cannot be swapped out and cannot be overcommitted: hugepage adoption converts memory into a hard allocation requiring capacity planning — vendor documentation — https://www.ibm.com/docs/it/linuxonibm/pdf/lnz_perf_KVM-guest-backingHP.pdf

- Grade: A (IBM vendor documentation)
- Bucket: linux-memory. The hugepage swap exclusion documented by vendor: pinned huge memory removes the kernel's pressure-relief path for exactly the largest allocations — the rss amplification and oom findings explained at mechanism level. Hugepages trade memory elasticity for translation efficiency. The trade is structural not tunable.
