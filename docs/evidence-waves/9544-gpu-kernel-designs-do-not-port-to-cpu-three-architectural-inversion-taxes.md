# Wave: entry 9544 (2026-12-26)

## 9544. AMX CPU inference kernel analysis for delta-rule linear attention: directly porting GPU kernel designs onto AMX CPUs suffers severe latency overhead because of three architectural inversions — a prefill compute tax from explicit matrix inversion, a prefill memory tax from off-chip inter-chunk staging, and a decode barrier tax from intra-head slicing; the correct CPU design inverts GPU assumptions, using whole-head locality in per-core private L2 with chunk-serial recurrence and sync-free parallelism. Kernel design wisdom is architecture-specific, not transferable — another instance of cross-hardware non-transferability. https://arxiv.org/abs/2612.12960

- Grade: A-
- Bucket: measurement-validity
