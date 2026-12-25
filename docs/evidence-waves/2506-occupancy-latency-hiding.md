# Wave: entry 2506 (2026-12-25)

## 2506. gpu thread blocks are indivisible scheduling units across vendors: occupancy and latency hiding depend on block level granularity — architecture analysis — https://drops.dagstuhl.de/storage/00lipics/lipics-vol165-ecrts2020/LIPIcs.ECRTS.2020.10/LIPIcs.ECRTS.2020.10.pdf
- Grade: B+ (architecture analysis)
- Bucket: hardware. The gpu scheduling substrate documented: latency hiding is a thread-count game — occupancy determines whether memory latency is hidden. Decode's low parallelism means low occupancy means exposed memory latency — the microarchitectural mechanism of memory-bound decode. Explains why decode can't use the hardware fully even in principle at batch one.
