# Wave: entry 2629 (2026-12-25)

## 2629. page fault latency varies orders of magnitude across kernel code paths: fifteen distinct flag combinations in fault handling, fragmented systems significantly worse — cbmm instrumentation — atc — https://www.usenix.org/system/files/atc22-mansi.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: memory-management. Memory allocation latency is path dependent not constant: what the kernel must do during your fault determines cost — memory state history shapes current performance. Fragmentation degrades all workloads measurably. Allocation latency variance is structural — inference workloads allocating during serving inherit all of it.
