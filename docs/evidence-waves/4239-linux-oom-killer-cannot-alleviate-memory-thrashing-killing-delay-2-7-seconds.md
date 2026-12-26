# Wave: entry 4239 (2026-12-26)

## 4239. linux oom killer cannot alleviate memory thrashing and killing delay reaches 2.7 seconds even with 10 percent threshold: the oom mechanism is too slow and too late for memory pressure response — measurement — https://doi.org/10.1145/3361525.3361534

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The oom inadequacy documented: the kernel memory killer cannot prevent thrashing and takes seconds to act making oom response inadequate for latency-sensitive workloads — oom is too slow. Thrashing continues. The mechanism fails.
