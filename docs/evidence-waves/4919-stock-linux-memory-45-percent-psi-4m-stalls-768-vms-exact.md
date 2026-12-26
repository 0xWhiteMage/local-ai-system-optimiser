# Wave: entry 4919 (2026-12-26)

## 4919. stock linux memory management under 768 microvms produces 45 percent memory psi 4.1 million stalls and zero clean workload trajectories with thp and 4k pages equally bad making default reclaim inadequate at scale — measurement — https://arxiv.org/abs/2612.40713

- Grade: A- (controlled measurement, production-scale replay)
- Bucket: linux-memory. The default reclaim failure at scale: stock kernel memory management collapses under vm density making memory overcommit require purpose-built reclaim — 45% psi. total failure. design required.
