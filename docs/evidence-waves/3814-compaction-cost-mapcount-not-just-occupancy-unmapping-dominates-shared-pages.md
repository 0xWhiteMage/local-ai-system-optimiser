# Wave: entry 3814 (2026-12-26)

## 3814. memory compaction cost is dominated by unmapping work that scales with page mapcount not occupancy: two equally-occupied blocks can differ in evacuation cost several-fold — measurement — https://arxiv.org/abs/2612.26051

- Grade: A- (kernel-instrumented measurement)
- Bucket: linux-memory. The compaction-cost mechanism nailed: latency rises from sub-millisecond to 2ms as mapcount grows because every mapping of every page must be examined — shared memory is disproportionately expensive to migrate and inference servers share heavily. Compaction cost is content-dependent not just fragmentation-dependent. The stall detection shipped in the doctor watches the right signal.
