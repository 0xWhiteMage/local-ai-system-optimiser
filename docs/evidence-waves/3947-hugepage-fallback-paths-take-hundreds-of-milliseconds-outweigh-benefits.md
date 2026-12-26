# Wave: entry 3947 (2026-12-26)

## 3947. hugepage allocation fallback paths invoking compaction or reclamation take dozens to hundreds of milliseconds — almost certainly outweighing any benefit of the hugepage itself — measurement — https://www.usenix.org/system/files/atc22-mansi.pdf

- Grade: A (usenix atc measurement)
- Bucket: linux-memory. The thp cost asymmetry nailed: when a hugepage allocation falls back to compaction the cost is orders of magnitude beyond what tlb savings can repay — the kernel fallback algorithms are severely cost-unaware. Hugepage economics are negative in the tail even when positive on average. Thp stays experimental.
