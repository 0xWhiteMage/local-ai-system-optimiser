# Wave: entry 3933 (2026-12-26)

## 3933. userspace memory allocators differ up to 4x in memory consumption for identical workloads with hoard and dlmalloc never returning memory to the system: allocator choice is a capacity decision — measurement — https://ipsitransactions.org/journals/papers/tar/2017jan/p10.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The allocator variance quantified: identical allocation patterns produce 47-181mb consumption depending on allocator — memory footprint is partly an artifact of allocator policy not application need. Reported memory usage is allocator-contaminated. Allocator selection is invisible capacity engineering.
