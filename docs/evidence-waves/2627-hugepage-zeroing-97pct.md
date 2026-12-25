# Wave: entry 2627 (2026-12-25)

## 2627. hugepage zeroing is 97 percent of fault time versus 25 percent for base pages: 465 microseconds per hugepage fault versus 3.5 for base — allocation latency mechanism — asplos measurement — https://apanwariisc.github.io/publications/asplos-2019-hawkeye/hawkeye-asplos19.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: memory-management. The hugepage allocation cost mechanism quantified: clearing 2mb of memory dominates the fault — hugepage faults cost 130x base page faults in latency. Interactive latency sensitive workloads pay visibly for hugepage allocation even when the memory is available. Explains latency spikes in inference during memory growth — allocation time is a memory clearing function.
