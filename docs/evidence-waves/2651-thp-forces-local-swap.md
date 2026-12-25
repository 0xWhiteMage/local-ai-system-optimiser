# Wave: entry 2651 (2026-12-25)

## 2651. thp allocation heuristic forces local node deeply into swap rather than allocating remotely: kernel bug reverted after fixing fairness altered performance — lwn analysis — https://lwn.net/Articles/787434/
- Grade: A- (kernel analysis)
- Bucket: memory-management. The pathology documented: allocation heuristics can prefer catastrophic local exhaustion over correct remote placement — memory policy bugs persist for years in production kernels. The fix itself was reverted because it changed performance — even correct fixes are contested because the baseline behavior was load bearing. Kernel memory management correctness is negotiated not designed.
