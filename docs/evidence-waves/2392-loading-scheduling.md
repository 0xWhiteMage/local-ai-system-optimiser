# Wave: entry 2392 (2026-12-25)

## 2392. programmable page cache beats full dram caching for model loading: io stacking and affinity matter more than cache residency — 649s to 452s on 671b model — production measurement — https://www.usenix.org/system/files/fast26-liu-yubo.pdf
- Grade: A (usenix fast peer-reviewed)
- Bucket: serving-config. Loading performance inversion measured: naive full caching in dram is slower than smart prefetching because loading bottlenecks on io stacking and processing overlap, not bandwidth. Loading optimization is a scheduling problem, not a capacity problem — counterintuitive and measured. Loading speed has large measured headroom beyond what capacity alone buys.
