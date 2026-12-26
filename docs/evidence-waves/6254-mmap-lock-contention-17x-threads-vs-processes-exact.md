# Wave: entry 6254 (2026-12-26)

## 6254. measured bpftrace analysis finds mmap lock acquisition 17x longer in threaded processes versus separate processes accumulating 40x more wait making shared address space a structural scaling bottleneck — measured analysis — https://github.cnmirror.space/platformatic/node-worker-mmap-lock-contention

- Grade: B+ (measured analysis)
- Bucket: linux-evidence. Mmap lock scaling bottleneck quantified: threads share one mmap lock making process isolation structurally advantageous for memory heavy workloads — memory evidence.
