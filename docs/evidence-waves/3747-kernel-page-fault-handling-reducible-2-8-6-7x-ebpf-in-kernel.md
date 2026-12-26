# Wave: entry 3747 (2026-12-26)

## 3747. kernel page fault handling latency is reducible 2.8-6.7x by handling faults in-kernel rather than round-tripping to userspace: fault handling overhead is mostly crossing overhead — measurement — https://doi.org/10.1145/3830418.3843896

- Grade: B+ (peer-reviewed measurement)
- Bucket: linux-memory. The fault-handling overhead decomposition documented: context switches and kernel-user crossings dominate fault cost not the memory operation itself — eliminating transitions recovers most of the overhead. Fault-heavy workloads pay kernel architecture costs not memory costs. Minor fault overhead reaches 29 percent of application runtime.
