# Wave: entry 1858 (2026-12-25)

## 1858. cpu and pcie contend in hybrid inference: when pcie is active the cpu gets less bandwidth and vice versa — both operations slow down but aggregate throughput still rises — vram-constrained inference measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/7cd265ae802235b8d5778a4a96ff22dd-Paper-Conference.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: io-storage. The hybrid-offload contention quantified: cpu compute and pcie transfer share the memory system, so overlap is partial not free. Layer-level offload is measurably coarse-wrong — tensor performance density varies substantially WITHIN a single layer, so the placement unit matters. Complements the 2400:1 ratio evidence: the transfer tax is not a fixed pcie number, it is a contention function of what else is running.
