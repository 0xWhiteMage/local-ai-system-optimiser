# Wave: entry 3628 (2026-12-26)

## 3628. tlb shootdown ipis grow linearly with core count reaching up to 40x overhead for munmap and mprotect on numa systems: page-table modification operations have a scalability wall — measurement — https://www.usenix.org/system/files/atc24-gao-bin-scalable.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The shootdown scalability ceiling documented: os must shoot down tlbs on all cores sharing the address space because hardware lacks coherence — memory-management cost scales with the parallelism it enables. Reducing shootdowns yields 12-36 percent application improvement. Address-space churn is a hidden scalability tax on manycore.
