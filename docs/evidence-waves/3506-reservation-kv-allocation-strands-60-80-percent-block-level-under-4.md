# Wave: entry 3506 (2026-12-26)

## 3506. reservation-based kv cache allocation strands 60 to 80 percent of memory in over-reservation and fragmentation while block-level allocation holds waste under 4 percent: allocator design is the dominant memory-efficiency variable — measurement — https://arxiv.org/abs/2609.30854

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The allocator-level memory economics quantified: pre-pagedattention systems waste most of their memory budget structurally regardless of capacity planning — a 4x effective-capacity difference from allocation strategy alone. Memory efficiency is engine-owned at the deepest level. Capacity comparisons across engines must normalize allocation strategy.
