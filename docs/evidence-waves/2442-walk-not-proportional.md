# Wave: entry 2442 (2026-12-25)

## 2442. page walk cycle reduction does not translate proportionally to performance: speedup depends on critical path exposure — 1gb pages give 12.5 percent average over 2mb for eight applications, nothing for others — micro peer-reviewed — https://apanwariisc.github.io/publications/micro-2021-trident/trident-micro21.pdf
- Grade: A (micro peer-reviewed)
- Bucket: memory-management. The hugepage benefit decomposition: tlb miss reduction is real but performance gain depends on whether walks are on the critical path — out-of-order execution hides much of it. Hugepage benefit is application-dependent at the microarchitectural level: same tlb improvement, different speedup. More evidence that memory-configuration outcomes can't be reasoned — only measured per workload.
