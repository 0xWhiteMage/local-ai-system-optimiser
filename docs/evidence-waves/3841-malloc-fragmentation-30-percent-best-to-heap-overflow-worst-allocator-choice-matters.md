# Wave: entry 3841 (2026-12-26)

## 3841. allocator fragmentation spans 30 percent overhead for the best malloc to complete heap overflow for the worst under identical long-running workload traces: allocator choice dominates memory efficiency — measurement — https://static.usenix.org/publications/library/proceedings/usenix01/freenix01/full_papers/bohra/bohra.pdf

- Grade: B+ (trace-driven measurement)
- Bucket: linux-memory. The allocator-fragmentation span documented: memory efficiency is allocator-determined not application-determined — the same allocation trace produces wildly different footprints. Long-running inference servers inherit whatever fragmentation their allocator creates. Userspace memory management is a hidden capacity variable.
