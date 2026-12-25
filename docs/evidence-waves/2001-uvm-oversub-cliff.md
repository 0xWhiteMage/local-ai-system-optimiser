# Wave: entry 2001 (2026-12-25)

## 2001. cuda unified memory oversubscription triples batch time: eviction forces three-memory-location migrations and host memory is the hard-coded eviction destination — uvm driver analysis — https://dl.acm.org/doi/10.1145/3632953
- Grade: A (peer-reviewed driver-level analysis)
- Bucket: gpu-memory. The uvm oversubscription cliff mechanized: eviction involves page-table updates on both devices plus data transfer, and gpu-to-gpu migrations must detour through host memory — the driver has no direct path. Once oversubscribed, every batch pays eviction cost regardless of access pattern. The inference implication matches the unified-memory evidence: oversubscription is a cliff not a slope, and prefetch cannot fix it. Capacity planning must avoid oversubscription entirely rather than manage it.
