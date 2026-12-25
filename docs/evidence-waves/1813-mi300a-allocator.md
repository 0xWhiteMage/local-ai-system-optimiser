# Wave: entry 1813 (2026-12-25)

## 1813. unified memory allocator choice spreads gpu bandwidth 3.5x on mi300a: hipmalloc reaches 3.5-3.6 tb/s versus managed static variables at 103 gb/s; cpu never exceeds 3 percent of peak regardless — amd apu dissection — https://arxiv.org/html/2508.12743
- Grade: A- (systematic measurement)
- Bucket: memory-management. Allocator semantics determine bandwidth on unified memory more than hardware does: identical physical memory delivers 34x different throughput depending on allocation API and xnack mode. CPU-GPU bandwidth asymmetry quantified — cpu at 3% of peak means the host can never compete with the gpu for bandwidth-bound work on unified memory, so cpu offload of bandwidth-bound phases is architecturally hopeless rather than merely slow. On-demand allocation carries a measurable first-touch tax versus up-front.
