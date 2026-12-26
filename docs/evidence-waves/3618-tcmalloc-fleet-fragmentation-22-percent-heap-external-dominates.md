# Wave: entry 3618 (2026-12-26)

## 3618. fleet-wide measurements show 22.2 percent allocator fragmentation ratio with 18.8 percent external fragmentation from cached-but-unused memory dominating 3.4 percent internal slack — measurement — https://people.csail.mit.edu/delimitrou/papers/2024.asplos.memory.pdf

- Grade: A+ (production fleet measurement)
- Bucket: linux-memory. The userspace-allocator waste quantified at fleet scale: a fifth of heap memory is fragmentation overhead invisible to application-level accounting — allocator cache sizing is a memory-efficiency decision at scale. Fleet-wide savings of even single percent justify optimization programs. Memory efficiency lives in allocators not just kernels.
