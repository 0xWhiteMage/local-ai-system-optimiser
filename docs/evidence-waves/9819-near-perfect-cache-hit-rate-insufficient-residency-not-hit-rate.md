# Wave: entry 9819 (2026-12-26)

## 9819. Dusa file-system design measurement for CXL-SSDs: simply adding prefetching to existing file systems is insufficient EVEN WHEN it achieves near-perfect cache hit rates — the hit rate is the wrong optimisation target because it ignores the cost of moving data between DRAM and NAND, and residency rather than sequentiality should drive write placement. Cache hit rate is a proxy metric that can be maximised while system performance stays poor: the traffic pattern behind the hits, not the hit count, determines cost. Optimising the measurable proxy rather than the actual cost function produces systems that benchmark well and perform badly — another instance of proxy-target divergence in memory-hierarchy design. Correctness of placement policy beats quality of prediction. https://arxiv.org/abs/2612.39618

- Grade: A-
- Bucket: memory-hierarchy
