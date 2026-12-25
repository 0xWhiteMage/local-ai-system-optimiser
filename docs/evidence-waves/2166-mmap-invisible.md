# Wave: entry 2166 (2026-12-25)

## 2166. mmap hidden io requires kernel-level tracing: page-fault-driven loading invisible at syscall level — ftrace analysis — https://doi.org/10.1109/icaiic68212.2026.11454159
- Grade: A- (kernel-traced analysis)
- Bucket: methodology. Why mmap behavior is invisible to conventional profiling: storage activity hides in page faults — strace sees nothing, the kernel sees everything. Inference loading analysis requires kernel-level instrumentation. Methodological warning for anyone profiling model startup: user-space tools structurally miss the dominant io path.
