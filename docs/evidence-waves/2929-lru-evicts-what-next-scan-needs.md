# Wave: entry 2929 (2026-12-26)

## 2929. scan workloads fail under lru because scans longer than memory evict precisely the pages the next scan needs first: mru inverts correctly for cyclic scans — ebpf cache policy measurement — https://arxiv.org/html/2502.02750

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The scan-resistance failure mechanism stated: cyclic access patterns larger than memory are pathological under lru — every eviction targets the soonest-needed page. Model loading repeated across restarts is exactly this pattern when models exceed memory. The kernel's default policy is wrong for the dominant inference workload shape, and the fix direction (mru for cyclic scans) inverts the default.
