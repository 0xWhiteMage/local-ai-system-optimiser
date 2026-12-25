# Wave: entry 2101 (2026-12-25)

## 2101. cgroup memory is not reserved: anonymous memory evicts page cache within limits and the os steals cache across cgroup boundaries — linkedin production analysis — https://doi.org/10.1109/iccnc.2017.7876184
- Grade: A- (production analysis)
- Bucket: containers. The isolation illusion documented: cgroup memory limits don't reserve anything — the global memory system interacts across boundaries, page cache is shared-fate, and swapping applies globally. Container memory semantics are best-effort priorities, not partitions. Inference containers can be destabilized by neighbors' memory behavior regardless of limits — isolation requires memory.max not memory.high, with the loud-kill tradeoff.
