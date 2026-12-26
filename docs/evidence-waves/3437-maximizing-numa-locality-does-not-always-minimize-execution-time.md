# Wave: entry 3437 (2026-12-26)

## 3437. maximizing data locality does not always minimize execution time: remote allocation can beat local when overloading the local memory controller — measurement — https://dl.acm.org/doi/pdf/10.1145/1987816.1987832

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The locality inversion documented at hardware level: the memory controller saturates before the interconnect — spreading load can win even when every access goes remote. Replicates the congestion-over-distance finding from the controller side. Numa placement is a load-balancing problem not a distance problem.
